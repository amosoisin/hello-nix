# Neovimの設定

#チュートリアル #実践 #neovim

## 概要

このチュートリアルでは、NixOSでNeovimを設定します。

## 基本的なインストール

### 方法1: シンプルにインストール

```nix
{
  environment.systemPackages = with pkgs; [
    neovim
  ];
}
```

### 方法2: programs.neovimを使用（推奨）

```nix
{
  programs.neovim = {
    enable = true;
    defaultEditor = true;  # デフォルトエディタに設定
    viAlias = true;        # viコマンドでneovimを起動
    vimAlias = true;       # vimコマンドでneovimを起動
  };
}
```

## 設定ファイルの配置

Neovimの設定は通常 `~/.config/nvim/` に配置します。

### 方法1: 手動で設定ファイルを作成

```bash
mkdir -p ~/.config/nvim
nvim ~/.config/nvim/init.lua
```

### 方法2: NixOSで設定を管理

```nix
{
  programs.neovim = {
    enable = true;
    defaultEditor = true;

    configure = {
      customRC = ''
        " 基本設定
        set number
        set relativenumber
        set expandtab
        set tabstop=2
        set shiftwidth=2
        set smartindent
        set termguicolors
      '';

      packages.myVimPackage = with pkgs.vimPlugins; {
        start = [
          # 起動時に読み込むプラグイン
          vim-nix          # Nix構文ハイライト
          nvim-treesitter
        ];
        opt = [
          # 必要に応じて読み込むプラグイン
        ];
      };
    };
  };
}
```

## Luaベースの設定

### init.luaの例

```lua
-- ~/.config/nvim/init.lua

-- 基本設定
vim.opt.number = true
vim.opt.relativenumber = true
vim.opt.expandtab = true
vim.opt.tabstop = 2
vim.opt.shiftwidth = 2
vim.opt.smartindent = true
vim.opt.termguicolors = true
vim.opt.signcolumn = "yes"

-- クリップボード
vim.opt.clipboard = "unnamedplus"

-- 検索
vim.opt.ignorecase = true
vim.opt.smartcase = true

-- キーマップ
vim.g.mapleader = " "

-- 基本的なキーマップ
vim.keymap.set("n", "<leader>w", ":w<CR>")
vim.keymap.set("n", "<leader>q", ":q<CR>")
```

## プラグインの追加

### NixOSでプラグインを管理

```nix
{
  programs.neovim = {
    enable = true;

    configure = {
      packages.myVimPackage = with pkgs.vimPlugins; {
        start = [
          # ファイルツリー
          nvim-tree-lua
          nvim-web-devicons

          # 補完
          nvim-cmp
          cmp-nvim-lsp

          # LSP
          nvim-lspconfig

          # 見た目
          tokyonight-nvim
          lualine-nvim

          # ファジーファインダー
          telescope-nvim
          plenary-nvim

          # Git
          vim-fugitive
          gitsigns-nvim

          # Nix
          vim-nix

          # Treesitter
          (nvim-treesitter.withPlugins (p: [
            p.nix
            p.lua
            p.python
            p.javascript
            p.typescript
          ]))
        ];
      };
    };
  };
}
```

## 完全な設定例

```nix
# /etc/nixos/configuration.nix
{ config, pkgs, ... }:

{
  # Neovim
  programs.neovim = {
    enable = true;
    defaultEditor = true;
    viAlias = true;
    vimAlias = true;

    configure = {
      customRC = ''
        lua << EOF
        -- 基本設定
        vim.opt.number = true
        vim.opt.relativenumber = true
        vim.opt.expandtab = true
        vim.opt.tabstop = 2
        vim.opt.shiftwidth = 2
        vim.opt.termguicolors = true
        vim.opt.signcolumn = "yes"
        vim.opt.clipboard = "unnamedplus"

        -- リーダーキー
        vim.g.mapleader = " "
        EOF
      '';

      packages.myVimPackage = with pkgs.vimPlugins; {
        start = [
          vim-nix
          nvim-treesitter
          telescope-nvim
          plenary-nvim
        ];
      };
    };
  };

  # 依存パッケージ
  environment.systemPackages = with pkgs; [
    ripgrep     # Telescope用
    fd          # Telescope用
    gcc         # Treesitter用
  ];
}
```

## Home Managerを使用する場合

より柔軟な設定が可能です（[[11-Home Managerの活用]]参照）。

```nix
# home.nix
{
  programs.neovim = {
    enable = true;
    defaultEditor = true;

    extraLuaConfig = ''
      -- Luaの設定をここに記述
    '';

    plugins = with pkgs.vimPlugins; [
      vim-nix
      telescope-nvim
    ];
  };
}
```

## 設定の適用とテスト

```bash
# 適用
sudo nixos-rebuild switch

# Neovimを起動
nvim

# ヘルスチェック
:checkhealth
```

## 次のステップ

- [[10-Flakesの導入]] - モダンなNix管理方法

## 関連リンク

- [[configuration.nix リファレンス]]
- [[11-Home Managerの活用]]
