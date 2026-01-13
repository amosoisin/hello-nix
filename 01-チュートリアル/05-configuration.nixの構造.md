# configuration.nixの構造

#チュートリアル #NixOS #設定

## 概要

`configuration.nix`はNixOSのメイン設定ファイルです。このファイルでシステムの全てを定義します。

## 基本構造

```nix
{ config, pkgs, ... }:

{
  imports = [
    ./hardware-configuration.nix
  ];

  # 設定項目...
}
```

### 関数の引数

| 引数 | 説明 |
|------|------|
| `config` | 現在の設定値へのアクセス |
| `pkgs` | Nixpkgsパッケージセット |
| `lib` | ユーティリティ関数 |
| `...` | その他の引数（柔軟性のため） |

## 主要な設定セクション

### システム基本設定

```nix
{
  # ホスト名
  networking.hostName = "my-nixos";

  # タイムゾーン
  time.timeZone = "Asia/Tokyo";

  # ロケール
  i18n.defaultLocale = "ja_JP.UTF-8";

  # システムバージョン（変更しない）
  system.stateVersion = "24.05";
}
```

### パッケージ

```nix
{
  # システム全体で使用可能なパッケージ
  environment.systemPackages = with pkgs; [
    vim
    git
    curl
    wget
  ];

  # 特定のパッケージを許可（非自由ソフトウェアなど）
  nixpkgs.config.allowUnfree = true;
}
```

### ユーザー設定

```nix
{
  users.users.myuser = {
    isNormalUser = true;
    description = "My User";
    extraGroups = [ "wheel" "networkmanager" ];
    shell = pkgs.zsh;
  };
}
```

### サービス

```nix
{
  # SSHサーバー
  services.openssh.enable = true;

  # Dockerの有効化
  virtualisation.docker.enable = true;
}
```

### プログラム

```nix
{
  # zshを有効化
  programs.zsh.enable = true;

  # Gitの設定
  programs.git = {
    enable = true;
    config = {
      user.name = "Your Name";
      user.email = "your@email.com";
    };
  };
}
```

### ネットワーク

```nix
{
  networking = {
    hostName = "my-nixos";
    networkmanager.enable = true;

    # ファイアウォール
    firewall = {
      enable = true;
      allowedTCPPorts = [ 22 80 443 ];
    };
  };
}
```

## 設定の分割

大きな設定ファイルは複数のファイルに分割できます。

```nix
# configuration.nix
{
  imports = [
    ./hardware-configuration.nix
    ./packages.nix
    ./users.nix
    ./services.nix
  ];
}
```

```nix
# packages.nix
{ pkgs, ... }:
{
  environment.systemPackages = with pkgs; [
    vim
    git
  ];
}
```

## 実践例：開発環境

```nix
{ config, pkgs, ... }:

{
  imports = [
    ./hardware-configuration.nix
  ];

  # 基本設定
  networking.hostName = "dev-machine";
  time.timeZone = "Asia/Tokyo";

  # 開発ツール
  environment.systemPackages = with pkgs; [
    # エディタ
    neovim

    # シェル
    zsh
    oh-my-zsh

    # 開発ツール
    git
    curl
    wget

    # ビルドツール
    gcc
    gnumake
  ];

  # zshの有効化
  programs.zsh = {
    enable = true;
    ohMyZsh = {
      enable = true;
      theme = "robbyrussell";
      plugins = [ "git" "docker" ];
    };
  };

  # ユーザー設定
  users.users.developer = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    shell = pkgs.zsh;
  };

  system.stateVersion = "24.05";
}
```

## 設定のテスト

```bash
# 構文チェック
nixos-rebuild dry-build

# 仮想マシンでテスト
nixos-rebuild build-vm
```

## 次のステップ

- [[06-NixOS-WSLの特徴]] - WSL環境での特殊な設定

## 関連リンク

- [[configuration.nix リファレンス]]
- [[nixos-rebuildコマンド]]
