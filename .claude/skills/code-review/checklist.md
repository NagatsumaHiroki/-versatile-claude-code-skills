# PHP コードレビュー チェックリスト

---

## セキュリティ

### 🔴 SQLインジェクション
```php
// ❌ BAD
$result = mysqli_query($conn, "SELECT * FROM users WHERE id = $_GET['id']");

// ✅ GOOD: プリペアドステートメント
$stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
$stmt->execute([$_GET['id']]);
```

### 🔴 XSS（クロスサイトスクリプティング）
```php
// ❌ BAD: ユーザー入力をそのまま出力
echo $_GET['name'];

// ✅ GOOD
echo htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8');
```

### 🔴 コマンドインジェクション
```php
// ❌ BAD
exec("convert " . $_POST['filename']);

// ✅ GOOD: escapeshellarg を使用
exec("convert " . escapeshellarg($_POST['filename']));
```

### 🔴 ファイルアップロード
- [ ] 拡張子だけでなく MIME タイプを検証しているか
- [ ] アップロード先がドキュメントルート外か、または直接アクセス不可か
- [ ] ファイル名をサーバー側で生成し直しているか（元のファイル名を使わない）

### 🟡 CSRF対策
- [ ] 状態変更を伴うリクエスト（POST/PUT/DELETE）にトークン検証があるか
- [ ] セッションベースのトークンが適切に検証されているか

### 🟡 セッション管理
```php
// ✅ GOOD: ログイン後はセッション再生成
session_regenerate_id(true);
```
- [ ] `session_regenerate_id(true)` を認証後に呼び出しているか
- [ ] セッション固定攻撃への対策があるか
```

---

## 入力バリデーション

- [ ] すべての外部入力（$_GET, $_POST, $_COOKIE, $_SERVER）を検証しているか
- [ ] 型・長さ・形式・範囲を検証しているか
- [ ] `filter_var()` や専用のバリデーションライブラリを使用しているか

```php
// ✅ GOOD
$email = filter_var($_POST['email'], FILTER_VALIDATE_EMAIL);
if ($email === false) {
    throw new InvalidArgumentException('Invalid email');
}
```

---

## エラーハンドリング

- [ ] 本番環境でエラー詳細をユーザーに露出していないか（スタックトレース・DB情報）
- [ ] `display_errors = Off`、エラーはログに記録しているか
- [ ] 例外キャッチ後に何も処理しない空の `catch` ブロックがないか

```php
// ❌ BAD: エラー情報をそのまま返す
} catch (PDOException $e) {
    echo $e->getMessage();
}

// ✅ GOOD: ログに記録してユーザーには汎用メッセージ
} catch (PDOException $e) {
    error_log($e->getMessage());
    throw new RuntimeException('Database error occurred');
}
```

---

## データベース

- [ ] N+1クエリが発生していないか（ループ内でクエリを発行していないか）
- [ ] トランザクションが必要な複数の更新処理を囲っているか
- [ ] `SELECT *` を避け、必要なカラムのみ取得しているか
- [ ] インデックスが必要なカラムに対して適切にクエリを書いているか

```php
// ✅ GOOD: トランザクション
$pdo->beginTransaction();
try {
    $pdo->prepare('UPDATE accounts SET balance = ? WHERE id = ?')->execute([$newBalance, $id]);
    $pdo->prepare('INSERT INTO transactions ...')->execute([...]);
    $pdo->commit();
} catch (Exception $e) {
    $pdo->rollBack();
    throw $e;
}
```

---

## コード品質

### 命名規則（PSR準拠）
- [ ] クラス名: PascalCase（`UserRepository`）
- [ ] メソッド・変数: camelCase（`getUserById`）
- [ ] 定数: UPPER_SNAKE_CASE（`MAX_RETRY_COUNT`）
- [ ] ファイル名: クラス名と一致しているか

### 関数・メソッド
- [ ] 単一責任を持っているか（1関数20〜30行超は分割を検討）
- [ ] 引数が多すぎないか（4つ超は値オブジェクト・配列にまとめる）
- [ ] 戻り値の型が一貫しているか（nullと配列が混在するなど）

### 型宣言
```php
// ✅ GOOD: 引数・戻り値に型宣言
function findUserById(int $id): ?User
{
    // ...
}
```
- [ ] PHP 7.4+ の型付きプロパティを活用しているか
- [ ] `declare(strict_types=1)` がファイル先頭にあるか（プロジェクト規約に従う）

### デバッグコードの残留
- [ ] `var_dump()`, `print_r()`, `die()` がコードに残っていないか
- [ ] コメントアウトされた古いコードが残っていないか

---

## パフォーマンス

- [ ] ループ内で同じ関数・クエリを繰り返し呼んでいないか
- [ ] 大量レコードを `fetchAll()` で一括取得していないか（カーソル・ページネーション検討）
- [ ] 頻繁に参照する重い処理に APCu / Redis などのキャッシュを使っているか
- [ ] 正規表現をループ内でコンパイルしていないか（ループ外に出す）

---

## 依存関係・設定

- [ ] シークレット・APIキーがソースコードに直書きされていないか（`.env` を使用）
- [ ] 本番で不要な開発用依存（`require-dev`）が本番コードに混入していないか
- [ ] Composer の `composer.lock` がコミットされているか
