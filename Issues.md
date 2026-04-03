> [!TIP]
> 此页面不经常更新，因此如果您在这里找不到有用的信息，请同时查看已开放和已关闭的问题。

## 如何卸载所有插件？

`rm -rf ~/.local/share/nvim/site/lazy/*`

> [!CAUTION]
> 上述命令仅适用于类 Unix 系统。如果您使用的是其他操作系统，确定已安装插件路径的最可靠方法是在 Neovim 中输入
> ```vim
> :echo stdpath("data")."/site/lazy/*"
> ```

## Telescope 配色方案预览不工作

查看[此评论](https://github.com/ayamir/nvimdots/pull/1085#issuecomment-1833612011)。

## `nvim-qt` 命令不显示

`lazy.nvim` 会重置 `rtp` 以获得更好的性能。在这种情况下，nvim-qt 的 rtp 被重置了，所以没有显示在命令候选中。
在 `core/init.lua` 中的 `require("core.pack")` 之后添加 `vim.api.nvim_command("set runtimepath+=" .. global.home .. "/path/to/nvim-qt/runtime")` 以将 nvim-qt 的 `rtp` 加回来。

## WSL2 用户的剪贴板

请参阅[常见问题](https://github.com/neovim/neovim/wiki/FAQ#how-to-use-the-windows-clipboard-from-wsl)并确保 `win32yank.exe` 已添加到您的 `$PATH`。我们避免使用 `clip.exe` 进行复制，因为它不能正确处理 UTF-8 字符串。更多详情请参阅[此问题](https://github.com/ayamir/nvimdots/issues/762)。

## LSP 服务器无法自动启动

请查看[此文件](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)以确保您的目录可以被检测为有效的工作目录。例如（`gopls`）：

> 您的根目录需要一个 `go.mod`，并且您的 `.go` 文件需要先创建。然后 LSP 将在下次编辑 `.go` 文件时自动启动。

## 如何设置 [GitHub Copilot](https://github.com/features/copilot)

首先确保您的 GitHub 账户已注册 Copilot。然后使用 `:Copilot auth` 命令完成设置。

> [!WARNING]
> 如果您的 GitHub 账户没有有效的 Copilot 订阅，如果您以某种原因完成了身份验证，可能会遇到意外问题。

## 如何添加自定义代码片段？

> [!TIP]
> 基础配置在 `snips` 目录中包含了 `friendly-snippets` 的 `package.json` 的完整副本。如需更高级的使用方法，请参阅 [LuaSnip 文档](https://github.com/L3MON4D3/LuaSnip/blob/master/DOC.md)。

要添加您自己的代码片段，请按照以下步骤操作（假设您想为 `golang` 添加代码片段）：

1. 验证 `package.json` 中定义的语言对应的代码片段文件位置。

![`go.json` 位置示例](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170133.png)

2. 创建一个 `snippets/go.json` 文件并填充类似以下内容：

```bash
touch snippets/go.json
```

![`go.json` 内容示例](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170354.png)

3. 最后，确认您的新代码片段是否正常工作。

![结果示例](https://raw.githubusercontent.com/ayamir/blog-imgs/main/20211223170622.png)

## LSP 服务器启动失败

为确保从 `npm` 安装的 LSP 正常工作，使用最新的 LTS 版本（例如 `v16.13.2`）至关重要。

详细的调试信息可以在 `~/.cache/nvim/lsp.log` 中找到。

要查看最新的错误详情，您可以使用 `tail ~/.cache/nvim/lsp.log`。

## 调试 C/C++ 项目时未到达断点

确保使用 `-g` 标志（或等效标志）编译您的程序以包含调试信息。

## 更改启动画面图片

在 `lua/user/settings.lua` 中设置 `dashboard_image`，即：

```lua
settings["dashboard_image"] = {
	-- 您的 ASCII 图片
}
```

## 如何删除 `nvimdots`

- \*nix:

```sh
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
```

- Windows:

删除这两个文件夹：`~\AppData\Local\nvim` 和 `~\AppData\Local\nvim-data`。

> [!TIP]
> 要**完全**卸载 Neovim 并删除所有相关数据，请参阅 `:h stdpath()` 并删除其中列出的所有路径。

## 使用 [clangd](https://clangd.llvm.org/) 时的问题

确保您的 `$PATH` 上至少有以下工具之一（取决于您与服务器一起使用的语言）：
- `clang++`
- `clang`
- `gcc`
- `g++`

### macOS

对于 macOS 用户，您通常可以通过安装 LLVM（包含整个套件）来实现：

```shell
brew install llvm
```

如果您使用的是 `nix-darwin`，那么将 `pkgs.llvm` 添加到 `environment.systemPackages`：

<details>

<code>示例 darwin-configuration.nix</code>

<br>

```nix
{ config, pkgs, lib, ... }:

let
  inherit (pkgs) callPackage fetchFromGitHub;
  inherit (builtins) fetchTarball;

  homeDir = builtins.getEnv "HOME";

in
{
  # 自动垃圾回收
  nix = {
    gc = {
      automatic = true;
      options = "--max-freed $((25 * 1024**3 - 1024 * $(df -P -k /nix/store | tail -n 1 | awk '{ print $4 }')))";
    };
    package = pkgs.nixUnstable;

    # 启用 flake 和实验性命令
    extraOptions = ''
      auto-optimise-store = true
      experimental-features = nix-command flakes
      keep-outputs = true
      keep-derivations = true
      trusted-users = root ${username}
    '' + lib.optionalString (pkgs.system == "aarch64-darwin") ''
      extra-platforms = x86_64-darwin aarch64-darwin
    '';
  };

  environment = {
    systemPackages = with pkgs; [
    llvmPackages
    ];

    # 添加通过 nix 安装的 shell 到 /etc/shells
    shells = with pkgs; [
      zsh
    ];

    # 设置要传递给 zshrc 的环境变量
    variables = {
      PATH = "${pkgs.llvmPackages.out}/bin:$PATH";
    };
  };

  services = {
    # 自动升级 nix 包和守护进程服务。
    nix-daemon.enable = true;
  };

}
```

</details>

---

> [!NOTE]
> 此维基页面汇总了包含有用信息的所有讨论和问题。您也可以搜索 [educational](https://github.com/ayamir/nvimdots/labels/educational) 标签，作用相同。

---

### 🏊 深入了解 Neovim
- [`<C-v>` 在粘贴大量文本时冻结 nvim](https://github.com/ayamir/nvimdots/issues/489#issuecomment-1420941573)
  - [nvim 在粘贴后停止响应命令，但只打印原始 ASCII 代码](https://github.com/ayamir/nvimdots/discussions/869)
- [如何通过跳转列表遍历函数？](https://github.com/ayamir/nvimdots/issues/479)
- [如何直接跳转到上/下一个 live_grep 结果？](https://github.com/ayamir/nvimdots/issues/460)

<br/>

### 🪄 LSP 相关问题
- clangd 相关问题
    - [clangd 找不到标准库头文件](https://github.com/ayamir/nvimdots/issues/370)
    - [clangd：找不到第三方头文件](https://github.com/ayamir/nvimdots/issues/468)
    - [clang-format：使用样式配置文件](https://github.com/ayamir/nvimdots/issues/470)
    - [不支持 c++11，包含我的头文件出错](https://github.com/ayamir/nvimdots/issues/584#issuecomment-1475572928)
    - [为 clangd 禁用 clang-tidy，但无效](https://github.com/ayamir/nvimdots/issues/585)
    - [如何清除这些 C++20 错误](https://github.com/ayamir/nvimdots/issues/614)
    - [如何使用 `clangd` 通过 `gd/gD` 跳转到 `var` 和 `struct` 定义？](https://github.com/ayamir/nvimdots/discussions/836#discussioncomment-6350284)
    - [如何修改 clangd.lua 以支持 C++ 20？](https://github.com/ayamir/nvimdots/issues/1144)
    - [Clangd 的 C++23 支持](https://github.com/ayamir/nvimdots/issues/1487#issuecomment-3096867563)
- pyright 相关问题
    - [pyright 无法解析子模块](https://github.com/ayamir/nvimdots/issues/562#issuecomment-1465083112)
- pylsp 相关问题
    - [将第三方模块添加到 pylsp 自动补全](https://github.com/ayamir/nvimdots/discussions/708#discussioncomment-5945187)
- 其他
    - [如何配置不被 `mason.nvim` 管理的语言服务器，如 `glsl-analyzer`？](https://github.com/ayamir/nvimdots/issues/1149)
    - [为什么引入 `server_formatting_block_list`？](https://github.com/ayamir/nvimdots/discussions/1485)
    - [`diffview` 中 "DocumentURI scheme is not 'file'"](https://github.com/ayamir/nvimdots/issues/1482#event-18269391829)

<br/>

### 🪵 Tree-sitter 相关问题
- [Treesitter 高亮由于 `query: invalid node type` 而损坏](https://github.com/ayamir/nvimdots/issues/393)
- [Treesitter 在大文件上会稳定吗？（Reddit 帖子）](https://www.reddit.com/r/neovim/comments/1144spy/will_treesitter_ever_be_stable_on_big_files/)

<br/>

### 🐛 DAP 相关问题
- [如何使用 `nvim-dap` 调试 C++？](https://github.com/ayamir/nvimdots/discussions/801#discussioncomment-6202846)
- [调试前自动编译文件](https://github.com/ayamir/nvimdots/commit/a1c76b23aa347e8fce388c644a44e9f73fe5be44)