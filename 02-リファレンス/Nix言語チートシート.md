# Nix言語チートシート

#リファレンス #Nix言語

## データ型

```nix
# 数値
42
3.14

# 文字列
"hello"
''
  複数行
  文字列
''
"補間: ${name}"

# ブール
true
false

# null
null

# パス
./relative/path
/absolute/path

# リスト
[ 1 2 3 ]

# アトリビュートセット
{ key = "value"; }
```

## 演算子

```nix
# 算術
1 + 2       # 3
5 - 3       # 2
2 * 3       # 6
10 / 3      # 3

# 文字列連結
"a" + "b"   # "ab"

# リスト連結
[ 1 ] ++ [ 2 ]  # [ 1 2 ]

# アトリビュートセットのマージ
{ a = 1; } // { b = 2; }  # { a = 1; b = 2; }

# 比較
1 == 1      # true
1 != 2      # true
1 < 2       # true
1 <= 2      # true
1 > 0       # true
1 >= 1      # true

# 論理
true && false   # false
true || false   # true
!true           # false

# アトリビュートの存在確認
{ a = 1; } ? a  # true
{ a = 1; } ? b  # false

# デフォルト値
null or "default"   # "default"
"value" or "default" # "value"
```

## 変数束縛

```nix
# let式
let
  x = 1;
  y = 2;
in
  x + y  # 3

# rec（再帰的）
rec {
  x = 1;
  y = x + 1;  # xを参照可能
}
```

## 条件分岐

```nix
if condition
then "yes"
else "no"
```

## 関数

```nix
# 無名関数
x: x + 1

# 複数引数（カリー化）
a: b: a + b

# 適用
(x: x + 1) 5  # 6

# アトリビュートセットを引数に
{ a, b }: a + b

# デフォルト値
{ a, b ? 0 }: a + b

# 追加の引数を許可
{ a, b, ... }: a + b

# @パターン
args@{ a, b, ... }: args.c or 0
```

## with式

```nix
let
  pkgs = { vim = "vim-pkg"; git = "git-pkg"; };
in
  with pkgs; [ vim git ]
# [ "vim-pkg" "git-pkg" ]
```

## inherit

```nix
let
  name = "hello";
  version = "1.0";
in {
  inherit name version;
  # name = name; version = version; と同じ
}

# 別のセットから
let
  src = { a = 1; b = 2; };
in {
  inherit (src) a b;
}
```

## import

```nix
import ./file.nix

# 引数付き
import ./file.nix { inherit pkgs; }
```

## アトリビュートアクセス

```nix
set.attr
set."attr with spaces"
set.nested.attr

# 安全なアクセス
set.attr or "default"

# 動的アクセス
set.${varName}
```

## assert

```nix
assert condition; expression

# 例
assert x > 0; x * 2
```

## 実践パターン

```nix
# パッケージリスト
environment.systemPackages = with pkgs; [
  vim
  git
  curl
];

# オーバーライド
package.override { enableFeature = true; }

# オーバーレイ
final: prev: {
  myPackage = prev.myPackage.overrideAttrs (old: {
    version = "2.0";
  });
}
```

## 関連リンク

- [[よく使う組み込み関数]]
- [[アトリビュートセット]]
- [[関数の書き方]]
