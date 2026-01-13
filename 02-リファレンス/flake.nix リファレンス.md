# flake.nix リファレンス

#リファレンス #設定 #flakes

## 概要

`flake.nix` は、Flakesを使用するプロジェクトのエントリーポイントです。

## 基本構造

```nix
{
  description = "プロジェクトの説明";

  inputs = {
    # 依存関係
  };

  outputs = { self, ... }: {
    # 出力
  };
}
```

## inputs

### Nixpkgs

```nix
inputs = {
  # 安定版
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";

  # 不安定版
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  # 特定のコミット
  nixpkgs.url = "github:NixOS/nixpkgs/abc123...";
};
```

### 他のFlake

```nix
inputs = {
  home-manager = {
    url = "github:nix-community/home-manager/release-24.05";
    inputs.nixpkgs.follows = "nixpkgs";  # nixpkgsを共有
  };

  nixos-wsl = {
    url = "github:nix-community/NixOS-WSL";
    inputs.nixpkgs.follows = "nixpkgs";
  };
};
```

### URL形式

```nix
# GitHub
"github:owner/repo"
"github:owner/repo/branch"
"github:owner/repo?ref=tag"

# GitLab
"gitlab:owner/repo"

# Git
"git+https://example.com/repo.git"
"git+ssh://git@example.com/repo.git"

# ローカル
"path:/absolute/path"
"./relative/path"  # 同じリポジトリ内

# tarball
"https://example.com/archive.tar.gz"
```

## outputs

### NixOS設定

```nix
outputs = { self, nixpkgs }: {
  nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
    system = "x86_64-linux";
    modules = [
      ./configuration.nix
    ];
  };
};
```

### 複数ホスト

```nix
outputs = { self, nixpkgs }:
let
  mkSystem = hostname: nixpkgs.lib.nixosSystem {
    system = "x86_64-linux";
    modules = [ ./hosts/${hostname}/configuration.nix ];
  };
in {
  nixosConfigurations = {
    desktop = mkSystem "desktop";
    laptop = mkSystem "laptop";
    server = mkSystem "server";
  };
};
```

### Home Manager統合

```nix
outputs = { self, nixpkgs, home-manager }: {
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
```

### パッケージ

```nix
outputs = { self, nixpkgs }: {
  packages.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.hello;

  packages.x86_64-linux.my-package =
    nixpkgs.legacyPackages.x86_64-linux.callPackage ./package.nix { };
};
```

### 開発シェル

```nix
outputs = { self, nixpkgs }: {
  devShells.x86_64-linux.default =
    nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = with nixpkgs.legacyPackages.x86_64-linux; [
        nodejs
        python3
      ];
    };
};
```

### オーバーレイ

```nix
outputs = { self, nixpkgs }: {
  overlays.default = final: prev: {
    my-package = prev.callPackage ./package.nix { };
  };
};
```

## specialArgs

モジュールに追加の引数を渡す：

```nix
outputs = { self, nixpkgs }: {
  nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
    system = "x86_64-linux";
    specialArgs = {
      inherit self;
      myCustomArg = "value";
    };
    modules = [ ./configuration.nix ];
  };
};
```

## flake.lock

`flake.lock` は依存関係のバージョンを固定します。

```bash
# ロックファイルを更新
nix flake update

# 特定の入力のみ更新
nix flake lock --update-input nixpkgs

# ロックファイルを無視（非推奨）
nix build --no-write-lock-file
```

## 完全な例（NixOS-WSL）

```nix
{
  description = "NixOS-WSL Development Environment";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";

    nixos-wsl = {
      url = "github:nix-community/NixOS-WSL";
      inputs.nixpkgs.follows = "nixpkgs";
    };

    home-manager = {
      url = "github:nix-community/home-manager/release-24.05";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { self, nixpkgs, nixos-wsl, home-manager }:
  let
    system = "x86_64-linux";
    pkgs = nixpkgs.legacyPackages.${system};
  in {
    nixosConfigurations.dev-wsl = nixpkgs.lib.nixosSystem {
      inherit system;
      modules = [
        nixos-wsl.nixosModules.wsl
        home-manager.nixosModules.home-manager

        ({ pkgs, ... }: {
          wsl = {
            enable = true;
            defaultUser = "dev";
          };

          nix.settings.experimental-features = [ "nix-command" "flakes" ];

          users.users.dev = {
            isNormalUser = true;
            extraGroups = [ "wheel" ];
            shell = pkgs.zsh;
          };

          programs.zsh.enable = true;

          home-manager.useGlobalPkgs = true;
          home-manager.users.dev = {
            home.stateVersion = "24.05";
            programs.neovim.enable = true;
          };

          system.stateVersion = "24.05";
        })
      ];
    };
  };
}
```

## 関連リンク

- [[10-Flakesの導入]]
- [[configuration.nix リファレンス]]
- [[nixコマンド一覧]]
