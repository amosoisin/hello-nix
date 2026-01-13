# Home Managerの活用

#チュートリアル #発展 #home-manager

## 概要

**Home Manager**は、ユーザー環境（dotfiles、ユーザーパッケージなど）をNixで管理するツールです。

## NixOSとHome Managerの違い

| 対象 | NixOS | Home Manager |
|------|-------|--------------|
| 範囲 | システム全体 | ユーザー環境 |
| 権限 | root必要 | ユーザー権限 |
| 設定ファイル | `/etc/` | `~/` |
| 適用コマンド | `nixos-rebuild` | `home-manager` |

## インストール方法

### 方法1: NixOSモジュールとして（推奨）

```nix
# flake.nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
    home-manager = {
      url = "github:nix-community/home-manager/release-24.05";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, home-manager, ... }: {
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ./configuration.nix
        home-manager.nixosModules.home-manager
        {
          home-manager.useGlobalPkgs = true;
          home-manager.useUserPackages = true;
          home-manager.users.myuser = import ./home.nix;
        }
      ];
    };
  };
}
```

### 方法2: スタンドアロン

```bash
# インストール
nix-channel --add https://github.com/nix-community/home-manager/archive/release-24.05.tar.gz home-manager
nix-channel --update
nix-shell '<home-manager>' -A install
```

## home.nixの基本構造

```nix
# home.nix
{ config, pkgs, ... }:

{
  # Home Managerのバージョン
  home.stateVersion = "24.05";

  # ユーザー情報
  home.username = "myuser";
  home.homeDirectory = "/home/myuser";

  # パッケージ
  home.packages = with pkgs; [
    htop
    ripgrep
    fd
  ];

  # プログラムの設定
  programs.git = {
    enable = true;
    userName = "Your Name";
    userEmail = "your@email.com";
  };
}
```

## 設定例

### Git

```nix
{
  programs.git = {
    enable = true;
    userName = "Your Name";
    userEmail = "your@email.com";

    extraConfig = {
      init.defaultBranch = "main";
      pull.rebase = true;
    };

    aliases = {
      st = "status";
      co = "checkout";
      br = "branch";
    };
  };
}
```

### zsh

```nix
{
  programs.zsh = {
    enable = true;

    oh-my-zsh = {
      enable = true;
      theme = "robbyrussell";
      plugins = [ "git" "docker" "kubectl" ];
    };

    shellAliases = {
      ll = "ls -la";
      update = "sudo nixos-rebuild switch";
    };

    initExtra = ''
      # 追加の設定
      export EDITOR=nvim
    '';
  };
}
```

### Neovim

```nix
{
  programs.neovim = {
    enable = true;
    defaultEditor = true;
    viAlias = true;
    vimAlias = true;

    extraLuaConfig = ''
      vim.opt.number = true
      vim.opt.relativenumber = true
      vim.opt.expandtab = true
      vim.opt.tabstop = 2
      vim.opt.shiftwidth = 2
      vim.g.mapleader = " "
    '';

    plugins = with pkgs.vimPlugins; [
      vim-nix
      telescope-nvim
      plenary-nvim
      nvim-treesitter.withAllGrammars
      tokyonight-nvim
      lualine-nvim
    ];
  };
}
```

### dotfilesの管理

```nix
{
  # ファイルを直接配置
  home.file = {
    ".config/starship.toml".source = ./dotfiles/starship.toml;

    ".config/alacritty/alacritty.yml".text = ''
      font:
        size: 12
    '';
  };

  # XDG設定ディレクトリ
  xdg.configFile = {
    "nvim/lua/custom.lua".source = ./dotfiles/nvim/custom.lua;
  };
}
```

## 完全な設定例

```nix
# home.nix
{ config, pkgs, ... }:

{
  home.stateVersion = "24.05";
  home.username = "dev";
  home.homeDirectory = "/home/dev";

  # パッケージ
  home.packages = with pkgs; [
    # CLI tools
    ripgrep
    fd
    jq
    htop
    btop

    # Development
    nodejs
    python3
  ];

  # Git
  programs.git = {
    enable = true;
    userName = "Your Name";
    userEmail = "your@email.com";
    extraConfig = {
      init.defaultBranch = "main";
    };
  };

  # zsh
  programs.zsh = {
    enable = true;
    oh-my-zsh = {
      enable = true;
      theme = "robbyrussell";
      plugins = [ "git" "history" "sudo" ];
    };
    shellAliases = {
      ll = "ls -la";
      vim = "nvim";
    };
  };

  # Neovim
  programs.neovim = {
    enable = true;
    defaultEditor = true;
    viAlias = true;
    vimAlias = true;

    extraLuaConfig = ''
      vim.opt.number = true
      vim.opt.relativenumber = true
      vim.opt.expandtab = true
      vim.opt.tabstop = 2
      vim.opt.shiftwidth = 2
      vim.opt.termguicolors = true
      vim.g.mapleader = " "
    '';

    plugins = with pkgs.vimPlugins; [
      vim-nix
      telescope-nvim
      plenary-nvim
    ];
  };

  # Starship プロンプト
  programs.starship = {
    enable = true;
    enableZshIntegration = true;
  };
}
```

## 適用

### NixOSモジュールの場合

```bash
sudo nixos-rebuild switch
```

### スタンドアロンの場合

```bash
home-manager switch
```

## 関連リンク

- [[configuration.nix リファレンス]]
- [[flake.nix リファレンス]]
- [[プロジェクト概要]]
