了解此配置：`:Tutor dots`！

## 通用设置

所有常用条目都已在 [settings.lua](https://github.com/ayamir/nvimdots/blob/main/lua/core/settings.lua) 中实现。

## 结构

`init.lua` 是配置根目录。它加载 `lua` 目录内的配置。

- `lua` 目录包含 4 个部分。

  - `core` 目录包含 neovim 的基础配置。

  - `keymap` 目录包含插件的快捷键绑定。

  - `modules` 目录包含三个主要子目录。

    - `plugins/{scope}.lua` 包含相应作用域内的插件。详见下文。

    - `configs/{scope}/` 目录包含根据给定作用域的插件设置。

    - `utils/icons.lua` 包含用于插件设置的图标。详见下文。

    - `utils/dap.lua` 包含 DAP 配置文件中最常用的几个函数。

    - `utils/keymap.lua` 包含用于快捷键重映射的辅助函数。这不是直接使用的。

    - `utils/init.lua` 包含插件使用的工具函数。详见下文。

    - **{scope} 定义**
      - `completion` 包含代码补全插件。

      - `editor` 包含改进原生 `nvim` 默认能力的插件。

      - `lang` 包含与某些编程语言相关的插件。

      - `tool` 包含使用外部工具并改变默认布局以为 `nvim` 提供新功能的插件。

      - `ui` 包含在用户启动 `nvim` 后呈现界面但不执行任何操作的插件。

  - `user` 目录包含用户自定义配置。

    - `plugins/{scope}.lua` 包含用户添加的（自定义）插件。
    - `configs/{plugin-name}.lua` 包含使用插件基础配置文件名的默认插件覆盖。
    - `configs/` 目录包含用户根据作用域添加的插件设置。
      - `dap-clients/` 目录包含 DAP 客户端的设置。
      - `lsp-servers/` 目录包含 LSP 服务器的设置。

    - `keymap/` 目录包含自定义快捷键。
    - `event.lua` 包含自定义用户事件。
    - `options.lua` 包含原生 `nvim` 的选项覆盖。
    - `settings.lua` 包含设置覆盖。

- `modules` 目录的默认（或基础）文件树如下：

```console
init.lua
   └── lua/
       └── modules/
           ├── plugins/
           │   ├── completion.lua
           │   ├── editor.lua
           │   ├── lang.lua
           │   ├── tool.lua
           │   └── ui.lua
           ├── configs/
           │   ├── completion/
           │   ├── editor/
           │   ├── lang/
           │   ├── tool/
           │   └── ui/
           └── utils/
               ├── dap.lua
               ├── icons.lua
               ├── keymap.lua
               └── init.lua
```

## 如何根据您的偏好进行自定义

### 关于用户覆盖（设置、选项、事件等）
> **注意：**
> - `lua/user` 在 `require` 的搜索路径中[可用](https://github.com/ayamir/nvimdots/blob/647c23f9973fbb4a1228948afeb792e15b8c04a0/lua/core/pack.lua#L26-L34)。因此，例如，您应该使用 `configs.editor` 而不是 `require("user.configs.editor")`。
> - 如果您想了解更多实现细节，[#888](https://github.com/ayamir/nvimdots/issues/888)、[#972](https://github.com/ayamir/nvimdots/issues/972) 和 [#973](https://github.com/ayamir/nvimdots/pull/973) 中的讨论可能很有用。

一般来说，我们有一个自定义加载器用于用户配置，它会尊重您的偏好（这意味着它会 _合并_ 或 _覆盖_ 基础配置）。它具有以下特点：
- 如果要合并的基础表中存在相应的键，它总是替换该值。
- 如果键不存在于表中，它总是追加（键，值）對。
- 如果现有表是嵌套表，其行为如下：

  - 如果用户提供的是表，
    - 如果嵌套表是列表，它总是追加给定值（并忽略键）；
    - 如果嵌套表是字典，它总是更新相应的值或追加（键，值）對
  - 如果用户提供的是函数，
    - 无论是否嵌套，它都会完全替换目标表。

例如，如果 `lsp_deps` 的默认设置是：

```lua
settings["lsp_deps"] = {
        "bashls",
        "clangd",
        "html",
        "jsonls",
        "lua_ls",
        "pylsp",
}
```

您可以通过以下方式调整配置（通过 `user/settings.lua`）：

- 合并条目

```lua
settings["lsp_deps"] = {
        "zls", -- zig lsp
}
--[[结果将是：
  {
    "bashls",
    "clangd",
    "html",
    "jsonls",
    "lua_ls",
    "pylsp",
    "zls"
  }
--]]
```

- 覆盖条目

```lua
settings["lsp_deps"] = function(defaults)
        return {
                defaults[5], -- "lua_ls"
                defaults[6], -- "pylsp"
                "zls", -- zig lsp
        }
end
--[[结果将是：
  {
    "lua_ls",
    "pylsp",
    "zls"
  }
--]]
```

请注意，底层实现（`load_plugin()`）始终将 `defaults` 表作为传递给函数的第一个参数。即：

```lua
-- 通过 user/configs/bufferline.lua 调整 bufferline.lua
return function(defaults)
         return {
                 options = {
                         number = nil,
                        -- 其他配置...
                         color_icons = defaults.options.color_icons, -- 引用基础配置
                }
        }
end
```

### 覆盖现有插件 `lazy.nvim` 相关配置的步骤

1. 在 `user/plugins/<scope>.lua` 中设置您的配置。

示例：在 `user/plugins/editor.lua` 中为 `olimorris/persisted.nvim` 设置 `lazy = false`。
```lua
editor["olimorris/persisted.nvim"] = {
        lazy = false,
}
```

### 修改插件配置的步骤

1. 检查插件是用 `lua` 还是其他语言编写。

2. 在 `user/configs/<plugin-name>.lua` 中添加新条目。注意该文件必须与 `lua/modules/configs/<scope>/` 中定义的父规范具有相同的名称。

3. 如果您的插件是用 `lua` 编写的，请通过以下方式覆盖：_(参见下面的示例)_

   - 如果只想替换 `modules/configs/<scope>/<plugin-name>.lua` 中定义的一些基础配置，请返回一个表。

   - 如果想完全替换 `modules/configs/<scope>/<plugin-name>.lua` 中定义的基础配置，请返回一个函数。

   - 如果不想调用 `setup` 函数（即您想使用插件的默认选项），请返回 `false`。

4. 如果您的插件是用 `Vimscript` 编写的，请通过以下方式覆盖：_(参见下面的示例)_

- 返回包含 `vim.g.<options> = foobar` 序列的函数。

示例：（如果插件是用 `lua` 编写的）：

- `user/configs/telescope.lua`

  - 通过返回表来更新值或添加（键，值）對。

  ```lua
  return {
        defaults = {
                mappings = {
                        n = {
                                ["q"] = "close",
                        },
                },
        },
  }
  ```

  - 通过返回函数完全替换默认值

  ```lua
  return {
        defaults = function()
                return {
                        mappings = {
                                n = {
                                        ["q"] = "close",
                                },
                        },
                }
        end,
  }
  ```

示例（如果插件是用 `VimScript` 编写的）：

- `user/configs/vim-go.lua`

```lua
return function()
        vim.g.go_doc_keywordprg_enabled = 1
end
```

### 添加新插件的步骤

1. 在 `user/configs/` 下创建一个名为 `<scope>` 的子目录，在 `plugins/` 下创建一个名为 `<scope>.lua` 的文件。`<scope>.lua` 应包含以下初始内容：
> **注意：** 这里我们采用与 `lua/modules/configs` 类似的结构进行用户配置

```lua
local custom = {}

return custom
```

2. 按照其他插件在 `plugins/` 和 `configs/` 中配置的方式添加此新插件。具体来说：

   - 在 `user/plugins/<scope>.lua` 中添加新条目 _(参见下面的示例)_

   - 在 `user/configs/<scope>` 下创建一个以插件名命名的新的 `.lua` 文件（文件名可以略有不同，只要您自己能理解即可）。

示例：

- `user/plugins/editor.lua`

```lua
local custom = {}

custom["folke/todo-comments.nvim"] = {
        lazy = true,
        event = "BufRead",
        config = require("configs.editor.todo-comments"), -- 引入该配置
}

return custom
```

- `user/configs/editor/todo-comments.lua`

```lua
return function() -- 此文件必须返回一个不接受参数且没有返回值的函数
        require("todo-comments").setup()
end
```

如果您想添加具有修改配置的 VimScript 插件，应该使用 `init` 而不是 `config`。例如：

- `user/plugins/editor.lua`

```lua
local editor = {}
editor["mg979/vim-visual-multi"] = {
        lazy = true,
        event = { "CursorHold", "CursorHoldI" },
        -- 使用 init 而不是 config
        init = require("configs.editor.visual-multi"),
}
return editor
```

- `user/configs/editor/visual-multi.lua`

```lua
return function()
        vim.g.VM_default_mappings = 0
        vim.g.VM_maps = {
                ["Find Under"] = "<C-x>",
                ["Find Subword Under"] = "<C-x>",
        }
        vim.g.VM_mouse_mappings = 1
end
```

### 完整示例
让我们将上述步骤应用到实际情况中：

- 我想修改 `specs.nvim` 的设置（`modules/configs/ui/specs.lua`）：

我们有基础规范（[`specs.lua`](https://github.com/ayamir/nvimdots/blob/f8103f07c4b9260a0cb4e507666f9ff248038dca/lua/modules/configs/ui/specs.lua)）如下：
```lua
return function()
        require("modules.utils").load_plugin("specs", {
                show_jumps = true,
                min_jump = 10,
                popup = {
                        delay_ms = 0, -- 弹出前延迟
                        inc_ms = 10, -- 用于淡入/调整大小效果的时间增量
                        blend = 10, -- 起始混合值，介于 0-100（完全透明）之间，参见 :h winblend
                        width = 10,
                        winhl = "PmenuSbar",
                        fader = require("specs").pulse_fader,
                        resizer = require("specs").shrink_resizer,
                },
                ignore_filetypes = {},
                ignore_buftypes = { nofile = true },
        })
end
```

1. 创建 `user/configs/specs.lua`;

2.1. **我想将 `popup.delay_ms` 设置为 20**：
```lua
-- 其他配置...（新的自动命令、用户命令等）

return {
        popup = {
                delay_ms = 20,
        }
}
```
`load_plugin` 会将此规范与父规范合并，然后调用 `require("specs").setup({final_spec})`

2.2. **我想自定义此插件**：
```lua
return function(defaults) -- 这是父规范，以防您需要引用
        -- 其他配置...（新的自动命令、用户命令等）

        defaults.show_jumps = true
        -- 或（完全替换）--
        defaults = { show_jumps = true }

        -- 最后... --
        return defaults
end

-- 或者您可以这样做 --

return function()
        return { show_jumps = true }
end
```
而 `load_plugin` 会改为执行：`require("specs").setup({opts})`

或者您可以通过返回一个调用 `require("specs").setup({})` 的函数来完全替换配置

```lua
return function()
    require("specs").setup({
         -- 选项
    })
end
```

**不要在覆盖文件中调用 `load_plugin`，这将导致无限递归调用然后栈溢出。**

2.3 **我想使用插件的默认选项**：
```lua
return false
```

- 我想添加一个新插件：

添加插件就像将插件规范添加到 `user/plugins/*.lua` 下的文件之一一样简单。您可以在其中创建任意多个文件。

您可以将 lua/plugins 文件夹配置为每个插件一个文件，或一个包含某些功能的所有插件规范的单独文件。示例：
```lua
return {
        -- 添加 symbols-outline
        ["simrat39/symbols-outline.nvim"] = {
                 lazy = true,
                 cmd = "SymbolsOutline",
                 opts = {
                        -- 在这里添加应传递给 setup() 函数的选项
                         position = "right",
                },
                -- 或 --
                config = function()
                        -- 自己设置插件
                 end
                -- 或 --
                config = require("configs.symbolsoutline") -- 这样也可以
        },
}
```

_（如果需要帮助，请随时提出问题。）_

### 禁用插件的步骤

1. 将插件的完整（仓库）名称添加到 `user/settings.lua` 中的 `settings["disabled_plugins"]`。

> **注意**：如果您想使用 fork 的仓库，则无需将原始仓库添加到 `disabled_plugins`，请参阅 [#1077](https://github.com/ayamir/nvimdots/issues/1077) 和 [#1079](https://github.com/ayamir/nvimdots/pull/1079)。

示例：

- `lua/settings.lua`

```lua
-- 禁用以下两个插件
settings["disabled_plugins"] = {
        "karb94/neoscroll.nvim",
        "dstein64/nvim-scrollview",
}
```

### 修改快捷键映射

- 对于原生 `nvim` 快捷键

  修改 `user/keymap/core.lua`

- 对于特定插件的快捷键

  修改 `user/keymap/<scope>.lua`

- 命令解析

  ```lua
      ┌─ sep     ┌── map_type
   ["n|gb"] = map_cr("BufferLinePick"):with_noremap():with_silent(),
     │  └── map_key          │              └── special     │
     └──── map_mode          └── map_content                └── special（可以链接）
  ```

- 将值设置为空或 `false` 以移除基础快捷键映射。

示例

- `user/keymap/ui.lua`

```lua
local bind = require("keymap.bind")
local map_cr = bind.map_cr
local map_cmd = bind.map_cmd
local map_callback = bind.map_callback

return {
        -- 移除默认快捷键
        ["n|<leader>nf"] = "",
        ["n|<leader>nr"] = false,
        -- 插件：telescope
        ["n|<leader><S-cr>"] = map_callback(function()
                        _command_panel()
                end)
                :with_noremap()
                :with_silent()
                :with_desc("tool: Toggle command panel"),
}
```

### 修改 LSP、linter 和格式化器

- 添加/删除语言服务器协议（LSP）服务器

  修改 `user/settings` -> `settings[lsp_deps]`，您可以在[这里](https://github.com/neovim/nvim-lspconfig/tree/master/lua/lspconfig/server_configurations)找到可用来源。然后在 `user/configs/lsp-servers` 中添加服务器配置文件，请参阅 `lua/modules/configs/completions/servers/` 了解如何配置服务器，您可以参考其他服务器的配置文件。重新启动 `nvim` 以安装新的 LSP 服务器。

  **注意**：某些 LSP 在安装运行时包时已经附带。例如，`dartls` 在安装 `dart` 运行时时已经附带，因此用户在调用 `:Mason` 时不会看到这些 LSP，请参阅 [#525](https://github.com/ayamir/nvimdots/pull/525)。

- 添加/删除 linter 和格式化器

  修改 `user/settings` -> `settings[null_ls_deps]`，您可以在[这里](https://github.com/nvimtools/none-ls.nvim/tree/main/lua/null-ls/builtins)找到可用来源。如果您想更改特定 `null-ls` 源的行为，请在 `user/configs/null-ls.lua` -> `sources` 表中设置额外参数。_(参见下面的示例)_ 重新启动 `nvim` 以安装新的 `null-ls` 源。

示例

- `user/configs/null-ls.lua`

```lua
local null_ls = require("null-ls")
local btns = null_ls.builtins

return {
        sources = {
                btns.formatting.black.with({
                        filetypes = { "python" },
                        extra_args = { "--fast", "-q", "-l", "120", "extend-ignore = E203, E501" },
                }),
        },
}
```

**注意**：某些 linter 和格式化器在安装运行时包时已经附带。例如，`dart_format` 在安装 `dart` 运行时时已经附带，因此用户在调用 `:Mason` 时不会看到这些格式化器。只需在 `settings[null_ls_deps]` 表中设置 `dart_format`，`mason-null-ls` 就会为您设置它，请参阅 [#525](https://github.com/ayamir/nvimdots/pull/525) 了解更多。

- 更改格式化器的全局行为

  - 禁用某些文件类型的格式化

    修改 `user/settings` -> `settings[formatter_block_list]`。

  - 禁用某些 LSP 服务器的格式化能力

    修改 `user/settings` -> `settings[server_formatting_block_list]`。

  - 定义额外的 <formatter> 参数

    在 `lua/user/configs/formatters/` 下创建一个名为 `<formatter_name>.lua` 的文件，并返回一个包含参数的表。

    例如：在 `lua/user/configs/formatters/` 下创建一个名为 `clang_format.lua` 的文件，内容为 `return {"-style=file"}`。（然后 `clang_format` 会尊重项目根目录下与格式相关的文件，如 `.clang-format`。）

- 更改 LSP 服务器和 Linter 行为

  - 创建和编辑 `user/configs/lsp-servers/<server-name>.lua`。
  - 请参阅 `lua/modules/configs/completions/servers/`。

### 修改 DAP 客户端

- 添加/删除调试适配器协议（DAP）客户端
  修改 `user/settings` -> `settings[dap_deps]`，您可以在[这里](https://github.com/jay-babu/mason-nvim-dap.nvim/blob/main/lua/mason-nvim-dap/mappings/source.lua)找到可用来源。然后在 `user/configs/dap-clients` 中添加客户端配置文件，请参阅 `lua/modules/configs/tool/dap/clients/` 了解如何配置 dap 客户端，您可以参考其他客户端配置文件。重新启动 `nvim` 以安装新的 DAP 客户端。

### 修改由 `autocmd` 定义的事件

- 修改 `user/event.lua`

- 请参阅 `lua/core/events.lua` 了解可用的键。

示例

- `user/events.lua`

```lua
local definitions = {
        -- 示例
        bufs = {
                { "BufWritePre", "COMMIT_EDITMSG", "setlocal noundofile" },
        },
}

return definitions
```

### 修改原生 `nvim` 选项

- 修改 `user/options.lua`

- 全局选项直接列出。

示例

- `user/options.lua`

```lua
vim.g.editorconfig = 0
local options = {
        autoindent = true,
}

return options
```

### 修改设置

- 修改 `user/settings.lua`。

- 请参阅 `lua/core/settings.lua` 了解键和相应的有效值。

示例

- `user/settings.lua`

```lua
local settings = {}

-- 示例
settings["use_ssh"] = true

settings["colorscheme"] = "catppuccin"

return settings
```

### 切换配色方案

- 修改 `user/settings.lua` 中 `colorscheme` 的值。

```lua
-- 例如将配色方案设置为 catppuccin-latte
settings["colorscheme"] = "catppuccin-latte"
```

**注意**：`lualine` 的配色方案也会根据当前 `nvim` 的配色方案而更改。如果您感兴趣，请参阅 `lua/modules/configs/ui/lualine.lua` 中的 `custom_theme` 函数。

所有修改后的配置将在您重新启动 `nvim` 后生效。

## 全局资源

### 调色板

此配置提供全局统一的调色板。您可以使用 `require("modules.utils").get_palette({ <color_name> = <hex_value> }?)` 获取全局调色板。特定颜色可以在 [settings.lua](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/core/settings.lua#L18-L23) 中覆盖，也可以作为函数参数传入。输入时您将获得参数补全。

修改调色板的优先级顺序为：

```
预设颜色 < 在 `settings.lua` 中定义的全局颜色 < 传入的函数参数
```

所有可用颜色可以在[这里](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/utils/init.lua#L3-L30)找到。您也可以在此文件中探索实现细节。

### 图标

此配置还提供专用图标集。可以通过 `require("modules.utils.icons").get(category, add_space?)` 访问。输入时您将获得参数补全。

您可以在[这里](https://github.com/ayamir/nvimdots/blob/main/lua/modules/utils/icons.lua)找到图标列表。

## 操作手册

- 查找单词

[![hop to find word](https://s2.loli.net/2022/01/06/WZKjvaF8qGEYP5R.png)](https://youtu.be/Otz09Gdk4NA)

- 区域操作

[![region operation](https://s2.loli.net/2022/01/06/PzcmOIksQNbeEpA.png)](https://youtu.be/4esdUMHXNTo)

## Catppuccin 配色方案使用指南

### 什么是 Catppuccin？<sup><a href="https://www.reddit.com/r/neovim/comments/r9619t/comment/hna3hz8">[[1]](https://www.reddit.com/r/neovim/comments/r9619t/comment/hna3hz8)</a></sup>

> Catppuccin 是一个社区驱动的舒缓柔和主题，旨在成为低对比度和高对比度主题之间的中间地带，提供温暖的调色板，包含 26 种赏心悦目的颜色，这些颜色足够明亮，在白天可见，又足够柔和，在夜间对眼睛友好。

### 基础用法

修改[这些行](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/configs/ui/catppuccin.lua#L2-L89)。（注意：此链接可能与 `HEAD` 略有不同，但可用作参考。）请参阅下文对每个选项的详细说明。

#### 通用

这些设置与任何组无关，全局独立。

- `flavour`：_（可以是以下之一：`latte`、`frappe`、`macchiato` 或 `mocha`）_ 这是**必需的**。您**必须**设置此值才能使 catppuccin 正常工作。请注意，`latte` 是浅色配色方案，其余都是深色方案；`mocha` 调色板是唯一经过修改以使 catppuccin 看起来像 v0.1 的版本。请查看[此 PR](https://github.com/ayamir/nvimdots/pull/163)了解详情。
- `transparent_background`：_（布尔值）_ 如果为 true，则禁用设置背景色。
- `term_colors`：_（布尔值）_ 如果为 true，则设置终端颜色（即 `g:terminal_color_0`）。

#### 淡化非活动状态

此设置管理淡化**非活动**分割/窗口/缓冲区的功能。

- `enabled`：_（布尔值）_ 如果为 true，则淡化非活动窗口、缓冲区或分割的背景色。
- `shade`：_（字符串）_ 设置应用于非活动分割、窗口或缓冲区的阴影色。
- `percentage`：_（0 到 1 之间的数字）_ 应用于非活动窗口、分割或缓冲区的阴影百分比。

#### 样式

处理常规高亮组的样式_（详见 `:h highlight-args`）_：

- `comments`：_（表）_ 更改注释的样式。
- `functions`：_（表）_ 更改函数的样式_（例如配置中的 [button](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/configs/ui/alpha.lua#L28)）_。
- `keywords`：_（表）_ 更改关键字的样式_（例如 `local`）_。
- `strings`：_（表）_ 更改字符串的样式。
- `variables`：_（表）_ 更改变量的样式。
- `properties`：_（表）_ 更改只有 getter 和/或 setter 的虚字段的样式_（例如字段访问 `tbl.field`）_。
- `operators`：_（表）_ 更改操作符的样式。
- `conditionals`：_（表）_ 更改条件检查关键字的样式_（例如 `if`）_。
- `loops`：_（表）_ 更改循环关键字的样式_（例如 `for`）_。
- `booleans`：_（表）_ 更改布尔值的样式。
- `numbers`：_（表）_ 更改数字的样式。
- `types`：_（表）_ 更改类型的样式_（例如 `int`）_。

#### 集成

这些集成允许 catppuccin 设置各种插件的主题。要启用集成，您需要将其设置为 `true`。

#### 使用自动编译功能

> Catppuccin 是一个高度可自定义和可配置的配色方案。然而，这需要付出复杂性和执行时间的代价。

Catppuccin 可以预计算配置结果并将结果存储在编译的 lua 文件中。这些预缓存的值后来用于设置高亮。默认情况下，缓存文件存储在 `vim.fn.stdpath("cache") .. "/catppuccin"`（使用 `:lua print(vim.fn.stdpath("cache") .. "/catppuccin")` 查看它在您计算机上的位置）。您可以通过修改[这一行](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/configs/ui/catppuccin.lua#L17)来更改此行为。

> **注意**：从 2022 年 10 月 7 日起，catppuccin 应该能够在设置表更改时自动重新编译。您无法禁用此功能。

### 高级功能

#### 自定义调色板

对当前外观不满意？您可以像 `mocha` 一样自己修改调色板！

#### 获取 catppuccin 颜色

```lua
local latte = require("catppuccin.palettes").get_palette "latte"
local frappe = require("catppuccin.palettes").get_palette "frappe"
local macchiato = require("catppuccin.palettes").get_palette "frappe"
local mocha = require("catppuccin.palettes").get_palette "mocha"

local colors = require("catppuccin.palettes").get_palette() -- 当前风味的调色板
```

这些行都将分别返回一个表，其中键是颜色的名称，值是它的十六进制值。

#### 覆盖高亮组

全局高亮组可以按如下方式覆盖：

```lua
custom_highlights = function(cp)
        return {
                <hl_group> = { <fields> }
        }
end
```

这是一个示例：

```lua
require("catppuccin").setup({
        custom_highlights = function(cp)
                return {
                        Comment = { fg = cp.flamingo },
                        ["@constant.builtin"] = { fg = cp.peach, style = {} },
                        ["@comment"] = { fg = cp.surface2, style = { "italic" } },
                }
        end,
})
```

从[这一行](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/configs/ui/catppuccin.lua#L121)开始，可以按如下方式覆盖每种风味的高亮组：

```lua
highlight_overrides = {
        all = function(cp) -- 全局高亮，如果存在将替换 custom_highlights
                return {
                        <hl_group> = { <fields> }
                }
        end, -- 每种风味相同
        latte = function(latte) end,
        frappe = function(frappe) end,
        macchiato = function(macchiato) end,
        mocha = function(mocha) end,
}
```

这是一个示例：

```lua
local ucolors = require("catppuccin.utils.colors")
require("catppuccin").setup({
        highlight_overrides = {
                all = function(colors)
                        return {
                                NvimTreeNormal = { fg = colors.none },
                                CmpBorder = { fg = "#3E4145" },
                        }
                end,
                latte = function(latte)
                        return {
                                Normal = { fg = ucolors.darken(latte.base, 0.7, latte.mantle) },
                        }
                end,
                frappe = function(frappe)
                        return {
                                ["@comment"] = { fg = frappe.surface2, style = { "italic" } },
                        }
                end,
                macchiato = function(macchiato)
                        return {
                                LineNr = { fg = macchiato.overlay1 },
                        }
                end,
                mocha = function(mocha)
                        return {
                                Comment = { fg = mocha.flamingo },
                        }
                end,
        },
})
```

此外，如果您想在以后加载其他自定义高亮，可以使用此函数：

```lua
require("catppuccin.lib.highlighter").syntax()
```

例如：

```lua
local colors = require("catppuccin.palettes").get_palette() -- 从调色板获取颜色
require("catppuccin.lib.highlighter").syntax({
        Comment = { fg = colors.surface0 }
})
```

> **注意**：使用 `require("catppuccin.lib.highlighter").syntax()` 函数加载的自定义高亮**不会**被预编译。
>
> 与可以更新高亮组的 `:highlight` 命令不同，此函数完全替换定义。（`:h nvim_set_hl`）

#### 覆盖颜色

可以使用 `color_overrides` 从[这一行](https://github.com/ayamir/nvimdots/blob/6d814aad5455aa8d248ed6af7b56fc4e99e40f48/lua/modules/configs/ui/catppuccin.lua#L90)开始覆盖颜色，如下所示：

```lua
require("catppuccin").setup {
        color_overrides = {
                all = {
                        text = "#FFFFFF",
                },
                latte = {
                        base = "#FF0000",
                        mantle = "#242424",
                        crust = "#474747",
                },
                frappe = {},
                macchiato = {},
                mocha = {},
        }
}
```

#### 想了解更多详情？

- 访问 GitHub 上的 [catppuccin](https://github.com/catppuccin/nvim)！