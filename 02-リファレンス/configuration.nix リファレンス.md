# configuration.nix リファレンス

#リファレンス #設定

## 概要

`/etc/nixos/configuration.nix` はNixOSのメイン設定ファイルです。

## 基本構造

```nix
{ config, pkgs, lib, ... }:

{
  imports = [
    ./hardware-configuration.nix
  ];

  # 設定項目
}
```

## システム基本設定

### ホスト名とネットワーク

```nix
{
  networking.hostName = "my-nixos";
  networking.networkmanager.enable = true;
}
```

### タイムゾーンとロケール

```nix
{
  time.timeZone = "Asia/Tokyo";
  i18n.defaultLocale = "ja_JP.UTF-8";
  i18n.extraLocaleSettings = {
    LC_TIME = "ja_JP.UTF-8";
  };
}
```

### 状態バージョン

```nix
{
  # 変更しない！
  system.stateVersion = "24.05";
}
```

## パッケージ管理

### システムパッケージ

```nix
{
  environment.systemPackages = with pkgs; [
    vim
    git
    curl
    wget
  ];
}
```

### 非自由ソフトウェアの許可

```nix
{
  nixpkgs.config.allowUnfree = true;
}
```

### 特定パッケージの許可

```nix
{
  nixpkgs.config.allowUnfreePredicate = pkg:
    builtins.elem (lib.getName pkg) [
      "vscode"
      "slack"
    ];
}
```

## ユーザー管理

### 通常ユーザー

```nix
{
  users.users.myuser = {
    isNormalUser = true;
    description = "My User";
    extraGroups = [ "wheel" "networkmanager" "docker" ];
    shell = pkgs.zsh;
    initialPassword = "changeme";  # 初回ログイン用
  };
}
```

### SSH公開鍵

```nix
{
  users.users.myuser = {
    openssh.authorizedKeys.keys = [
      "ssh-ed25519 AAAA... user@host"
    ];
  };
}
```

## サービス

### SSH

```nix
{
  services.openssh = {
    enable = true;
    settings = {
      PermitRootLogin = "no";
      PasswordAuthentication = false;
    };
  };
}
```

### Docker

```nix
{
  virtualisation.docker = {
    enable = true;
    enableOnBoot = true;
  };
}
```

### Nginx

```nix
{
  services.nginx = {
    enable = true;
    virtualHosts."example.com" = {
      root = "/var/www/example";
    };
  };
}
```

## プログラム設定

### zsh

```nix
{
  programs.zsh = {
    enable = true;
    ohMyZsh = {
      enable = true;
      theme = "robbyrussell";
      plugins = [ "git" "docker" ];
    };
  };
}
```

### Git

```nix
{
  programs.git = {
    enable = true;
    config = {
      init.defaultBranch = "main";
    };
  };
}
```

### Neovim

```nix
{
  programs.neovim = {
    enable = true;
    defaultEditor = true;
    viAlias = true;
    vimAlias = true;
  };
}
```

## ファイアウォール

```nix
{
  networking.firewall = {
    enable = true;
    allowedTCPPorts = [ 22 80 443 ];
    allowedUDPPorts = [ ];
  };
}
```

## Nix設定

### Flakesの有効化

```nix
{
  nix.settings.experimental-features = [ "nix-command" "flakes" ];
}
```

### ガベージコレクション

```nix
{
  nix.gc = {
    automatic = true;
    dates = "weekly";
    options = "--delete-older-than 7d";
  };
}
```

### バイナリキャッシュ

```nix
{
  nix.settings = {
    substituters = [
      "https://cache.nixos.org"
      "https://nix-community.cachix.org"
    ];
    trusted-public-keys = [
      "cache.nixos.org-1:..."
      "nix-community.cachix.org-1:..."
    ];
  };
}
```

## 環境変数

```nix
{
  environment.variables = {
    EDITOR = "nvim";
  };

  environment.sessionVariables = {
    PATH = [ "$HOME/.local/bin" ];
  };
}
```

## フォント

```nix
{
  fonts = {
    enableDefaultPackages = true;
    packages = with pkgs; [
      noto-fonts
      noto-fonts-cjk
      (nerdfonts.override { fonts = [ "FiraCode" ]; })
    ];
  };
}
```

## 完全な例

```nix
{ config, pkgs, ... }:

{
  imports = [
    ./hardware-configuration.nix
  ];

  # 基本設定
  networking.hostName = "my-nixos";
  time.timeZone = "Asia/Tokyo";
  i18n.defaultLocale = "ja_JP.UTF-8";

  # Nix設定
  nix.settings.experimental-features = [ "nix-command" "flakes" ];

  # パッケージ
  nixpkgs.config.allowUnfree = true;
  environment.systemPackages = with pkgs; [
    neovim
    git
    curl
  ];

  # プログラム
  programs.zsh = {
    enable = true;
    ohMyZsh.enable = true;
  };

  # ユーザー
  users.users.dev = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    shell = pkgs.zsh;
  };

  # サービス
  services.openssh.enable = true;

  system.stateVersion = "24.05";
}
```

## 関連リンク

- [[05-configuration.nixの構造]]
- [[nixos-rebuildコマンド]]
- [[flake.nix リファレンス]]
