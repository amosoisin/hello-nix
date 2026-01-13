# 派生(Derivation)とは

#リファレンス #概念

## 概要

**派生（Derivation）** は、Nixにおけるパッケージビルドの「レシピ」です。何をどのようにビルドするかを定義します。

## 基本概念

派生は以下の要素を指定します：

1. **name**: パッケージ名
2. **system**: ターゲットアーキテクチャ
3. **builder**: ビルドスクリプト
4. **入力**: 依存関係（他の派生やソースファイル）
5. **環境変数**: ビルド時に設定される変数

## .drvファイル

派生はNixストア内に `.drv` ファイルとして保存されます：

```
/nix/store/...-hello.drv
```

内容を表示：
```bash
nix derivation show /nix/store/...-hello.drv
```

## 派生の作成

### builtins.derivation（低レベル）

```nix
builtins.derivation {
  name = "hello";
  system = "x86_64-linux";
  builder = "${pkgs.bash}/bin/bash";
  args = [ "-c" "echo Hello > $out" ];
}
```

### stdenv.mkDerivation（推奨）

```nix
stdenv.mkDerivation {
  pname = "hello";
  version = "1.0";

  src = fetchurl {
    url = "https://example.com/hello-1.0.tar.gz";
    sha256 = "...";
  };

  buildInputs = [ ];

  buildPhase = ''
    make
  '';

  installPhase = ''
    mkdir -p $out/bin
    cp hello $out/bin/
  '';
}
```

## ビルドフェーズ

`stdenv.mkDerivation` は以下のフェーズを実行します：

| フェーズ | 説明 |
|---------|------|
| unpackPhase | ソースを展開 |
| patchPhase | パッチを適用 |
| configurePhase | ./configure を実行 |
| buildPhase | make を実行 |
| checkPhase | テストを実行 |
| installPhase | インストール |
| fixupPhase | パスの修正など |

## $out

`$out` は、ビルド結果の出力先ディレクトリを指します：

```nix
installPhase = ''
  mkdir -p $out/bin
  cp myprogram $out/bin/
'';
```

ビルド後、`$out` は `/nix/store/<hash>-<name>-<version>/` になります。

## 派生の評価とビルド

```bash
# 派生を評価（.drvファイル生成）
nix-instantiate ./default.nix

# ビルド
nix-build ./default.nix

# または（新コマンド）
nix build
```

## 依存関係

### buildInputs

ビルド時に必要な依存関係：

```nix
buildInputs = [ openssl zlib ];
```

### nativeBuildInputs

ビルドツール（クロスコンパイル時に重要）：

```nix
nativeBuildInputs = [ cmake pkg-config ];
```

### propagatedBuildInputs

依存先に伝播する依存関係：

```nix
propagatedBuildInputs = [ python3 ];
```

## 実践例

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.stdenv.mkDerivation {
  pname = "my-script";
  version = "1.0";

  src = ./.;

  nativeBuildInputs = [ pkgs.makeWrapper ];

  installPhase = ''
    mkdir -p $out/bin
    cp my-script.sh $out/bin/my-script
    chmod +x $out/bin/my-script
    wrapProgram $out/bin/my-script \
      --prefix PATH : ${pkgs.lib.makeBinPath [ pkgs.curl ]}
  '';
}
```

## 関連リンク

- [[Nixストアとは]]
- [[純粋性(Purity)とは]]
- [[Nix用語集]]
