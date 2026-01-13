# Nix言語の基礎

#チュートリアル #Nix言語

## 概要

Nix言語は**純粋関数型**のプログラミング言語です。パッケージのビルド手順やシステム設定を記述するために設計されています。

## 基本的なデータ型

### 数値

```nix
42        # 整数
3.14      # 浮動小数点数
```

### 文字列

```nix
"hello"                     # 基本的な文字列
''
  複数行の
  文字列
''                          # 複数行文字列（インデント自動調整）

"Hello ${name}"             # 文字列補間
```

### ブール値

```nix
true
false
```

### パス

```nix
./relative/path             # 相対パス
/absolute/path              # 絶対パス
```

### リスト

```nix
[ 1 2 3 ]                   # 数値のリスト
[ "a" "b" "c" ]             # 文字列のリスト
[ 1 "mixed" true ]          # 混合リスト（可能だが非推奨）
```

### アトリビュートセット（Attribute Set）

最も重要なデータ構造です。

```nix
{
  name = "my-package";
  version = "1.0";
  meta = {
    description = "説明";
  };
}
```

詳細は [[アトリビュートセット]] を参照。

## 演算子

```nix
# 算術演算
1 + 2           # 3
5 - 3           # 2
2 * 3           # 6
10 / 3          # 3（整数除算）

# 文字列連結
"Hello" + " " + "World"     # "Hello World"

# リスト連結
[ 1 2 ] ++ [ 3 4 ]          # [ 1 2 3 4 ]

# アトリビュートセットのマージ
{ a = 1; } // { b = 2; }    # { a = 1; b = 2; }

# 比較
1 == 1          # true
1 != 2          # true
1 < 2           # true

# 論理演算
true && false   # false
true || false   # true
!true           # false
```

## 変数とlet式

```nix
let
  x = 1;
  y = 2;
in
  x + y         # 3
```

## 条件分岐

```nix
if condition
then "yes"
else "no"
```

## 関数

Nix言語の関数は常に**1つの引数**を取ります。

```nix
# 基本的な関数
x: x + 1                    # 引数xを取り、x + 1を返す

# 関数の適用
(x: x + 1) 5                # 6

# 名前付き関数（letで束縛）
let
  addOne = x: x + 1;
in
  addOne 5                  # 6

# 複数引数（カリー化）
let
  add = x: y: x + y;
in
  add 1 2                   # 3
```

詳細は [[関数の書き方]] を参照。

## with式

```nix
let
  attrs = { a = 1; b = 2; };
in
  with attrs; a + b         # 3（attrs.a + attrs.bと同じ）
```

## inherit

```nix
let
  name = "my-package";
  version = "1.0";
in
{
  inherit name version;     # { name = "my-package"; version = "1.0"; }
}
```

## import

他のNixファイルを読み込みます。

```nix
import ./other-file.nix     # other-file.nixの評価結果を返す
```

## 実践例

```nix
# シンプルなパッケージ設定
let
  pkgs = import <nixpkgs> {};
in
{
  environment.systemPackages = with pkgs; [
    vim
    git
    curl
  ];
}
```

## 次のステップ

- [[03-Nixパッケージマネージャー]] - パッケージ管理の仕組みを学ぶ

## 関連リンク

- [[Nix言語チートシート]]
- [[よく使う組み込み関数]]
