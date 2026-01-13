# 純粋性(Purity)とは

#リファレンス #概念

## 概要

**純粋性（Purity）** は、Nixの中核的な概念です。同じ入力に対して常に同じ出力を返す性質を指します。

## 純粋な関数

数学における純粋な関数：

```
f(x) = x + 1

f(5) は常に 6
```

Nixにおける純粋な関数：

```nix
let
  add = a: b: a + b;
in
  add 1 2  # 常に 3
```

## Nixにおける純粋性

### 純粋な評価

```nix
# 純粋: 入力のみに依存
let
  config = {
    name = "my-package";
    version = "1.0";
  };
in
  "${config.name}-${config.version}"  # 常に "my-package-1.0"
```

### 不純な評価（避けるべき）

```nix
# 不純: 環境変数に依存
builtins.getEnv "HOME"  # 実行環境によって異なる

# 不純: 現在時刻に依存
builtins.currentTime    # 実行時刻によって異なる
```

## なぜ純粋性が重要か

### 1. 再現性

```
同じ flake.nix + flake.lock → 常に同じビルド結果
```

### 2. キャッシュの有効活用

純粋なビルドは、ハッシュで正確に識別できます：

```
入力が同じ → ハッシュが同じ → キャッシュから取得可能
```

### 3. デバッグの容易さ

純粋なシステムでは、問題の原因を特定しやすい：
- 環境依存の問題がない
- 「私のマシンでは動く」問題が起きにくい

## Flakesと純粋性

Flakesは純粋性を強制します：

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
  };

  outputs = { nixpkgs, ... }: {
    # nixpkgsのバージョンは flake.lock で固定される
    # 環境変数やチャンネルには依存しない
  };
}
```

### 不純な評価が必要な場合

```bash
# --impure フラグで不純な評価を許可
nix build --impure
```

## ビルドの純粋性

### サンドボックス

Nixはビルドをサンドボックス内で実行します：

- ネットワークアクセスなし
- 明示的に指定された依存関係のみ使用可能
- `/nix/store` 以外へのアクセス制限

### 固定出力派生（Fixed-Output Derivation）

ネットワークアクセスが必要な場合（ソースのダウンロードなど）：

```nix
fetchurl {
  url = "https://example.com/source.tar.gz";
  sha256 = "...";  # 出力ハッシュを事前に指定
}
```

ハッシュが一致しないとビルドが失敗します。

## 純粋性のレベル

| レベル | 説明 | 例 |
|--------|------|-----|
| 式の評価 | Nix式の評価結果 | `let x = 1 + 1; in x` |
| 派生の評価 | .drvファイルの生成 | `nix-instantiate` |
| ビルド | 実際のビルド処理 | `nix-build` |

## 関連リンク

- [[派生(Derivation)とは]]
- [[10-Flakesの導入]]
- [[Nix用語集]]
