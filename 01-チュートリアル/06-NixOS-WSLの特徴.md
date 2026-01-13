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

## インストール直後の初期設定

NixOS-WSLをインストールした直後に行うべき設定手順です。

### 1. チャンネルの確認と更新

```bash
# 現在のチャンネルを確認
sudo nix-channel --list

# チャンネルを更新
sudo nix-channel --update
```

### 2. 初回リビルド

```bash
# 初回のシステムリビルド
sudo nixos-rebuild switch
```

### 3. デフォルトユーザーの確認

初期状態ではユーザーは `nixos` です。必要に応じて変更：

```nix
{
  wsl.defaultUser = "yourname";

  users.users.yourname = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];  # sudoを使用可能に
  };
}
```

### 4. 基本的な開発ツールの導入

```nix
{
  environment.systemPackages = with pkgs; [
    git
    curl
    wget
    vim
  ];
}
```

### 5. タイムゾーンとロケールの設定

```nix
{
  time.timeZone = "Asia/Tokyo";

  i18n.defaultLocale = "ja_JP.UTF-8";
  i18n.extraLocaleSettings = {
    LC_TIME = "ja_JP.UTF-8";
  };
}
```

## プロキシ環境下での設定

企業ネットワークなどプロキシ環境下でNixOS-WSLを使用する場合の設定方法です。

### 環境変数によるプロキシ設定

#### システム全体の設定（configuration.nix）

```nix
{
  # 環境変数でプロキシを設定
  environment.variables = {
    HTTP_PROXY = "http://proxy.example.com:8080";
    HTTPS_PROXY = "http://proxy.example.com:8080";
    NO_PROXY = "localhost,127.0.0.1,.local";

    # 小文字版も設定（一部ツールで必要）
    http_proxy = "http://proxy.example.com:8080";
    https_proxy = "http://proxy.example.com:8080";
    no_proxy = "localhost,127.0.0.1,.local";
  };
}
```

#### 認証付きプロキシの場合

```nix
{
  environment.variables = {
    HTTP_PROXY = "http://username:password@proxy.example.com:8080";
    HTTPS_PROXY = "http://username:password@proxy.example.com:8080";
    # ...
  };
}
```

**注意**: パスワードに特殊文字が含まれる場合はURLエンコードが必要です。

### Nix専用のプロキシ設定

Nixデーモンのプロキシ設定：

```nix
{
  nix.settings = {
    # substituter（バイナリキャッシュ）へのアクセス用
    proxy = "http://proxy.example.com:8080";
  };
}
```

### Git のプロキシ設定

```nix
{
  programs.git = {
    enable = true;
    config = {
      http = {
        proxy = "http://proxy.example.com:8080";
      };
      https = {
        proxy = "http://proxy.example.com:8080";
      };
    };
  };
}
```

または、ユーザー単位で設定：

```bash
git config --global http.proxy http://proxy.example.com:8080
git config --global https.proxy http://proxy.example.com:8080
```

### curlのプロキシ設定

```nix
{
  environment.etc."curlrc".text = ''
    proxy = "http://proxy.example.com:8080"
  '';
}
```

### wgetのプロキシ設定

```nix
{
  environment.etc."wgetrc".text = ''
    http_proxy = http://proxy.example.com:8080
    https_proxy = http://proxy.example.com:8080
    use_proxy = on
  '';
}
```

### プロキシ設定の完全な例

```nix
{ config, pkgs, ... }:

let
  proxyServer = "http://proxy.example.com:8080";
  noProxy = "localhost,127.0.0.1,.local";
in
{
  imports = [
    <nixos-wsl/modules>
  ];

  wsl = {
    enable = true;
    defaultUser = "dev";
  };

  # システム全体のプロキシ環境変数
  environment.variables = {
    HTTP_PROXY = proxyServer;
    HTTPS_PROXY = proxyServer;
    NO_PROXY = noProxy;
    http_proxy = proxyServer;
    https_proxy = proxyServer;
    no_proxy = noProxy;
  };

  # Nixデーモンのプロキシ
  nix.settings.proxy = proxyServer;

  # Git設定
  programs.git = {
    enable = true;
    config = {
      http.proxy = proxyServer;
      https.proxy = proxyServer;
    };
  };

  system.stateVersion = "24.05";
}
```

### プロキシ設定のトラブルシューティング

#### 接続テスト

```bash
# 環境変数の確認
env | grep -i proxy

# 接続テスト
curl -v https://cache.nixos.org
```

#### よくある問題

| 症状 | 原因 | 解決策 |
|-----|------|--------|
| `Connection refused` | プロキシURLが間違っている | URLとポートを確認 |
| `407 Proxy Authentication Required` | 認証情報が不足 | ユーザー名/パスワードを追加 |
| `SSL certificate problem` | プロキシがSSLを中継 | 証明書の設定を確認 |

#### SSL証明書の問題（企業プロキシ）

企業プロキシがSSL通信を中継している場合、CA証明書の追加が必要：

```nix
{
  security.pki.certificateFiles = [
    /path/to/corporate-ca.crt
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
