# NixOSの仕組み

#チュートリアル #NixOS

## 概要

**NixOS**は、Nix言語でシステム全体を設定できるLinuxディストリビューションです。

## NixOSの特徴

### 1. 全システムが宣言的

```nix
# /etc/nixos/configuration.nix
{
  # ホスト名
  networking.hostName = "my-nixos";

  # タイムゾーン
  time.timeZone = "Asia/Tokyo";

  # インストールするパッケージ
  environment.systemPackages = with pkgs; [
    vim
    git
  ];

  # サービスの有効化
  services.openssh.enable = true;
}
```

### 2. アトミックな更新とロールバック

```bash
# システムを再構築
sudo nixos-rebuild switch

# 前の世代に戻す
sudo nixos-rebuild switch --rollback
```

### 3. ブート時に世代を選択可能

GRUBメニューから過去の任意の世代を選んで起動できます。

## NixOSのディレクトリ構造

```
/etc/nixos/
├── configuration.nix    # メインの設定ファイル
├── hardware-configuration.nix  # ハードウェア固有の設定
└── (その他のモジュール)

/nix/store/              # 全てのパッケージ
/nix/var/nix/profiles/   # プロファイル（世代管理）
```

## 設定の適用フロー

```
1. configuration.nix を編集
       ↓
2. sudo nixos-rebuild switch
       ↓
3. Nixが設定を評価し、必要なパッケージをビルド/ダウンロード
       ↓
4. 新しい世代が作成される
       ↓
5. シンボリックリンクが新しい世代を指すように更新
       ↓
6. 必要に応じてサービスを再起動
```

## NixOSモジュールシステム

NixOSは**モジュールシステム**を使用して設定を構造化します。

```nix
# モジュールの基本構造
{ config, pkgs, ... }:
{
  options = {
    # このモジュールが提供するオプション
  };

  config = {
    # オプションに基づく実際の設定
  };
}
```

多くの場合、`config` のみを記述します：

```nix
{ config, pkgs, ... }:
{
  # これは暗黙的に config = { ... } となる
  services.nginx.enable = true;
}
```

## チャンネルとNixpkgs

```bash
# チャンネルの一覧
sudo nix-channel --list

# チャンネルの更新
sudo nix-channel --update
```

### 主要なチャンネル

| チャンネル | 説明 |
|-----------|------|
| nixos-24.05 | 安定版（2024年5月） |
| nixos-unstable | 最新版（不安定） |

## 次のステップ

- [[05-configuration.nixの構造]] - 設定ファイルを詳しく学ぶ

## 関連リンク

- [[configuration.nix リファレンス]]
- [[nixos-rebuildコマンド]]
