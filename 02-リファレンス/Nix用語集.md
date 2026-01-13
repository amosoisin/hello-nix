# Nix用語集

#リファレンス #用語

## A

### Attribute Set（アトリビュートセット）
キーと値のペアの集合。Nix言語で最も重要なデータ構造。

```nix
{ name = "example"; version = "1.0"; }
```

詳細: [[アトリビュートセット]]

## C

### Channel（チャンネル）
Nixpkgsの特定のブランチを追跡する仕組み。`nixos-24.05`, `nixos-unstable` など。

```bash
sudo nix-channel --list
```

## D

### Derivation（派生）
パッケージをビルドするための「レシピ」。入力、ビルドスクリプト、出力を定義する。

詳細: [[派生(Derivation)とは]]

## F

### Flakes（フレーク）
Nixの実験的機能。依存関係のロックと純粋な評価を提供する。

詳細: [[10-Flakesの導入]]

## G

### Garbage Collection（ガベージコレクション）
使用されていないパッケージを削除するプロセス。

```bash
nix-collect-garbage -d
```

### Generation（世代）
プロファイルの各スナップショット。ロールバックに使用される。

## H

### Hash（ハッシュ）
パッケージの入力から計算される一意の識別子。`/nix/store/` 内のディレクトリ名の一部。

### Home Manager
ユーザー環境をNixで管理するツール。

詳細: [[11-Home Managerの活用]]

## I

### Impure（不純）
環境やシステム状態に依存する評価。Flakesではデフォルトで禁止。

## N

### Nix Expression（Nix式）
Nix言語で書かれたコード。`.nix` ファイル。

### Nix Store（Nixストア）
全てのパッケージが格納される `/nix/store/` ディレクトリ。

詳細: [[Nixストアとは]]

### Nixpkgs
80,000以上のパッケージを含むNixパッケージコレクション。

### NixOS
Nix言語で全システムを設定できるLinuxディストリビューション。

### nixos-rebuild
NixOSの設定を適用するコマンド。

詳細: [[nixos-rebuildコマンド]]

## O

### Overlay（オーバーレイ）
Nixpkgsのパッケージを上書きまたは追加する仕組み。

```nix
final: prev: {
  myPackage = prev.myPackage.override { ... };
}
```

## P

### Profile（プロファイル）
インストールされたパッケージの集合へのシンボリックリンク。

### Pure（純粋）
同じ入力に対して常に同じ出力を返す性質。

詳細: [[純粋性(Purity)とは]]

## R

### Reproducibility（再現性）
同じ設定から同じ環境を構築できる性質。Nixの主要な利点。

### Rollback（ロールバック）
以前の世代に戻すこと。

```bash
sudo nixos-rebuild switch --rollback
```

## S

### stdenv
標準ビルド環境。パッケージのビルドに使用される基本的なツールセット。

## W

### with式
アトリビュートセットのスコープを現在の式に持ち込む。

```nix
with pkgs; [ vim git ]
# pkgs.vim pkgs.git と同じ
```
