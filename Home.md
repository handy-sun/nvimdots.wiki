欢迎来到 nvimdots(handy) 中文维基！

## 配置文档

- [LSP 等工具的本地可执行文件](LocalExecutablesOfLsp)

## 个人配置快捷键 (用户级别 — `lua/user/keymap/`)

> 这些快捷键优先级高于原仓库，定义在 `lua/user/keymap/` 的各个文件中。
> 默认 **leader** 键为 `<Space>`。

### 模式说明
- `N` — 普通模式  |  `I` — 插入模式  |  `V` — 可视模式  |  `C` — 命令行模式  |  `T` — 终端模式
- `<C-p>` 同时按下 Ctrl 和 p；`<A-d>` 同时按下 Alt 和 d
- `<leader>ps` 依次按下 leader、p、s

---

### 已禁用的默认映射

为避免冲突，以下原仓库快捷键已被禁用：

| 模式 | 快捷键 | 来源 |
|:---:|:------:|:---|
| `N` | `<C-s>` | 原 editor 内置保存 |
| `N` | `<Esc>` | 原清除搜索高亮 |
| `N` | `<C-q>` | 原保存退出 |
| `N` | `<A-S-q>` | 原强制退出 |
| `V` | `J` | 原可视模式行下移 |
| `V` | `K` | 原可视模式行上移 |

---

### 编辑器操作

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 保存文件 | `N` | `<leader>w` |
| 直接退出 | `N` | `<leader>q` |
| 保存所有并退出 | `N` | `<leader><BS>` |
| 强制退出（不保存） | `N` | `<leader>Q` |
| 全选所有内容 | `N` | `<leader>va` |
| 重新加载当前 buffer | `N` | `<leader>e` |
| 清除搜索高亮 | `N` | `<Esc>`（core 默认，flash-aware） |
| 始终向前搜索 (`n`) | `N` | `n` |
| 始终向后搜索 (`N`) | `N` | `N` |
| 切换折叠 | `N` | `<S-Tab>`（core 默认） |
| 切换拼写检查 | `N` | `<leader>o`（core 默认） |

---

### 注释

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 切换当前行注释 | `N` | `<leader>/` |
| 切换选中行注释 | `V` | `<leader>/` |
| 切换注释（行，可带计数） | `N` | `gcc`（core 默认） |
| 切换注释（块，可带计数） | `N` | `gbc`（core 默认） |
| 注释操作符（行） | `N` | `gc`（core 默认） |
| 注释操作符（块） | `N` | `gb`（core 默认） |
| 注释选中（行） | `V` | `gc`（core 默认） |
| 注释选中（块） | `V` | `gb`（core 默认） |

---

### 文本编辑

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 上方插入空行 | `N` | `[\` |
| 下方插入空行 | `N` | `]\` |
| 光标后插入空格 | `N` | `[<space>` |
| 光标后追加空格 | `N` | `]<space>` |
| 删除行尾多余空格 | `N` | `<leader>W` |
| 拆分当前行 | `N` | `<leader><CR>` |
| 单引号包裹光标单词 | `N` | `<Leader>'` |
| 双引号包裹光标单词 | `N` | `<Leader>"` |
| 单引号包裹选中内容 | `V` | `<Leader>'` |
| 双引号包裹选中内容 | `V` | `<Leader>"` |
| 行尾追加分号 | `N` | `<Leader>;` |

---

### 行移动

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 上移当前行 | `N` | `<S-Up>` |
| 下移当前行 | `N` | `<S-Down>` |
| 上移选中行 | `V` | `<S-Up>` |
| 下移选中行 | `V` | `<S-Down>` |
| 复制到上方粘贴 | `N` | `<leader><Up>` |
| 复制到下方粘贴 | `N` | `<leader><Down>` |

---

### 寄存器操作

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 复制单词到寄存器 a | `N` | `sc` |
| 用寄存器 a 覆盖粘贴单词 | `N` | `sv` |
| 复制 WORD 到寄存器 b | `N` | `sw` |
| 用寄存器 b 覆盖粘贴 WORD | `N` | `so` |
| 粘贴到行尾（不含换行） | `N` | `s-` |
| 用寄存器 a 替换 | `N` | `sa` |
| 替换搜索词 | `N` | `s/` |
| 替换光标下单词 | `N` | `sr` |

---

### 窗口分割

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 左侧分割（填充目录路径） | `N` | `sh` |
| 右侧分割（填充目录路径） | `N` | `sl` |
| 上方分割（填充目录路径） | `N` | `sk` |
| 下方分割（填充目录路径） | `N` | `sj` |
| 编辑文件（填充目录路径） | `N` | `se` |

---

### 信息显示

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 显示所有寄存器 | `N` | `z'` |
| 显示所有标记 | `N` | `zm` |
| 显示所有 buffer | `N` | `zl` |
| 删除当前 buffer | `N` | `sd` |
| quickfix 上一条 | `N` | `z[` |
| quickfix 下一条 | `N` | `z]` |

---

### 插入模式

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 删除当前行 | `I` | `<C-d>` |
| 撤销 | `I` | `<C-z>` |
| 删除至行尾 | `I` | `<C-k>` |
| 移到行首 | `I` | `<Find>` |
| 移到行尾 | `I` | `<Select>` |

---

### 命令模式

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 填充当前文件绝对路径 | `C` | `<C-t>` |
| 移到命令行开头 | `C` | `<Home>` / `<Find>` |
| 移到命令行结尾 | `C` | `<End>` / `<Select>` |

---

### 系统剪贴板

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 复制到系统剪贴板 | `N` | `ss` |
| 复制选中到系统剪贴板 | `V` | `<leader><space>` |
| 从系统剪贴板粘贴 | `N` / `V` | `su` |
| Neovide 复制 | `V` | `<C-S-c>` |
| Neovide 粘贴 | `N` / `V` / `I` / `C` | `<S-Insert>` / `<C-S-v>` |
| Neovide 终端粘贴 | `T` | `<C-S-v>` |

---

### 新增插件 & 杂项

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 当前目录下搜索（忽略 ignore 规则、排除 `.git`） | `N` | `<leader>cp` |
| 当前目录下搜索（遵循 `.gitignore`） | `N` | `<leader>cP` |
| 切换 Tagbar 大纲 | `N` | `gi` |
| 切换命令行补全 | `N` | `<leader>tc` |
| 切换显示 Git 忽略文件 | `N` | `<leader>ni` |
| 切换 onedark 风格 | `N` | `<leader>ts` |
| 当前文件位置打开 Yazi | `N` / `V` | `<leader>-` |
| 当前工作目录打开 Yazi | `N` | `<leader>cw` |
| 恢复上次 Yazi 会话 | `N` | `<C-t>` |
| 显示 Noice 消息历史 | `N` | `<leader>m` |
| 显示 Noice 错误消息 | `N` | `<leader>M` |
| 使用 fzf-lua 查找文件 | `N` | `<leader>fF` |
| 使用 fzf-lua 搜索内容 | `N` | `<leader>fG` |
| 使用 fzf-lua 查找 buffer | `N` | `<leader>fB` |
| iswap 交互交换两项 | `N` | `<leader>is` |
| iswap 与另一项交换 | `N` | `<leader>iw` |
| iswap 与右侧交换 | `N` | `<leader>ir` |
| iswap 与左侧交换 | `N` | `<leader>il` |
| iswap 交换相邻节点 | `N` | `<leader>in` |
| iswap 与另一节点交换 | `N` | `<leader>iN` |
| iswap 交互移动 | `N` | `<leader>im` |
| iswap 移动到另一位置 | `N` | `<leader>iM` |
| iswap 向右移动 | `N` | `<leader>ie` |
| iswap 向左移动 | `N` | `<leader>ib` |
| iswap 移动节点 | `N` | `<leader>id` |
| iswap 移动节点到另一位置 | `N` | `<leader>iD` |

---

### Buffer 导航 (用户覆盖)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 上一个 buffer | `N` | `<C-i>` |
| 下一个 buffer | `N` | `<C-o>` |
| 向前 N 个 buffer | `N` | `<leader><Left>` / `<leader>,` |
| 向后 N 个 buffer | `N` | `<leader><Right>` / `<leader>.` |

---

### 保存/退出/Tab (用户覆盖)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 保存文件 | `N` | `<leader>w` |
| 退出 | `N` | `<leader>q` |
| 保存全部并退出 | `N` | `<leader><BS>` |
| 强制退出 | `N` | `<leader>Q` |
| 关闭当前 tab | `N` | `tc` |

---

### 跳转 (用户覆盖)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 跳转到单词 | `N` / `V` | `<leader>2` |

---

## 原仓库默认快捷键 (Core 级别 — `lua/keymap/`)

### 包管理器 (lazy.nvim)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 显示 lazy.nvim | `N` | `<leader>ph` |
| 同步插件 | `N` | `<leader>ps` |
| 更新插件 | `N` | `<leader>pu` |
| 安装插件 | `N` | `<leader>pi` |
| 插件日志 | `N` | `<leader>pl` |
| 检查插件 | `N` | `<leader>pc` |
| 调试插件 | `N` | `<leader>pd` |
| 性能分析 | `N` | `<leader>pp` |
| 恢复插件 | `N` | `<leader>pr` |
| 清理插件 | `N` | `<leader>px` |

---

### 文件树 (nvim-tree / edgy)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 切换文件树 | `N` | `<C-n>` |
| 找到当前文件 | `N` | `<leader>nf` |
| 刷新文件树 | `N` | `<leader>nr` |

---

### 终端 (toggleterm)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 退出终端模式 | `T` | `<Esc><Esc>` |
| 切换水平终端 | `N` / `I` / `T` | `<C-\>` |
| 切换垂直终端 | `N` / `I` / `T` | `<A-\>` 或 `<F5>` |
| 切换浮动终端 | `N` / `I` / `T` | `<A-d>` |
| 聚焦左侧窗口 | `T` | `<C-w>h` |
| 聚焦下方窗口 | `T` | `<C-w>j` |
| 聚焦上方窗口 | `T` | `<C-w>k` |
| 聚焦右侧窗口 | `T` | `<C-w>l` |

---

### Telescope / fzf-lua 搜索

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 命令面板 (keymaps picker) | `N` | `<C-p>` |
| Telescope 集合 | `N` | `<leader>fc` |
| 查找文件 | `N` | `<leader>ff` |
| 搜索模式 | `N` | `<leader>fp` |
| 搜索选中文本 | `V` | `<leader>fs` |
| Git 对象 | `N` | `<leader>fg` |
| Dossiers | `N` | `<leader>fd` |
| Miscellaneous | `N` | `<leader>fm` |
| 恢复上次搜索 (Telescope) | `N` | `<leader>fr` |
| 恢复上次搜索 (fzf-lua) | `N` | `<leader>fR` |

---

### LSP 操作 (lspsaga.nvim + trouble.nvim)

| 功能 | 模式 | 快捷键 | 作用域 |
|:---|:---:|:---|:---|
| 切换大纲 (Trouble symbols) | `N` | `go` | buffer |
| Telescope 符号大纲 | `N` | `gto` | buffer |
| 上一个诊断 | `N` | `g[` | buffer |
| 下一个诊断 | `N` | `g]` | buffer |
| 当前行诊断 | `N` | `<leader>lx` | buffer |
| 签名帮助 | `N` | `gs` | buffer |
| 重命名（文件范围） | `N` | `gr` | buffer |
| 重命名（项目范围） | `N` | `gR` | buffer |
| 悬停文档 | `N` | `K` | buffer |
| 代码操作 | `N` / `V` | `ga` | buffer |
| 预览定义 | `N` | `gd` | buffer |
| 跳转到定义 | `N` | `gD` | buffer |
| LSP 引用 | `N` | `gh` | buffer |
| LSP 实现 | `N` | `gm` | buffer |
| 传入调用 | `N` | `gci` | buffer |
| 传出调用 | `N` | `gco` | buffer |
| LSP 信息 | `N` | `<leader>li` | buffer |
| 重启 LSP | `N` | `<leader>lr` | buffer |
| 切换虚拟行 | `N` | `<leader>lv` | buffer |
| 切换 inlay hints | `N` | `<leader>lh` | buffer |
| 切换诊断列表 | `N` | `gt` | global |
| 工作区诊断 | `N` | `<leader>lw` | global |
| 项目诊断 | `N` | `<leader>lp` | global |
| 文档诊断 | `N` | `<leader>ld` | global |

---

### Git 操作

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| Git push | `N` | `gps` |
| Git pull | `N` | `gpl` |
| 打开 vim-fugitive | `N` | `<leader>gG` |
| 打开 lazygit | `N` | `<leader>gg` |
| 打开 diff 视图 | `N` | `<leader>gd` |
| 关闭 diff 视图 | `N` | `<leader>gD` |

---

### Gitsigns (buffer 作用域)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 下一个 hunk | `N` | `]g` |
| 上一个 hunk | `N` | `[g` |
| 暂存 hunk | `N` / `V` | `<leader>gs` |
| 重置 hunk | `N` / `V` | `<leader>gr` |
| 重置 buffer | `N` | `<leader>gR` |
| 预览 hunk | `N` | `<leader>gp` |
| Blame 行 | `N` | `<leader>gb` |
| 选择 hunk (text object) | `O` / `V` | `ih` |

---

### 调试 (nvim-dap)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 继续/运行 | `N` | `<F6>` |
| 终止 | `N` | `<F7>` |
| 切换断点 | `N` | `<F8>` |
| 步入 | `N` | `<F9>` |
| 步出 | `N` | `<F10>` |
| 步过 | `N` | `<F11>` |
| 条件断点 | `N` | `<leader>db` |
| 运行到光标 | `N` | `<leader>dc` |
| 运行上一次 | `N` | `<leader>dl` |
| 打开 REPL | `N` | `<leader>do` |
| 关闭 debug UI | `N` | `<leader>dC` |

---

### CodeCompanion (AI 聊天)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 选择聊天模型 | `N` | `<leader>cs` |
| 切换 CodeCompanion | `N` / `V` | `<leader>cc` |
| CodeCompanion Actions | `N` / `V` | `<leader>ck` |
| 添加选中到聊天 | `V` | `<leader>ca` |

---

### 跳转 (flash.nvim)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 跳转到单词 | `N` / `V` | `<leader>w` |
| 跳转到行 | `N` / `V` | `<leader>j` / `<leader>k` |
| 跳转到单字符 | `N` / `V` | `<leader>c` |
| 跳转到双字符 | `N` / `V` | `<leader>C` |

---

### Treesitter 文本对象

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 选择函数外层 | `V` / `O` | `af` |
| 选择函数内层 | `V` / `O` | `if` |
| 选择类外层 | `V` / `O` | `ac` |
| 选择类内层 | `V` / `O` | `ic` |
| 交换参数内层 | `N` | `<leader>a` |
| 交换参数外层 | `N` | `<leader>A` |
| 下一个函数开头 | `N` / `V` / `O` | `][` |
| 下一个类开头 | `N` / `V` / `O` | `]m` |
| 下一个函数结尾 | `N` / `V` / `O` | `]]` |
| 下一个类结尾 | `N` / `V` / `O` | `]M` |
| 上一个函数开头 | `N` / `V` / `O` | `[[` |
| 上一个类开头 | `N` / `V` / `O` | `[m` |
| 上一个函数结尾 | `N` / `V` / `O` | `[]` |
| 上一个类结尾 | `N` / `V` / `O` | `[M` |
| 重复上次移动 | `N` / `V` / `O` | `;` |
| Flash 语法树选择 | `O` | `m` |

---

### 格式化

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 切换自动格式化 | `N` | `<A-f>` |
| 手动格式化 | `N` | `<A-S-f>` |

---

### 会话管理 (persisted.nvim)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 保存会话 | `N` | `<leader>ss` |
| 加载会话 | `N` | `<leader>sl` |
| 删除会话 | `N` | `<leader>sd` |

---

### Buffer 导航 (core 默认)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 新建 buffer | `N` | `<leader>bn` |
| 下一个 buffer | `N` | `<A-i>` |
| 上一个 buffer | `N` | `<A-o>` |
| 右移当前 buffer | `N` | `<A-S-i>` |
| 左移当前 buffer | `N` | `<A-S-o>` |
| 关闭当前 buffer | `N` | `<A-q>` |
| 按扩展名排序 | `N` | `<leader>be` |
| 按目录排序 | `N` | `<leader>bd` |
| 跳转到 buffer N (1-9) | `N` | `<A-1>` ~ `<A-9>` |

---

### 窗口管理 (smart-splits.nvim)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 向左调整大小 | `N` | `<A-h>` |
| 向下调整大小 | `N` | `<A-j>` |
| 向上调整大小 | `N` | `<A-k>` |
| 向右调整大小 | `N` | `<A-l>` |
| 聚焦左窗口 | `N` | `<C-h>` |
| 聚焦下窗口 | `N` | `<C-j>` |
| 聚焦上窗口 | `N` | `<C-k>` |
| 聚焦右窗口 | `N` | `<C-l>` |
| 左移窗口 | `N` | `<leader>Wh` |
| 下移窗口 | `N` | `<leader>Wj` |
| 上移窗口 | `N` | `<leader>Wk` |
| 右移窗口 | `N` | `<leader>Wl` |

---

### Tab 管理

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 新建 tab | `N` | `tn` |
| 下一个 tab | `N` | `tk` |
| 上一个 tab | `N` | `tj` |
| 仅保留当前 tab | `N` | `to` |

---

### 内置编辑 (Vim builtins)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 保存文件 | `N` | `<C-s>`（被 user 禁用） |
| 保存并退出 | `N` | `<C-q>`（被 user 禁用） |
| 强制退出 | `N` | `<A-S-q>`（被 user 禁用） |
| 删除前一个块 | `I` | `<C-u>` |
| 左移光标 | `I` | `<C-b>` |
| 移到行首 | `I` | `<C-a>` |
| 保存文件 | `I` | `<C-s>` |
| 保存并退出 | `I` | `<C-q>` |
| 命令模式左移 | `C` | `<C-b>` |
| 命令模式右移 | `C` | `<C-f>` |
| 命令模式 Home | `C` | `<C-a>` |
| 命令模式 End | `C` | `<C-e>` |
| 命令模式删除 | `C` | `<C-d>` |
| 命令模式退格 | `C` | `<C-h>` |
| 命令模式补全路径 | `C` | `<C-t>` |
| 可视模式行下移 | `V` | `J`（被 user 禁用） |
| 可视模式行上移 | `V` | `K`（被 user 禁用） |
| 减少缩进 | `V` | `<` |
| 增加缩进 | `V` | `>` |
| 复制到行尾 | `N` | `Y` |
| 删除到行尾 | `N` | `D` |
| 下一个搜索结果（居中） | `N` | `n`（被 user 覆盖） |
| 上一个搜索结果（居中） | `N` | `N`（被 user 覆盖） |
| 连接下一行 | `N` | `J` |
| sudo 保存 | `N` | `<A-s>` |

---

### Markdown / 代码运行

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 切换 nvim 内 markdown 渲染 | `N` | `<F1>` |
| Markdown 预览（浏览器） | `N` | `<F12>` |
| 运行选中代码片段 | `V` | `<leader>r` |
| 运行整个文件 | `N` | `<leader>r` |

---

### 搜索替换 (grug-far)

| 功能 | 模式 | 快捷键 |
|:---|:---:|:---|
| 打开搜索替换面板 | `N` | `<leader>Ss` |
| 搜索替换当前词（项目） | `N` | `<leader>Sp` |
| 搜索替换选中文本（项目） | `V` | `<leader>Sp` |
| 搜索替换当前词（文件） | `N` | `<leader>Sf` |

---

**说明**
1. 快捷键 `<leader>` 默认为空格键 `<Space>`
2. 带 *buffer 作用域* 标记的快捷键只在有 LSP / Git 的 buffer 中生效
3. 被 user 禁用的快捷键说明优先级：用户配置会覆盖上游默认
