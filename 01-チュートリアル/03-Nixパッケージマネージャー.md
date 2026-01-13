# Nixパッケージマネージャー

#チュートリアル #パッケージ管理

## 概要

Nixパッケージマネージャーは、従来のパッケージマネージャー（apt, yum, brewなど）とは根本的に異なるアプローチを取ります。

## 従来のパッケージマネージャーとの違い

| 特徴 | 従来のPM | Nix |
|-----|---------|-----|
| パッケージの配置 | `/usr/bin`等 | `/nix/store/hash-name/` |
| バージョン管理 | 1バージョンのみ | 複数バージョン共存可能 |
| 依存関係 | グローバルに共有 | パッケージごとに完全指定 |
| アップグレード | 上書き | 新バージョンを追加 |
| ロールバック | 困難 | 容易 |

## Nixストア

全てのパッケージは `/nix/store/` に格納されます。

```
/nix/store/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx-vim-9.0/
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
          パッケージの入力から計算されたハッシュ
```

このハッシュにより：
- 同じ入力からは同じ出力が得られることを保証
- 異なるバージョンを同時にインストール可能
- バイナリキャッシュの正確な一致確認が可能

詳細は [[Nixストアとは]] を参照。

## プロファイルと世代

```
~/.nix-profile -> /nix/var/nix/profiles/per-user/user/profile
              -> /nix/store/...-user-environment
```

- **プロファイル**: インストール済みパッケージの集合
- **世代（Generation）**: プロファイルの各スナップショット

```bash
# 世代の一覧
nix-env --list-generations

# 特定の世代にロールバック
nix-env --rollback
nix-env -G 42  # 世代42に切り替え
```

## 基本的なコマンド

### パッケージの検索

```bash
# パッケージを検索
nix-env -qaP vim

# または（新しいコマンド）
nix search nixpkgs vim
```

### パッケージのインストール

```bash
# 命令的にインストール（非推奨）
nix-env -iA nixpkgs.vim

# 一時的なシェルで使用（推奨）
nix-shell -p vim
```

### パッケージの削除

```bash
nix-env -e vim
```

### ガベージコレクション

```bash
# 古い世代を削除
nix-collect-garbage

# 7日以上古い世代を削除
nix-collect-garbage --delete-older-than 7d
```

## 宣言的な管理（推奨）

命令的な `nix-env` よりも、設定ファイルで宣言的に管理することが推奨されます。

### NixOSの場合

```nix
# /etc/nixos/configuration.nix
{
  environment.systemPackages = with pkgs; [
    vim
    git
  ];
}
```

### Home Managerの場合

```nix
# ~/.config/home-manager/home.nix
{
  home.packages = with pkgs; [
    vim
    git
  ];
}
```

## Nixpkgs

**Nixpkgs**は、80,000以上のパッケージを含む世界最大のパッケージリポジトリです。

- GitHub: https://github.com/NixOS/nixpkgs
- パッケージ検索: https://search.nixos.org/packages

## 次のステップ

- [[04-NixOSの仕組み]] - NixOSについて学ぶ

## 関連リンク

- [[nixコマンド一覧]]
- [[Nixストアとは]]
- [[派生(Derivation)とは]]
