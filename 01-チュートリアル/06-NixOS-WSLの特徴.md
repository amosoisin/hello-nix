# NixOS-WSLの特徴

#チュートリアル #NixOS #WSL

## 概要

**NixOS-WSL**は、Windows Subsystem for Linux上でNixOSを実行するためのプロジェクトです。

- リポジトリ: https://github.com/nix-community/NixOS-WSL

## インストール方法

### 1. WSL2の有効化

PowerShell（管理者）で実行：
```powershell
wsl --install
```

### 2. NixOS-WSLのダウンロード

1. [Releases](https://github.com/nix-community/NixOS-WSL/releases)から最新の`nixos-wsl.tar.gz`をダウンロード
2. インポート：

```powershell
wsl --import NixOS C:\Users\YourName\NixOS\ nixos-wsl.tar.gz
```

### 3. 初回起動

```powershell
wsl -d NixOS
```

## NixOS-WSL固有の設定

### 基本設定

```nix
# /etc/nixos/configuration.nix
{ config, pkgs, ... }:

{
  imports = [
    <nixos-wsl/modules>  # NixOS-WSLモジュールの読み込み
  ];

  wsl = {
    enable = true;
    defaultUser = "nixos";

    # Windowsとの相互運用
    interop = {
      register = true;        # .exe関連付け
      includePath = true;     # WindowsのPATHを継承
    };
  };
}
```

### ユーザー設定

```nix
{
  wsl.defaultUser = "myuser";

  users.users.myuser = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    shell = pkgs.zsh;
  };
}
```

## WSL特有の注意点

### 1. ファイルシステム

| パス | 説明 |
|-----|------|
| `/mnt/c/` | Cドライブ |
| `/mnt/d/` | Dドライブ |
| `~` | Linux側のホームディレクトリ |

**推奨**: Linuxのプロジェクトはできるだけ`~`配下に置く（パフォーマンス向上）

### 2. サービスの制限

- WSLではsystemdが限定的にサポート
- 一部のサービスは動作しない場合がある

```nix
{
  # WSL2でsystemdを有効化
  wsl.useWindowsDriver = true;
}
```

### 3. ネットワーク

WSLのネットワークはWindowsホストと共有されます。

### 4. GUI アプリケーション

WSLg（Windows 11）でGUIアプリが使用可能：

```nix
{
  environment.systemPackages = with pkgs; [
    firefox  # GUIアプリも動作
  ];
}
```

## 設定の適用

```bash
# 設定を適用
sudo nixos-rebuild switch

# 再起動が必要な場合
wsl --shutdown
wsl -d NixOS
```

## トラブルシューティング

### NixOS-WSLが起動しない

```powershell
# WSLのステータス確認
wsl --list --verbose

# 再起動
wsl --shutdown
```

### 設定変更後に問題発生

```bash
# 前の世代にロールバック
sudo nixos-rebuild switch --rollback
```

## 実践例：開発環境

```nix
{ config, pkgs, ... }:

{
  imports = [
    <nixos-wsl/modules>
  ];

  wsl = {
    enable = true;
    defaultUser = "dev";
  };

  # 開発ユーザー
  users.users.dev = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    shell = pkgs.zsh;
  };

  # 開発ツール
  environment.systemPackages = with pkgs; [
    neovim
    zsh
    git
    curl
  ];

  # zsh + oh-my-zsh
  programs.zsh = {
    enable = true;
    ohMyZsh.enable = true;
  };

  system.stateVersion = "24.05";
}
```

## 次のステップ

- [[07-最初のパッケージインストール]] - 実際にパッケージをインストールする

## 関連リンク

- [[トラブルシューティング]]
- [[環境構築ログ]]
