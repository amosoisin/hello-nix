# nixos-rebuildコマンド

#リファレンス #コマンド #NixOS

## 概要

`nixos-rebuild` は、NixOSの設定を適用するためのメインコマンドです。

## 基本的な使い方

```bash
sudo nixos-rebuild switch
```

## サブコマンド

### switch

設定を適用し、現在のセッションに反映：

```bash
sudo nixos-rebuild switch
```

- 新しい世代を作成
- サービスを再起動
- 現在のシェルに即時反映

### boot

設定を適用するが、次回起動時まで反映しない：

```bash
sudo nixos-rebuild boot
```

- ブートローダーを更新
- 現在のセッションには影響なし

### test

一時的に設定を適用（再起動すると戻る）：

```bash
sudo nixos-rebuild test
```

- 新しい世代を作成しない
- テスト用途

### build

設定をビルドするが適用しない：

```bash
sudo nixos-rebuild build
```

- エラーチェック用
- 適用前の確認

### dry-build

何がビルドされるか表示：

```bash
sudo nixos-rebuild dry-build
```

- 実際にはビルドしない
- 変更内容の確認

### build-vm

仮想マシンを作成：

```bash
nixos-rebuild build-vm
./result/bin/run-*-vm
```

- QEMUで実行可能なVMを生成
- 設定のテストに便利

## オプション

### --flake

Flakeから設定を読み込む：

```bash
sudo nixos-rebuild switch --flake .#hostname
sudo nixos-rebuild switch --flake /path/to/flake#hostname
sudo nixos-rebuild switch --flake github:user/repo#hostname
```

### --rollback

前の世代に戻す：

```bash
sudo nixos-rebuild switch --rollback
```

### --upgrade

チャンネルを更新してからリビルド：

```bash
sudo nixos-rebuild switch --upgrade
```

### --show-trace

エラー時のスタックトレースを表示：

```bash
sudo nixos-rebuild switch --show-trace
```

### -I

Nixパスを指定：

```bash
sudo nixos-rebuild switch -I nixpkgs=/path/to/nixpkgs
```

### --fast

一部のチェックをスキップ：

```bash
sudo nixos-rebuild switch --fast
```

## 世代管理

### 世代の一覧

```bash
sudo nix-env -p /nix/var/nix/profiles/system --list-generations
```

### 特定の世代に切り替え

```bash
sudo nix-env -p /nix/var/nix/profiles/system --switch-generation 42
```

### 古い世代を削除

```bash
sudo nix-collect-garbage -d
```

## リモートビルド

### --target-host

リモートホストに適用：

```bash
nixos-rebuild switch --target-host user@host --flake .#hostname
```

### --build-host

別のマシンでビルド：

```bash
nixos-rebuild switch --build-host builder@host --target-host user@target
```

## トラブルシューティング

### ビルドエラー

```bash
# 詳細なエラー情報
sudo nixos-rebuild switch --show-trace

# ドライランで確認
sudo nixos-rebuild dry-build
```

### ロールバック

```bash
# 直前の世代に戻す
sudo nixos-rebuild switch --rollback

# ブート時に選択
# GRUBメニューから過去の世代を選択
```

### ディスク容量不足

```bash
# ガベージコレクション
sudo nix-collect-garbage -d

# 特定の古さ以上を削除
sudo nix-collect-garbage --delete-older-than 7d
```

## 実践的なワークフロー

```bash
# 1. 設定を編集
sudo nano /etc/nixos/configuration.nix

# 2. 構文チェック
sudo nixos-rebuild dry-build

# 3. 適用
sudo nixos-rebuild switch

# 4. 問題があればロールバック
sudo nixos-rebuild switch --rollback
```

## Flakesを使用したワークフロー

```bash
# 1. flake.nixを編集
nano /etc/nixos/flake.nix

# 2. 入力を更新（必要に応じて）
nix flake update

# 3. 適用
sudo nixos-rebuild switch --flake .#hostname

# 4. 問題があればロールバック
sudo nixos-rebuild switch --rollback
```

## 関連リンク

- [[nixコマンド一覧]]
- [[configuration.nix リファレンス]]
- [[flake.nix リファレンス]]
