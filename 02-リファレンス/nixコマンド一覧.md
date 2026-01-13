# nixコマンド一覧

#リファレンス #コマンド

## 新しいコマンド（nix）vs 旧コマンド

| 新コマンド | 旧コマンド | 説明 |
|-----------|-----------|------|
| `nix build` | `nix-build` | パッケージをビルド |
| `nix shell` | `nix-shell -p` | 一時的なシェル |
| `nix develop` | `nix-shell` | 開発シェル |
| `nix run` | - | パッケージを実行 |
| `nix search` | `nix-env -qaP` | パッケージを検索 |
| `nix flake` | - | Flake操作 |

## パッケージ操作

### ビルド

```bash
# カレントディレクトリのflakeをビルド
nix build

# 特定のパッケージをビルド
nix build nixpkgs#hello

# 結果を./resultにリンク
nix build -o ./result
```

### 実行

```bash
# パッケージを実行
nix run nixpkgs#hello

# 引数付き
nix run nixpkgs#hello -- --version
```

### シェル

```bash
# 一時的なシェル（パッケージを使用可能）
nix shell nixpkgs#vim nixpkgs#git

# 開発シェル（flake.nixのdevShell）
nix develop
```

### 検索

```bash
# パッケージを検索
nix search nixpkgs vim

# 説明も含めて検索
nix search nixpkgs --json vim | jq
```

## Flake操作

```bash
# flakeの情報を表示
nix flake show

# flakeのメタデータを表示
nix flake metadata

# 入力を更新
nix flake update

# 特定の入力のみ更新
nix flake lock --update-input nixpkgs

# flakeをチェック
nix flake check

# 新しいflakeを初期化
nix flake init
nix flake init -t templates#full
```

## 情報取得

```bash
# パッケージの情報
nix path-info nixpkgs#hello

# サイズ情報
nix path-info -S nixpkgs#hello

# 依存関係ツリー
nix path-info -r nixpkgs#hello
```

## ガベージコレクション

```bash
# 未使用のパスを削除
nix store gc

# 古い世代も含めて削除
nix-collect-garbage -d

# ストアの最適化
nix store optimise
```

## 旧コマンド（nix-*）

### nix-env

```bash
# パッケージをインストール
nix-env -iA nixpkgs.vim

# パッケージを削除
nix-env -e vim

# インストール済みパッケージを一覧
nix-env -q

# 世代を一覧
nix-env --list-generations

# ロールバック
nix-env --rollback
```

### nix-shell

```bash
# パッケージを一時的に使用
nix-shell -p vim git

# shell.nixを使用
nix-shell

# コマンドを実行
nix-shell -p python3 --run "python --version"
```

### nix-build

```bash
# default.nixをビルド
nix-build

# 特定のファイルをビルド
nix-build ./my-package.nix
```

### nix-channel

```bash
# チャンネルを一覧
nix-channel --list

# チャンネルを追加
nix-channel --add https://nixos.org/channels/nixos-24.05 nixos

# チャンネルを更新
nix-channel --update
```

### nix-store

```bash
# 依存関係を表示
nix-store -q --references /nix/store/...-package

# 逆依存関係を表示
nix-store -q --referrers /nix/store/...-package

# ツリー表示
nix-store -q --tree /nix/store/...-package

# ガベージコレクション
nix-store --gc
```

## REPL

```bash
# REPLを起動
nix repl

# nixpkgsをロード
nix repl nixpkgs

# flakeをロード
nix repl .#
```

REPL内のコマンド：
```nix
:l <nixpkgs>        # nixpkgsをロード
:b derivation       # ビルド
:p expression       # 式を評価して表示
:t expression       # 型を表示
:?                  # ヘルプ
:q                  # 終了
```

## 便利なオプション

```bash
# 詳細出力
nix build -L

# ビルドログを表示
nix build --print-build-logs

# 不純な評価を許可
nix build --impure

# ドライラン
nix build --dry-run
```

## 関連リンク

- [[nixos-rebuildコマンド]]
- [[10-Flakesの導入]]
