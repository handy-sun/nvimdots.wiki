# NixOS 支持（通过 home-manager）

此仓库包含用于 [home-manager](https://github.com/nix-community/home-manager) 的 `homeManagerModule`，使用 [flakes](https://nixos.wiki/wiki/Flakes)。
无论您使用什么操作系统，只要您使用 home-manager 管理您的环境，都可以开箱即用此配置。

## 前提条件

在顶级 `flake.nix` 的 `inputs` 中添加 `home-manager` URL 和 `nvimdots`。
然后，将以下代码片段添加到您的 `configuration.nix` 和 `nvimdots.nix`。
执行 `nixos-rebuild switch --flake <flake-url>` 或 `home-manager switch --flake <flake-url>` 后重新登录您的 shell。

- `flake.nix`

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    nvimdots.url = "github:ayamir/nvimdots";
    home-manager = {
      url = "github:nix-community/home-manager";
      nixpkgs.follows = "nixpkgs";
    };
    # ...
  };
  # ...
}
```

- `configuration.nix`
  - 只有在使用 NixOS 时才需要此配置。[有关详细信息，请参阅常见问题解答部分。](#masonnvim-cannot-build-some-of-the-packages-or-execute-those-installed-binaries)

```nix
{
  # 其他内容...
  programs.nix-ld.enable = true;
  # ...
}
```

- `nvimdots.nix`
  - `setBuildEnv`：如果设置，将自动配置您的 `$CPATH`、`$CPLUG_INCLUDE_PATH`、`$LD_LIBLARY_PATH`、`$LIBRARY_PATH`、`$NIX_LD_LIBRARY_PATH` 和 `$PKG_CONFIG_PATH`。
  - `withBuildTools`：如果设置，将自动安装一些构建工具，如 `gcc` 和 `pkg-config`。
  - **注意：**
    - `setBuildTools` 仅在 NixOS 上需要。[有关详细信息，请参阅问答部分。](#mason.nvim-cannot-build-some-of-the-packages-or-execute-those-installed-binaries)
    - 这些是必需的工具，以便 `mason.nvim` 和 `nvim-treesitter` 能正常工作。
    - 它们与 `neovim` 绑定，不会影响其他会话。

```nix
{
  programs.neovim.nvimdots = {
    enable = true;
    setBuildEnv = true;  # 仅 NixOS 需要
    withBuildTools = true; # 仅 NixOS 需要
  };
}
```

## `dotnet` 安装和环境变量

此仓库提供 `programs.dotnet.dev` 来管理 `dotnet` 安装和环境变量，灵感来自 `home-manager` 中的 `programs.java`。
有关可用选项的列表，请参阅 [dotnet/default.nix](https://github.com/ayamir/nvimdots/blob/main/nixos/dotnet/default.nix)。

```nix
programs.dotnet.dev = {
  enabled = true;
  environmentVariables = {
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT = "0";  # 将为 DotNET 设置环境变量。
  };
}
```

## 严格的插件管理

默认情况下，`lazy-lock.json` 不会在机器之间共享。
这是因为将其置于 `nix` 的控制下会使其成为只读文件，难以随意更新。
这与 nix 的可重现性理念相悖，但这是为了便利性而做出的权衡。

如果您想要更严格的管理以确保可重现性，可以设置 `programs.neovim.nvimdots.bindLazyLock=true` 并将文件置于 nix 管理之下。
运行 `:Lazy restore` 会恢复插件版本。
您会收到一个关于它是只读文件的错误，但可以忽略。
以下示例工作流程会定期更新插件版本。

<details><summary>示例 github workflow</summary>

```yaml
name: auto merge upstream
on:
  workflow_dispatch: # 允许手动触发
  schedule:
    - cron: "0 17 * * 5"

permissions:
  contents: write
  pull-requests: write
jobs:
  auto-merge-upstream:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: andstor/file-existence-action@v3
        id: check_lockfile
        with:
          files: "lazy-lock.json"

      - name: Merge upstream
        id: merge-upstream
        continue-on-error: true
        run: |
          git config --global user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git config --global user.name "github-actions[bot]"

          git remote add upstream https://github.com/ayamir/nvimdots.git
          git fetch upstream
          git merge upstream/main --allow-unrelated-histories --no-commit --no-ff

          git reset HEAD lazy-lock.json

          git checkout lazy-lock.json

      - uses: rhysd/action-setup-vim@v1
        if: steps.check_lockfile.outputs.files_exists == 'true'
        with:
          neovim: true

      - name: Run lockfile-autoupdate
        if: steps.check_lockfile.outputs.files_exists == 'true'
        timeout-minutes: 5
        run: |
          ./scripts/install.sh
          nvim --headless "+Lazy! update" +qa
          cp -pv "${HOME}/.config/nvim/lazy-lock.json" .
          git add lazy-lock.json

      - uses: stefanzweifel/git-auto-commit-action@v5
        if: steps.check_lockfile.outputs.files_exists == 'true' || steps.merge-upstream.outcome == 'success'
        with:
          commit_message: "chore: auto merge upstream and update lazy-lock.json"
          commit_user_name: "github-actions[bot]"
          commit_user_email: "41898282+github-actions[bot]@users.noreply.github.com"
          commit_author: "github-actions[bot] <41898282+github-actions[bot]@users.noreply.github.com>"
```

</details>

## 平衡灵活性

如果您想在管理版本的同时允许使用 `lazy.nvim` 进行更改，可以设置 `programs.neovim.nvimdots.mergeLazyLock=true`。
此选项具有以下逻辑：

1. 仓库中的 `lazy-lock.json` 在 `/nix/store` 中作为 `lazy-lock.fixed.json` 管理。
2. 不存在 `${XDG_CONFIG_DIR}/nvim` 下的 `lazy-lock.json` 时，会复制到该位置。（可能是首次使用。）
3. 如果该位置已存在 `lazy-lock.json`，则执行以下操作之一：
  1. 当 `lazy-lock.fixed.json` 的哈希值更改时（即上游的 `lazy-lock.json` 更改时），
  通过将 `lazy-lock.fixed.json` 合并到该位置现有的 `lazy-lock.json`（不在 nix 管理下）来创建新的 `lazy-lock.json`。  
  在这种情况下，`lazy-lock.fixed.json` 中的版本优先。
  这意味着已被上游管理的插件将优先使用 lazy-lock.fixed.json 的版本，而新添加的尚未推送到上游的插件将被保留。
  2. 当 `lazy-lock.fixed.json` 的哈希值不变时（即上游的 `lazy-lock.json` 未更改时），  
  `${XDG_CONFIG_DIR}/nvim` 下的 `lazy-lock.json` 保持不变。  
  这意味着您的本地更改将被保留，直到上游更改 `lazy-lock.json`。

如果您想永久固定 `lazy-lock.json` 中的包版本，请将您本地的 `lazy-lock.json` 推送到您的仓库。

如果您进行了本地更改但想回滚到上游版本，请按照以下步骤操作：
1. 取消链接 `${XDG_CONFIG_DIR}/nvim/lazy-lock.fixed.json`
2. 运行 `systemctl restart home-manager-<user>.service`（NixOS）或  
 `home-manager generations | head -n1 | awk -F '-> ' '{print $2 "/activate"}'`（独立 home-manager）。

## 自定义您的体验（可用选项）

查看 [default.nix（选择）](https://github.com/ayamir/nvimdots/blob/main/nixos/neovim/default.nix) 了解更多信息。

## 常见问题解答

### `mason.nvim` 无法构建某些包或执行已安装的二进制文件

这是因为某些依赖项未随系统分发 - NixOS 不符合[文件系统层次结构标准（FHS）](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)，因此需要一些技巧。

这个 `homeManagerModule` 提供了几个选项来简化依赖解析。尽管如此，您仍然可以使用 home-manager 提供的 `programs.neovim.extraPackages`、`programs.neovim.extraPython3Packages`、`programs.neovim.extraLuaPackages`。

- `nvimdots.nix`

```nix
{pkgs, ...}:
{
  programs.neovim.nvimdots = {
    enable = true;
    setBuildEnv = true;
    withBuildTools = true;
    withHaskell = true; # 如果您想使用 Haskell。
    extraHaskellPackages = hsPkgs: []; # 为 Haskell 配置包（nixpkgs.haskellPackages）。
    extraDependentPackages = with pkgs; [] # 正确设置目录层次结构（`lib`、`include` 和 `pkgconfig`）。
  }
}
```

### 如何添加依赖？

您应该将构建此依赖项所需的包（包括 `include`、`lib` 和 `pkgconfig` 要求）包含在 `programs.neovim.extraDependentPackages` 中。

- 例如，对于运行时依赖项，将相应的依赖项添加到 `home.packages` 或 `programs.neovim.extraPackages`。
- 注意：`home.packages` 在用户范围内有效，而 `programs.neovim.extraPackages` 在整个 neovim 范围内有效。某些语言也可能需要使用包装器，请参阅下面的示例。

```nix
{ pkgs, ... }:
{
  # 安装到用户范围。
  home.packages = with pkgs; [
    go
  ];
  programs.neovim = {
    # 仅从 neovim 可访问的包
    nvimdots = {
      # 需要 `include`、`lib`、`pkgconfig` 的包
      extraDependentPackages = with pkgs; [ icu ];
      # 可以使用 `nvimdots` 选项轻松安装 Haskell 包。
      extraHaskellPackages = hs: with hs; [ ghcup ];
    };
    extraPackages = with pkgs; [
      go

      # 某些语言需要使用包装器。
      rWrapper.override
      {
        packages = with pkgs.rPackages;
          [ xml2 lintr roxygen2 ];
      }
    ];
    # 可以使用相应的 `home-manager` 选项轻松安装 Python 和 Lua 包。
    extraPython3Packages = ps: with ps; [
      numpy
    ];
  };
}

```

### 如何检查二进制文件是否可以在 NixOS 上运行

包含一个验证脚本。
运行脚本 `nix run github:ayamir/nvimdots#check-linker` 可用于检查 `${XDG_DATA_DIR}/nvim/mason/bin` 目录（Linux 上默认为 `XDG_DATA_DIR=~/.local/share`）中是否有缺失的符号链接。
如果设置了 `NVIM_APPNAME` 环境变量，脚本将检查 `${XDG_DATA_DIR}/${NVIM_APPNAME}/mason/bin` 目录。

### 如何提前检查设置和插件更改

包含一个尝试 `ayamir/nvimdots` 的最小 shell 环境。使用 `nix develop github:ayamir/nvimdots` 构建环境。
由于设置了 `NVIM_APPNAME=nvimdots`，它不会与现有的 neovim 环境冲突。
插件下载到 `${XDG_DATA_DIR}/nvimdots`。
如果您想尝试自己的设置，在克隆仓库后，编辑 `lua/user` 和 [nixos/testEnv.nix](https://github.com/ayamir/nvimdots/blob/main/nixos/dotnet/default.nix) 并运行 `nix develop .#default`。

### 构建 `mason.nvim` 依赖源所需的包（截至 2023/08/19）

此列表不完整 - 并非所有 `mason.nvim` 的依赖源都被跟踪和包含。您可以通过添加缺失的项目来提供帮助。

| 语言 | extraPackages                                                                    | extraDependentPackages |
| -------- | -------------------------------------------------------------------------------- | ---------------------- |
| Go       | -                                                                                | `hunspell`             |
| PHP      | `php phpPackages.composer`                                                       | -                      |
| R        | `rWrapper.override { packages = with pkgs.rPackages; [ xml2 lintr roxygen2 ]; }` | -                      |
| Vala     | `meson` `vala`                                                                   | `vala` `jsonrpc-glib`  |

### 如何检查所需依赖项的列表（用于 `mason.nvim` 的包）

- 对于二进制文件，`patchelf --print-needed <binary>` 将列出所需的包。
- 您也可以使用 `ldd <binary>` 检查此包中 `ldd` 使用的信息和/或动态库。
- 您可以使用构建日志（通过 `mason.nvim` 的 UI）检查构建时所需的依赖项列表。
- 如果此依赖项包含在 `nixpkgs` 中，您可以通过查看 `*.nix` 源找到您需要的包。
- 如果您想确保安全，以下是已注册在 `mason-registry` 中的所有包的依赖项列表：

```console
libamd     <==> https://github.com/zship/libamd
libc       <==> https://www.gnu.org/software/libc/
  [OR] libc++ <==> https://libcxx.llvm.org/
libevent   <==> https://libevent.org/
libiconv   <==> https://www.gnu.org/software/libiconv/
libmsgpack <==> http://msgpack.org/
libz       <==> https://www.zlib.net/
libzstd    <==> https://github.com/facebook/zstd
```

### 如果您无法通过 `mason.nvim` 构建包该怎么办

如果它由 `nixpkgs` 提供，您应该能够通过添加以下设置来使用它。这与设置需要外部安装的其他包相同：

```lua
-- 在这里设置不支持 `mason.nvim` 但支持 `nvim-lspconfig` 的 LSP。
if vim.fn.executable("dart") == 1 then
	local _opts = require("completion.servers.dartls")
	local final_opts = vim.tbl_deep_extend("keep", _opts, opts)
	nvim_lsp.dartls.setup(final_opts)
end
```

### 插件有问题

NixOS（home-manager）创建指向只读文件的符号链接，因此 `lazy.nvim` 无法写入文件也无法管理包。
此实现默认避免链接 `lazy-lock.json`。
因此，可能会安装比 `ayamir/nvimdots` 管理的 `lazy-lock.json` 更新版本的包，并且由于该包中引入了破坏性更改而无法工作。
将 `lazy-lock.json` 从 `ayamir/nvimdots` 复制到 `XDG_CONFIG_HOME/nvim` 并重新启动 `neovim` 以检查它是否工作。