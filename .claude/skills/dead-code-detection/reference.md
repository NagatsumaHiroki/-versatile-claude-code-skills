# デッドコード検出 — 言語別リファレンス

## TypeScript / JavaScript

### ts-prune（未使用エクスポート）

```bash
# インストール
npm install -D ts-prune

# 実行（tsconfig.json が必要）
npx ts-prune

# 特定ディレクトリのみ
npx ts-prune --error   # 未使用エクスポートがあれば非ゼロ終了

# 除外パターン（package.json の scripts に追加）
npx ts-prune | grep -v "(used in module)"
```

### knip（包括的な未使用検出）

```bash
npm install -D knip

# 実行
npx knip

# CI 用（エラー終了）
npx knip --no-progress

# 設定ファイル knip.json で細かく制御可能
```

### ESLint ルール

```bash
# .eslintrc に追加
{
  "rules": {
    "no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "no-unused-expressions": "error",
    "@typescript-eslint/no-unused-vars": "error"
  }
}
```

### depcheck（未使用 npm パッケージ）

```bash
npm install -g depcheck
depcheck
```

---

## Python

### vulture（未使用コード全般）

```bash
pip install vulture

# 基本実行
vulture src/

# 信頼度 80% 以上のみ表示
vulture src/ --min-confidence 80

# ホワイトリストファイルを使って誤検知を除外
vulture src/ whitelist.py

# JSON 出力
vulture src/ --format json
```

### autoflake（未使用インポート）

```bash
pip install autoflake

# 確認のみ（変更なし）
autoflake --check-diff -r src/

# 自動修正
autoflake --in-place --remove-unused-variables --remove-all-unused-imports -r src/
```

### flake8（未使用インポート・変数）

```bash
pip install flake8
flake8 src/ --select=F401,F841
# F401: 未使用インポート
# F841: 未使用ローカル変数
```

### pylint

```bash
pip install pylint
pylint src/ --disable=all --enable=W0611,W0612
# W0611: 未使用インポート
# W0612: 未使用変数
```

---

## Go

### deadcode（公式ツール）

```bash
go install golang.org/x/tools/cmd/deadcode@latest

# エントリーポイントを指定して解析
deadcode -test ./...

# 特定パッケージ
deadcode ./cmd/myapp/...
```

### staticcheck

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
staticcheck ./...
# U1000: コードが使用されていない
```

### go vet + unused

```bash
go vet ./...

# unused パッケージ（より詳細）
go install honnef.co/go/tools/cmd/unused@latest
unused ./...
```

---

## PHP / Laravel

### PHPStan（静的解析）

```bash
composer require --dev phpstan/phpstan

# レベル 6 以上で未使用変数・メソッドを検出
./vendor/bin/phpstan analyse src/ --level 6

# Laravel 向け拡張
composer require --dev nunomaduro/larastan
./vendor/bin/phpstan analyse
```

### PHP-CS-Fixer（未使用インポート）

```bash
composer require --dev friendsofphp/php-cs-fixer
./vendor/bin/php-cs-fixer fix --dry-run --diff --rules=no_unused_imports src/
```

### Laravel 固有

```bash
# 未使用ルートの確認
php artisan route:list --compact

# 未使用ミドルウェア（手動確認）
php artisan route:list | awk '{print $3}' | sort | uniq

# 未使用コマンドの確認
php artisan list | grep "app:"
```

---

## Ruby / Rails

### unused gem

```bash
gem install unused
unused
```

### rubocop（未使用変数）

```bash
gem install rubocop
rubocop --only Lint/UnusedMethodArgument,Lint/UnusedBlockArgument
```

### Rails 固有

```bash
# 未使用ルートの確認
rails routes | grep -v "^Prefix"

# 未使用ヘルパーの検索
rg "def " app/helpers/ | awk -F: '{print $NF}' | awk '{print $2}' | xargs -I{} rg -l {} app/
```

---

## Rust

```bash
# コンパイラ警告を活用
cargo build 2>&1 | grep "warning: unused"

# Clippy（より詳細）
cargo clippy -- -W dead-code

# 未使用依存クレートの検出
cargo install cargo-udeps
cargo +nightly udeps
```

---

## Java / Kotlin

```bash
# IntelliJ IDEA の Inspection を CLI で実行
# SpotBugs
mvn spotbugs:check

# PMD（未使用インポート・変数）
mvn pmd:check

# Android / Kotlin
./gradlew lint
```

---

## 共通: ripgrep による補完検索

```bash
# 特定関数が他ファイルから呼ばれているか確認
rg "myFunctionName" --type ts -l

# エクスポートされているが参照ゼロのシンボルを探す
# まずエクスポート一覧を取得し、各シンボルの参照数を確認
rg "export (function|const|class|type|interface) (\w+)" -o --replace '$2' src/ | \
  sort | uniq | while read sym; do
    count=$(rg "\b$sym\b" src/ --count-matches 2>/dev/null | awk -F: '{sum+=$2} END {print sum}')
    [ "$count" -le 1 ] && echo "候補: $sym (参照数: $count)"
  done

# コメントアウトされたコードが多いファイルを探す
rg "^(\s*//)|(^\s*#)" --count | sort -t: -k2 -rn | head -10

# 長期間触れられていないファイル（git で確認）
git log --pretty=format: --name-only --diff-filter=M | sort | uniq -c | sort -rn | tail -20
```

---

## CI/CD に組み込む方法

```yaml
# GitHub Actions の例（TypeScript プロジェクト）
- name: Dead code check
  run: |
    npx knip --no-progress
    npx ts-prune | grep -v "(used in module)" | tee dead-code.txt
    [ -s dead-code.txt ] && echo "::warning::未使用エクスポートが見つかりました" || true
```

---

## 誤検知への対処

| パターン | 対処法 |
|---------|-------|
| 動的 require/import | 除外設定またはコメントでホワイトリスト化 |
| プラグイン・拡張点 | エントリーポイント設定に追加 |
| テストのみで使用 | テストファイルもスキャン対象に含める |
| 外部公開 API | `@public` アノテーションで明示 |
| リフレクション | ホワイトリストに登録 |
