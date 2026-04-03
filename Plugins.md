## 插件之间的依赖关系

插件的依赖树如下（点击放大）：

[![deps-diag](https://github.com/ayamir/nvimdots/assets/50296129/fda56f7f-85d8-46f9-9c68-71c2ee5da5d4)
](https://github.com/ayamir/nvimdots/assets/50296129/fda56f7f-85d8-46f9-9c68-71c2ee5da5d4)

- 图例：

```console
┌─┐             ┌─┐
│A│ ──────────► │B│     箭头表示 "B 在 A 之后加载"
└─┘             └─┘

┌─┐             ┌─┐
│A│ ─  ─  ─  ─► │B│     虚线箭头表示 "B 依赖于 A，或 A 必须在 B 之前加载"
└─┘             └─┘

* Neovim 从 `init` 开始加载。

* 浅蓝色圆圈表示事件。

* 深蓝色圆圈表示插件名称，八边形表示可选插件。

* 绿色圆圈表示语言服务器的核心插件。

* 自包含插件在需要时自行加载。
```

<details>
    <summary>graphviz 格式的源代码</summary>
<p>

```diag
digraph plugins_load_seq {
	ratio = fill;
	node [style=filled];
	init -> opt [color="0.649 0.701 0.701"];
	init -> start [color="0.649 0.701 0.701"];
	init -> "self-contained" [color="0.649 0.701 0.701"];
	start -> "catppuccin" [color="0.649 0.701 0.701"];
	start -> "bigfile.nvim" [color="0.649 0.701 0.701"];
	start -> "dropbar.nvim" [color="0.649 0.701 0.701"];

	opt -> VeryLazy [color="0.619 0.714 0.714"];
	opt -> BufNewFile [color="0.619 0.714 0.714"];
	opt -> CursorHold [color="0.619 0.714 0.714"];
	CursorHoldI -> CursorHold [color="0.619 0.714 0.714" style="dashed"];
	VeryLazy -> BufWinEnter [color="0.619 0.714 0.714"];
	BufWinEnter -> BufAdd [color="0.619 0.714 0.714"];
	BufAdd -> BufReadPre [color="0.619 0.714 0.714"];
	BufReadPre -> BufReadPost [color="0.619 0.714 0.714"];
	BufReadPost -> LspAttach [color="0.619 0.714 0.714"];
	LspAttach -> InsertEnter [color="0.619 0.714 0.714"];

	VeryLazy -> "nvim-notify" [color="0.649 0.701 0.701"];

	BufWinEnter -> "alpha-nvim" [color="0.649 0.701 0.701"];

	BufNewFile -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufNewFile -> "nvim-scrollview" [color="0.649 0.701 0.701"];
	BufNewFile -> "lualine.nvim" [color="0.649 0.701 0.701"];
	BufNewFile -> "local-highlight.nvim" [color="0.649 0.701 0.701"];
	BufNewFile -> "vim-sleuth" [color="0.649 0.701 0.701"];

	BufAdd -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufAdd -> "nvim-scrollview" [color="0.649 0.701 0.701"];
	BufAdd -> "lualine.nvim" [color="0.649 0.701 0.701"];
	BufAdd -> "local-highlight.nvim" [color="0.649 0.701 0.701"];

	BufReadPre -> "nvim-treesitter" [color="0.649 0.701 0.701"];
	"nvim-treesitter" -> "nvim-treesitter-context" [color="0.649 0.701 0.701"];
	"nvim-treesitter-context" -> "nvim-treehopper" [color="0.649 0.701 0.701"];
	"nvim-treehopper" -> "rainbow-delimiters.nvim" [color="0.649 0.701 0.701"];
	"rainbow-delimiters.nvim" -> "nvim-treesitter-textobjects" [color="0.649 0.701 0.701"];
	"nvim-treesitter-textobjects" -> "nvim-ts-context-commentstring" [color="0.649 0.701 0.701"];
	"nvim-ts-context-commentstring" -> "nvim-ts-autotag" [color="0.649 0.701 0.701"];
	"nvim-ts-autotag" -> "vim-matchup" [color="0.649 0.701 0.701"];

	BufReadPost -> "hop.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "smartyank.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "fcitx5.nvim (opt)" [color="0.649 0.701 0.701"];
	BufReadPost -> "indent-blankline.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "local-highlight.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "bufferline.nvim" [color="0.649 0.701 0.701"];
	BufReadPost -> "vim-sleuth" [color="0.649 0.701 0.701"];
	BufReadPost -> "nvim-scrollview" [color="0.649 0.701 0.701"];

	InsertEnter -> "nvim-cmp" [color="0.649 0.701 0.701"];
	InsertEnter -> "vim-cool" [color="0.649 0.701 0.701"];
	InsertEnter -> "copilot.lua" [color="0.649 0.701 0.701"];
	InsertEnter -> "autoclose.nvim" [color="0.649 0.701 0.701"];
	"copilot.lua" -> "copilot-cmp" [color="0.649 0.701 0.701"];
	"LuaSnip" -> "cmp_luasnip" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-under-comparator" -> "nvim-cmp" [color="0.649 0.701 0.701" style="dashed"];
	"cmp_luasnip" -> "cmp-nvim-lsp" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-nvim-lsp" -> "cmp-nvim-lua" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-nvim-lua" -> "cmp-tmux" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-tmux" -> "cmp-path" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-path" -> "cmp-spell" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-spell" -> "cmp-treesitter" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-treesitter" -> "cmp-buffer" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-buffer" -> "cmp-latex-symbols" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-latex-symbols" -> "cmp-tabnine (opt)" [color="0.649 0.701 0.701" style="dashed"];
	"cmp-tabnine (opt)" -> "codeium.nvim (opt)" [color="0.649 0.701 0.701" style="dashed"];
	"nui.nvim (opt)" -> "codeium.nvim (opt)" [color="0.649 0.701 0.701" style="dashed"];
	"codeium.nvim (opt)" -> "nvim-cmp" [color="0.649 0.701 0.701" style="dashed"];
	"friendly-snippets" -> "LuaSnip" [color="0.649 0.701 0.701" style="dashed"];

	CursorHold -> "Comment.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "gitsigns.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "project.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "smart-splits.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "flash.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "neoscroll.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "nvim-highlight-colors" [color="0.649 0.701 0.701"];
	CursorHold -> "todo-comments.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "which-key.nvim" [color="0.649 0.701 0.701"];
	CursorHold -> "mini.align" [color="0.649 0.701 0.701"];
	CursorHold -> "paint.nvim" [color="0.649 0.701 0.701"];
	"mason-null-ls.nvim" -> "none-ls.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"plenary.nvim" -> "none-ls.nvim" [color="0.649 0.701 0.701" style="dashed"];
	CursorHold -> "none-ls.nvim" [color="0.649 0.701 0.701"];
	"mason-lspconfig.nvim" -> "mason.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"mason.nvim" -> "nvim-lspconfig" [color="0.649 0.701 0.701" style="dashed"];
	CursorHold -> "nvim-lspconfig" [color="0.649 0.701 0.701"];
	"nvim-web-devicons" -> "lspsaga.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"nvim-lspconfig" -> "lspsaga.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "neoconf.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "lsp_signature.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "lualine.nvim" [color="0.649 0.701 0.701"];
	"nvim-lspconfig" -> "mason.nvim" [color="0.649 0.701 0.701"];
	"lspsaga.nvim" -> "lualine.nvim" [color="0.649 0.701 0.701"];

	LspAttach -> "neodim" [color="0.649 0.701 0.701"];
	LspAttach -> "aerial.nvim" [color="0.649 0.701 0.701"];
	LspAttach -> "glance.nvim" [color="0.649 0.701 0.701"];
	LspAttach -> "fidget.nvim" [color="0.649 0.701 0.701"];
	LspAttach -> "lsp-format-modifications.nvim" [color="0.649 0.701 0.701"];
	"nvim-treesitter" -> "neodim" [color="0.649 0.701 0.701" style="dashed"];

	"self-contained" -> "persisted.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "toggleterm.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "nvim-bufdel" [color="0.649 0.701 0.701"];
	"self-contained" -> "nvim-bqf" [color="0.649 0.701 0.701"];
	"fzf" -> "nvim-bqf" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "nvim-dap" [color="0.649 0.701 0.701"];
	"nvim-dap" -> "nvim-dap-ui" [color="0.649 0.701 0.701"];
	"nvim-nio" -> "nvim-dap-ui" [color="0.649 0.701 0.701" style="dashed"];
	"nvim-dap" -> "mason-nvim-dap.nvim" [color="0.649 0.701 0.701"];
	"guihua.lua" -> "go.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "go.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "vim-fugitive" [color="0.649 0.701 0.701"];
	"self-contained" -> "diffview.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "rustaceanvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "suda.vim" [color="0.649 0.701 0.701"];
	"self-contained" -> "crates.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "markdown-preview.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "grug-far.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "csv.vim" [color="0.649 0.701 0.701"];
	"self-contained" -> "plenary.nvim" [color="0.649 0.701 0.701"];
	"plenary.nvim" -> "telescope-undo.nvim" [color="0.649 0.701 0.701"];
	"telescope-undo.nvim" -> "telescope.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"plenary.nvim" -> "telescope.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"telescope.nvim" -> "telescope-fzf-native.nvim" [color="0.649 0.701 0.701"];
	"telescope-fzf-native.nvim" -> "search.nvim" [color="0.649 0.701 0.701"];
	"search.nvim" -> "telescope-frecency.nvim" [color="0.649 0.701 0.701"];
	"telescope-frecency.nvim" -> "telescope-zoxide" [color="0.649 0.701 0.701"];
	"telescope-zoxide" -> "telescope-live-grep-args.nvim" [color="0.649 0.701 0.701"];
	"vim-rhubarb" -> "advanced-git-search.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"telescope-live-grep-args.nvim" -> "advanced-git-search.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "sniprun" [color="0.649 0.701 0.701"];
	"fzy-lua-native" -> "wilder.nvim" [color="0.649 0.701 0.701" style="dashed"];
	"self-contained" -> "wilder.nvim" [color="0.649 0.701 0.701"];
	"self-contained" -> "nvim-tree.lua" [color="0.649 0.701 0.701"];
	"self-contained" -> "trouble.nvim" [color="0.649 0.701 0.701"];


opt [color="0.650 0.200 1.000"];
start [color="0.650 0.200 1.000"];
"self-contained" [color="0.650 0.200 1.000"];
"advanced-git-search.nvim" [color="0.650 0.200 1.000"];
"aerial.nvim" [color="0.650 0.200 1.000"];
"alpha-nvim" [color="0.650 0.200 1.000"];
"autoclose.nvim" [color="0.650 0.200 1.000"];
"bigfile.nvim" [color="0.650 0.200 1.000"];
"bufferline.nvim" [color="0.650 0.200 1.000"];
"catppuccin" [color="0.650 0.200 1.000"];
"cmp-buffer" [color="0.650 0.200 1.000"];
"cmp-latex-symbols" [color="0.650 0.200 1.000"];
"cmp-nvim-lsp" [color="0.650 0.200 1.000"];
"cmp-nvim-lua" [color="0.650 0.200 1.000"];
"cmp-path" [color="0.650 0.200 1.000"];
"cmp-spell" [color="0.650 0.200 1.000"];
"cmp-tabnine (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"cmp-tmux" [color="0.650 0.200 1.000"];
"cmp-treesitter" [color="0.650 0.200 1.000"];
"cmp-under-comparator" [color="0.650 0.200 1.000"];
"cmp_luasnip" [color="0.650 0.200 1.000"];
"codeium.nvim (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"Comment.nvim" [color="0.650 0.200 1.000"];
"copilot-cmp" [color="0.650 0.200 1.000"];
"copilot.lua" [color="0.650 0.200 1.000"];
"crates.nvim" [color="0.650 0.200 1.000"];
"csv.vim" [color="0.650 0.200 1.000"];
"diffview.nvim" [color="0.650 0.200 1.000"];
"dropbar.nvim" [color="0.650 0.200 1.000"];
"fcitx5.nvim (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"fidget.nvim" [color="0.650 0.200 1.000"];
"flash.nvim" [color="0.650 0.200 1.000"];
"friendly-snippets" [color="0.650 0.200 1.000"];
"fzf" [color="0.650 0.200 1.000"];
"fzy-lua-native" [color="0.650 0.200 1.000"];
"gitsigns.nvim" [color="0.650 0.200 1.000"];
"glance.nvim" [color="0.650 0.200 1.000"];
"go.nvim" [color="0.650 0.200 1.000"];
"guihua.lua" [color="0.650 0.200 1.000"];
"hop.nvim" [color="0.650 0.200 1.000"];
"indent-blankline.nvim" [color="0.650 0.200 1.000"];
"local-highlight.nvim" [color="0.650 0.200 1.000"];
"lsp-format-modifications.nvim" [color="0.650 0.200 1.000"];
"lspsaga.nvim" [color="0.650 0.200 1.000"];
"lsp_signature.nvim" [color="0.650 0.200 1.000"];
"lualine.nvim" [color="0.650 0.200 1.000"];
"LuaSnip" [color="0.650 0.200 1.000"];
"markdown-preview.nvim" [color="0.650 0.200 1.000"];
"mason-lspconfig.nvim" [color="0.650 0.200 1.000"];
"mason-null-ls.nvim" [color="0.650 0.200 1.000"];
"mason-nvim-dap.nvim" [color="0.650 0.200 1.000"];
"mason.nvim" [color="0.650 0.200 1.000"];
"mini.align" [color="0.650 0.200 1.000"];
"neoconf.nvim" [color="0.650 0.200 1.000"];
"neodim" [color="0.650 0.200 1.000"];
"neoscroll.nvim" [color="0.650 0.200 1.000"];
"none-ls.nvim" [color="0.650 0.200 1.000"];
"nui.nvim (opt)" [color="0.650 0.200 1.000" shape=doubleoctagon];
"nvim-bqf" [color="0.650 0.200 1.000"];
"nvim-bufdel" [color="0.650 0.200 1.000"];
"nvim-cmp" [color="0.650 0.200 1.000"];
"nvim-dap" [color="0.650 0.200 1.000"];
"nvim-dap-ui" [color="0.650 0.200 1.000"];
"nvim-highlight-colors" [color="0.650 0.200 1.000"];
"nvim-lspconfig" [color="0.408 0.498 1.000"];
"nvim-nio" [color="0.650 0.200 1.000"];
"nvim-notify" [color="0.650 0.200 1.000"];
"nvim-scrollview" [color="0.650 0.200 1.000"];
"grug-far.nvim" [color="0.650 0.200 1.000"];
"nvim-tree.lua" [color="0.650 0.200 1.000"];
"nvim-treehopper" [color="0.650 0.200 1.000"];
"nvim-treesitter" [color="0.650 0.200 1.000"];
"nvim-treesitter-context" [color="0.650 0.200 1.000"];
"nvim-treesitter-textobjects" [color="0.650 0.200 1.000"];
"nvim-ts-autotag" [color="0.650 0.200 1.000"];
"nvim-ts-context-commentstring" [color="0.650 0.200 1.000"];
"nvim-web-devicons" [color="0.650 0.200 1.000"];
"paint.nvim" [color="0.650 0.200 1.000"];
"persisted.nvim" [color="0.650 0.200 1.000"];
"plenary.nvim" [color="0.650 0.200 1.000"];
"project.nvim" [color="0.650 0.200 1.000"];
"rainbow-delimiters.nvim" [color="0.650 0.200 1.000"];
"rustaceanvim" [color="0.650 0.200 1.000"];
"search.nvim" [color="0.650 0.200 1.000"];
"smart-splits.nvim" [color="0.650 0.200 1.000"];
"smartyank.nvim" [color="0.650 0.200 1.000"];
"sniprun" [color="0.650 0.200 1.000"];
"suda.vim" [color="0.650 0.200 1.000"];
"telescope-frecency.nvim" [color="0.650 0.200 1.000"];
"telescope-fzf-native.nvim" [color="0.650 0.200 1.000"];
"telescope-live-grep-args.nvim" [color="0.650 0.200 1.000"];
"telescope-undo.nvim" [color="0.650 0.200 1.000"];
"telescope-zoxide" [color="0.650 0.200 1.000"];
"telescope.nvim" [color="0.650 0.200 1.000"];
"todo-comments.nvim" [color="0.650 0.200 1.000"];
"toggleterm.nvim" [color="0.650 0.200 1.000"];
"trouble.nvim" [color="0.650 0.200 1.000"];
"vim-cool" [color="0.650 0.200 1.000"];
"vim-fugitive" [color="0.650 0.200 1.000"];
"vim-matchup" [color="0.650 0.200 1.000"];
"vim-rhubarb" [color="0.650 0.200 1.000"];
"vim-sleuth" [color="0.650 0.200 1.000"];
"which-key.nvim" [color="0.650 0.200 1.000"];
"wilder.nvim" [color="0.650 0.200 1.000"];

BufReadPre [color="0.590 0.273 1.000"];
BufWinEnter [color="0.590 0.273 1.000"];
BufReadPost [color="0.590 0.273 1.000"];
BufAdd [color="0.590 0.273 1.000"];
InsertEnter [color="0.590 0.273 1.000"];
VeryLazy [color="0.590 0.273 1.000"];
BufNewFile [color="0.590 0.273 1.000"];
LspAttach [color="0.590 0.273 1.000"];
CursorHold [color="0.590 0.273 1.000"];
CursorHoldI [color="0.590 0.273 1.000"];
}
```
</details>

## 作用域

### 补全

- **neovim/nvim-lspconfig**: Neovim 原生 LSP 配置
  - **williamboman/mason.nvim**: LSP、DAP 服务器、linter 和格式化器的包管理器
  - **williamboman/mason-lspconfig.nvim**: 将 `nvim-lspconfig` 与 `mason.nvim` 结合使用
  - **folke/neoconf.nvim**: 用于管理全局和项目本地设置
  - **Jint-lzxy/lsp_signature.nvim**: 填写函数参数时显示签名
- **glepnir/lspsaga.nvim**: 更好的 LSP 功能
  - **nvim-tree/nvim-web-devicons**: nerdfont 图标源
- **stevearc/aerial.nvim**: 代码大纲窗口，用于浏览和快速导航
- **DNLHC/glance.nvim**: 在一个地方预览、导航和编辑 LSP 位置
- **joechrisellis/lsp-format-modifications.nvim**: 部分格式化修改的代码
- **nvimtools/none-ls.nvim**: 通过 Lua 将 Neovim 用作语言服务器
  - **nvim-lua/plenary.nvim**: Lua 函数集合
  - **jay-babu/mason-null-ls.nvim**: 将 `null-ls` 与 `mason.nvim` 结合使用
- **hrsh7th/nvim-cmp**: Neovim 自动补全插件

  - **L3MON4D3/LuaSnip**: `nvim-cmp` 的代码片段补全引擎
    - **rafamadriz/friendly-snippets**: LusSnip 的代码片段源
  - **lukas-reineke/cmp-under-comparator**: 为 `nvim-cmp` 中下划线项目提供更好的补全排序
  - **saadparwaiz1/cmp_luasnip**: `nvim-cmp` 的 luasnip 源
  - **hrsh7th/cmp-nvim-lsp**: `nvim-cmp` 的 lsp 源
  - **hrsh7th/cmp-nvim-lua**: `nvim-cmp` 的 lua 源
  - **andersevenrud/cmp-tmux**: `nvim-cmp` 的 tmux 源
  - **hrsh7th/cmp-path**: `nvim-cmp` 的路径源
  - **f3fora/cmp-spell**: `nvim-cmp` 的拼写源
  - **hrsh7th/cmp-buffer**: `nvim-cmp` 的缓冲区源
  - **kdheepak/cmp-latex-symbols**: `nvim-cmp` 的 latex 符号源
  - **ray-x/cmp-treesitter**: `nvim-cmp` 的 treesitter 源

- **zbirenbaum/copilot.lua**: `copilot.vim` 的 Lua 移植版本
  - **zbirenbaum/copilot-cmp**: `nvim-cmp` 的 copilot 源

### 编辑器

- **olimorris/persisted.nvim**: 会话管理
- **m4xshen/autoclose.nvim**: 自动配对和关闭括号
- **LunarVim/bigfile.nvim**: 提供对大文件编辑的支持
- **ojroques/nvim-bufdel**: 使用 `bufferline.nvim` 优雅地关闭缓冲区
- **folke/flash.nvim**: 使用搜索标签、增强的字符动作和 Treesitter 集成导航代码
- **numToStr/Comment.nvim**: 更好的注释
- **sindrets/diffview.nvim**: git diff 视图
- **echasnovski/mini.align**: 交互式对齐文本
- **smoka7/hop.nvim**: 更好的跳转动作
- **tzachar/local-highlight.nvim**: 高亮视窗中光标下单词的使用
- **brenoprata10/nvim-highlight-colors**: 高亮颜色
- **romainl/vim-cool**: 搜索后自动清除高亮
- **lambdalisue/suda.vim**: 允许从非特权会话编辑具有特权权限的文件
- **tpope/vim-sleuth**: 根据当前文件自动调整 `shiftwidth` 和 `expandtab`
- **MagicDuck/grug-far.nvim**: 基于项目的查找和替换
- **mrjones2014/smart-splits.nvim**: 组合 Neovim 和终端复用器的导航和调整大小
- **nvim-treesitter/nvim-treesitter**: 超强大的代码高亮器
  - **andymass/vim-matchup**: `%` 的更好匹配
  - **mfussenegger/nvim-treehopper**: 像 `hop.nvim` 一样选择文本对象
  - **nvim-treesitter/nvim-treesitter-textobjects**: 在文本对象之间移动
  - **windwp/nvim-ts-autotag**: 更快的 `vim-closetag`
  - **nvim-treesitter-context**: 显示当前可见缓冲区内容的上下文
  - **JoosepAlviste/nvim-ts-context-commentstring**: 基于上下文的注释

### 语言

- **kevinhwang91/nvim-bqf**: 更好的快速修复
- **ray-x/go.nvim**: golang 插件
- **mrcjkb/rustaceanvim**: rust 插件
- **Saecki/crates.nvim**: 管理 `crates.io` 依赖
- **iamcco/markdown-preview.nvim**: 渲染 markdown 预览
- **chrisbra/csv.vim**: csv 插件

### 工具

- **tpope/vim-fugitive**: 在 Neovim 中执行 git 操作，由传奇的 tpope 提供
- **Bekaboo/dropbar.nvim**: winbar 面包屑导航
- **nvim-tree/nvim-tree.lua**: 更好的 `netrw`
- **ibhagwan/smartyank.nvim**: 提供 tmux/OSC52 剪贴板支持
- **michaelb/sniprun**: 快速运行代码片段
- **akinsho/toggleterm.nvim**: 更好的终端
- **folke/trouble.nvim**: 显示代码错误
- **folke/which-key.nvim**: 快捷键提示
- **gelguy/wilder.nvim**: 命令模式补全
  - **romgrk/fzy-lua-native**: `wilder.nvim` 的 `fzy` 支持
- **nvim-telescope/telescope.nvim**: 通用模糊查找器
  - **nvim-lua/plenary.nvim**: `telescope.nvim` 所需
  - **nvim-tree/nvim-web-devicons**: nerd 字体图标
  - **jvgrootveld/telescope-zoxide**: 跳转到由 `zoxide` 记录的目录
  - **debugloop/telescope-undo.nvim**: 模糊查找撤销历史
  - **nvim-telescope/telescope-frecency.nvim**: 频繁和最近的文件跳转
  - **nvim-telescope/telescope-live-grep-args.nvim**: 使用 `live_grep` 时支持参数
  - **nvim-telescope/telescope-fzf-native.nvim**: `fzf` 搜索
  - **FabianWirth/search.nvim**: 多合一 telescope 集合面板
  - **ahmedkhalf/project.nvim**: 管理项目
  - **aaronhallaert/advanced-git-search.nvim**: 模糊查找 git 相关内容
    - **tpope/vim-rhubarb**: vim-fugitive 的 github 扩展
    - **tpope/vim-fugitive**: git 包装器
    - **sindrets/diffview.nvim**: 显示 git 的 diffview
- **mfussenegger/nvim-dap**: Neovim 的调试适配器协议（DAP）客户端实现
  - **rcarriga/nvim-dap-ui**: DAP 的 UI
    - **nvim-neotest/nvim-nio**: 异步 IO 库
  - **jay-babu/mason-nvim-dap.nvim**: 桥接 `mason.nvim` 和 `nvim-dap`

### UI

- **goolord/alpha-nvim**: 更好的启动页面
- **akinsho/bufferline.nvim**: 标签页和缓冲区管理
- **Jint-lzxy/nvim**: catppuccin 主题
- **j-hui/fidget.nvim**: 显示 LSP 实时状态
- **lewis6991/gitsigns.nvim**: 在 `statuscolum` 中显示 git 状态
- **lukas-reineke/indent-blankline.nvim**: 显示不同级别的缩进
- **nvim-lualine/lualine.nvim**: 最小、快速但可定制的 `statusline`
- **zbirenbaum/neodim**: 淡化未使用的符号
- **karb94/neoscroll.nvim**: 平滑滚动
- **rcarriga/nvim-notify**: 动画通知
- **folke/paint.nvim**: 轻松为缓冲区添加额外高亮
- **folke/todo-comments.nvim**: 高亮注释中的某些关键字
- **dstein64/nvim-scrollview**: 可滚动的滚动条