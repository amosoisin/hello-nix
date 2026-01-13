# Nixストアとは

#リファレンス #概念

## 概要

**Nixストア**（`/nix/store/`）は、Nixがインストールする全てのパッケージを格納するディレクトリです。

## 構造

```
/nix/store/
├── xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx-vim-9.0/
│   ├── bin/
│   │   └── vim
│   └── share/
├── yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy-git-2.42.0/
│   └── ...
└── ...
```

各パッケージは以下の形式で格納されます：

```
/nix/store/<hash>-<name>-<version>/
```

## ハッシュの意味

32文字のハッシュは、パッケージの**全ての入力**から計算されます：

- ソースコード
- ビルドスクリプト
- 依存関係
- コンパイラフラグ
- etc.

### ハッシュの利点

1. **再現性の保証**: 同じハッシュ = 同じ内容
2. **バイナリキャッシュ**: ハッシュで正確に一致を確認
3. **複数バージョン共存**: 異なるハッシュ = 異なるディレクトリ

## 不変性

Nixストア内のファイルは**読み取り専用**です。

```bash
$ ls -la /nix/store/
dr-xr-xr-x  ... xxxxxxxx-vim-9.0
```

- パッケージを「更新」すると、新しいディレクトリが作成される
- 古いバージョンは削除されるまで残る

## ガベージコレクション

使用されていないパッケージを削除：

```bash
# 全ての未使用パッケージを削除
nix-collect-garbage

# 古い世代も削除
nix-collect-garbage -d

# 7日以上古い世代を削除
nix-collect-garbage --delete-older-than 7d
```

## GCルート（Garbage Collection Roots）

ガベージコレクションから保護されるパス：

```
/nix/var/nix/gcroots/
```

以下が自動的にGCルートになります：
- 現在のシステム設定
- ユーザープロファイル
- ビルド中のパッケージ

## 依存関係の追跡

パッケージの依存関係を表示：

```bash
# 直接の依存関係
nix-store -q --references /nix/store/...-vim-9.0

# 依存されているパッケージ
nix-store -q --referrers /nix/store/...-vim-9.0

# 依存関係ツリー
nix-store -q --tree /nix/store/...-vim-9.0
```

## クロージャ

パッケージの**クロージャ**は、そのパッケージと全ての依存関係の集合です。

```bash
# クロージャのサイズ
nix path-info -S /nix/store/...-vim-9.0
```

## パスの確認

```bash
# パッケージのストアパスを確認
which vim
# /nix/store/...-vim-9.0/bin/vim

# realpath で確認
realpath $(which vim)
```

## 関連リンク

- [[派生(Derivation)とは]]
- [[Nix用語集]]
- [[nixコマンド一覧]]
