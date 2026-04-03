**我们将不支持自编译的 `neovim`**。

## GitHub SSH 密钥配置（可选）

此步骤仅在您想使用 SSH 克隆和更新插件时才需要。

1. 将 SSH 密钥添加到您的 GitHub 账户：[adding-a-new-ssh-key-to-your-github-account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
2. 配置您的 SSH 密钥，并将以下内容添加到 `~/.ssh/config`
```
Host github.com
    Hostname github.com
    User git
    IdentityFile ~/.ssh/id_rsa
```

## ArchLinux 所需软件包安装

```shell
# lazygit TUI git 操作所需
# ripgrep telescope 词搜索所需
# zoxide telescope-zoxide 所需
# fd telescope 文件搜索所需
# yarn markdown 预览所需
# ttf-jetbrains-mono-nerd devicons 和 neovide 字体所需
# lldb lldb-vscode 调试 c/cpp/rust 程序所需
# nvm node 版本管理器
# make fzf 所需
# unzip mason 所需
# neovim 版本 >= 0.7
# python-pynvim neovim python 模块
paru -S git lazygit zoxide ripgrep fd yarn ttf-jetbrains-mono-nerd lldb nvm make unzip neovim python-pynvim

# nodejs copilot.lua 所需
# node 版本必须 > 16.x（以 18 为例）
nvm install 18
nvm use 18

# cargo/rustc sniprun 和 rustfmt 所需
paru -S rustup
rustup toolchain install nightly # 或 stable
```

## Ubuntu 22.04 所需软件包安装
```shell
sudo apt install git unzip make cmake gcc g++ clang zoxide ripgrep fd-find yarn lldb python3-pip  python3-venv
# lazygit
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | grep -Po '"tag_name": "v\K[^"]*')
curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/latest/download/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf lazygit.tar.gz lazygit
sudo install lazygit /usr/local/bin
# nvm
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
nvm install 18
nvm use 18
# cargo/rustc sniprun 和 rustfmt 所需
curl https://sh.rustup.rs -sSf | sh
```

其他 GNU/Linux 发行版也需要上面列出的软件包，请确保在使用此配置之前安装了所有软件包。

非常感谢您可以编辑此维基并添加您的发行版安装指南！

## macOS 所需软件包安装（在 Apple M2 上测试）
```shell
brew install git lazygit zoxide ripgrep fd yarn nvm make unzip neovim
# 注意安装 sqlite 可能需要手动修改 .zshrc 文件（按照安装时 brew 显示的说明进行操作）
nvm install 18
nvm use 18
rustup toolchain install stable # 尚未测试 nightly

# 安装所需的字体
p10k configure # 这只能与 iterm2 一起使用
# 如果您不使用 iterm2，只需从以下网站下载字体
# https://github.com/romkatv/powerlevel10k#meslo-nerd-font-patched-for-powerlevel10k
# 部分，手动字体安装
```
### 可选软件包
某些语言需要 `tree-sitter` 可执行文件的 _解析器生成器_ 支持（即 `:TSInstallFromGrammar`）。您应该使用您首选的包管理器安装该可执行文件。

根据平台的不同，包名可以是 `tree-sitter` 或 `tree-sitter-cli`。如果安装其中一个无效，则应使用另一个。例如：
```shell
brew install tree-sitter
yarn global add tree-sitter-cli
cargo install tree-sitter-cli
```

## 推荐终端
[wezterm](https://wezfurlong.org/wezterm/)、[kitty](https://sw.kovidgoyal.net/kitty/)

```shell
sudo pacman -S wezterm kitty
```

您需要将 `nerd font`（如 `JetBrainsMono Nerd Font`）设置为终端字体以显示图标。

## 推荐 GUI 应用
[neovide](https://github.com/neovide/neovide)、[goneovim](https://github.com/akiyosi/goneovim)、[nvui](https://github.com/rohit-px2/nvui)

```shell
paru -S neovide goneovim-git nvui
```
## 插件工具

- 对于 [mason](https://github.com/williamboman/mason.nvim/blob/main/PACKAGES.md)，您需要使用它安装相应的语言服务器。

+ `:MasonInstall rust-analyzer` 用于 `rust`
+ `:MasonInstall json-lsp` 用于 `json`

默认的 html 服务器有一个不支持嵌入式 JavaScript 补全的 bug。

因此，您需要手动安装 [vscode-html-languageserver-bin](https://github.com/vscode-langservers/vscode-html-languageserver-bin），它在打开 `html` 文件时会启动。

```
npm i -g vscode-html-languageserver-bin
```

- 对于 [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages)，请确保在 `lua/modules/editor/config.lua/config.nvim_treesitter()` 中配置了已安装的解析器，您可以根据自己的需要添加或删除解析器。

所有格式/lint 工具都在[这里](https://github.com/ayamir/nvimdots/blob/main/lua/modules/configs/completion/lsp.lua#L127)配置。
您可以使用 `:MasonInstall` 轻松安装它们。

+ `:MasonInstall vint` 用于 `vimscript`
+ `:MasonInstall stylua` 用于 `lua`
+ `:MasonInstall clang-format` 用于 `c/cpp`
+ `:MasonInstall black` 用于 `python`
+ `:MasonInstall eslint` 用于 `ts/js`
+ `:MasonInstall prettier` 用于 `vue/ts/js/html/yaml/css/scss/markdown`
+ `:MasonInstall shfmt` 用于 `shell`
+ `:MasonInstall shellcheck` 用于 `shell`

您可以使用 `FormatToggle` 命令启用/禁用保存时格式化（默认启用）。

此外，您可以通过在 `lua/core/settings.lua` 中添加其路径来禁用特定工作区的保存时格式化。

您可以使用 `:checkhealth` 命令检查所有模块是否正常工作。

python 模块始终是必需的，因此如果您在 `venv`、`conda` 等虚拟环境中使用 `nvim`，请确保已安装它。

您可以按照自己的习惯配置这些工具，如 `.eslintrc.js` 和 `.prettierrc.json`。

最后，我们为新用户编写了 `dots.tutor`，以便他们尽快熟悉此配置，只需运行 `:Tutor dots` 即可愉快使用！