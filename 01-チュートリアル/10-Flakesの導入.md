# Flakesの導入

#チュートリアル #発展 #flakes

## 概要

**Flakes**はNixの実験的機能で、より再現性が高く、使いやすいパッケージ管理を提供します。

## Flakesとは

### 従来の問題点

- `<nixpkgs>` のバージョンが環境によって異なる
- チャンネルの状態に依存
- 依存関係のロックがない

### Flakesの解決策

- 全ての入力を `flake.lock` で固定
- 純粋な評価（環境に依存しない）
- 標準化された構造

## Flakesの有効化

### NixOS

```nix
# /etc/nixos/configuration.nix
{
  nix.settings.experimental-features = [ "nix-command" "flakes" ];
}
```

適用：
```bash
sudo nixos-rebuild switch
```

## flake.nixの基本構造

```nix
{
  description = "My NixOS configuration";

  inputs = {
    # 入力（依存関係）
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
  };

  outputs = { self, nixpkgs }: {
    # 出力（ビルド成果物）
  };
}
```

## NixOS設定をFlake化する

### 1. flake.nixを作成

```nix
# /etc/nixos/flake.nix
{
  description = "My NixOS Configuration";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
  };

  outputs = { self, nixpkgs }: {
    nixosConfigurations.my-hostname = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ./configuration.nix
      ];
    };
  };
}
```

### 2. 設定を適用

```bash
cd /etc/nixos
sudo nixos-rebuild switch --flake .#my-hostname
```

## Flakesの主要コマンド

### 基本コマンド

```bash
# flake.lockを更新
nix flake update

# 特定の入力のみ更新
nix flake lock --update-input nixpkgs

# flakeの情報を表示
nix flake show

# flakeをチェック
nix flake check
```

### パッケージ操作

```bash
# パッケージを実行
nix run nixpkgs#hello

# 一時的なシェル
nix shell nixpkgs#vim nixpkgs#git

# パッケージをビルド
nix build nixpkgs#hello
```

## 実践例：開発環境のFlake化

```nix
# /etc/nixos/flake.nix
{
  description = "NixOS-WSL Development Environment";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
    nixos-wsl.url = "github:nix-community/NixOS-WSL";
    nixos-wsl.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = { self, nixpkgs, nixos-wsl }: {
    nixosConfigurations.dev-wsl = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";

      modules = [
        nixos-wsl.nixosModules.wsl

        ({ pkgs, ... }: {
          wsl = {
            enable = true;
            defaultUser = "dev";
          };

          users.users.dev = {
            isNormalUser = true;
            extraGroups = [ "wheel" ];
            shell = pkgs.zsh;
          };

          environment.systemPackages = with pkgs; [
            neovim
            zsh
            git
          ];

          programs.zsh = {
            enable = true;
            ohMyZsh.enable = true;
          };

          system.stateVersion = "24.05";
        })
      ];
    };
  };
}
```

## flake.lockについて

`flake.lock` は依存関係のバージョンを固定するファイルです。

```json
{
  "nodes": {
    "nixpkgs": {
      "locked": {
        "lastModified": 1234567890,
        "narHash": "sha256-...",
        "rev": "abc123...",
        "type": "github"
      }
    }
  }
}
```

- **バージョン管理に含める**: 環境の再現性を保証
- **定期的に更新**: セキュリティパッチを適用

## Flakesの利点

| 特徴 | 説明 |
|------|------|
| 再現性 | 同じflake.lockから同じ結果 |
| 純粋性 | 環境変数やチャンネルに依存しない |
| 構成性 | 他のflakeを簡単に組み合わせ |
| キャッシュ | 評価結果がキャッシュされる |

## 次のステップ

- [[11-Home Managerの活用]] - ユーザー環境の管理

## 関連リンク

- [[flake.nix リファレンス]]
- [[nixコマンド一覧]]
