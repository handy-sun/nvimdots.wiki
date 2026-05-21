# LSP 等工具的本地可执行文件

这页记录当前配置中哪些工具会绕过 Mason，从本机 `PATH` 里寻找可执行文件。

## 规则

严格使用本地工具的配置会使用 `system_exepath()`：

- 遍历 `vim.env.PATH`
- 跳过 `vim.fn.stdpath("data") .. "/mason/bin/"`
- 只返回 Mason 目录之外的可执行文件
- 找不到本地可执行文件时返回 `nil` 或显式报错

`lua/user/configs/mason.lua` 里设置了：

```lua
PATH = "append"
```

这表示 Mason 的 `bin` 会追加到 `PATH` 后面，所以系统路径通常优先于 Mason。
但这不等于严格绕过 Mason：使用 `vim.fn.exepath()` 的配置在系统路径找不到时仍可能落到 Mason。

## 严格绕过 Mason

这些工具明确排除了 Mason 的 `bin` 目录。

| 类型 | 工具 | 配置位置 |
| --- | --- | --- |
| LSP | `clangd` | `lua/user/configs/lsp.lua` |
| LSP | `lua-language-server` (`lua_ls`) | `lua/user/configs/lsp.lua` |
| LSP | `nil` (`nil_ls`) | `lua/user/configs/lsp.lua` |
| LSP | `rust-analyzer` | `lua/user/configs/rust.lua` |
| `clangd` query driver | `clang++`, `clang`, `gcc`, `g++` | `lua/user/configs/lsp.lua` |
| null-ls formatter | `clang-format` (`clang_format`) | `lua/user/configs/null-ls.lua` |
| null-ls formatter | `stylua` | `lua/user/configs/null-ls.lua` |

补充说明：

- `rust-analyzer` 通过 `rustaceanvim` 配置，不走 `mason-lspconfig`。
- `clang-format` 已从 `lua/user/settings.lua` 的 `settings["null_ls_deps"]` 移除，避免 Mason bootstrap 时继续安装。
- `clang-format` 仍复用 `lua/modules/configs/completion/formatters/clang_format.lua` 里的项目感知参数逻辑。

## 仍由 Mason 安装

这些工具目前仍通过 Mason 安装或管理。

| 类型 | 工具 | 来源 |
| --- | --- | --- |
| LSP | `bashls`, `jsonls` | `lua/user/settings.lua` 的 `settings["lsp_deps"]` |
| null-ls | `shfmt`, `vint` | `lua/user/settings.lua` 的 `settings["null_ls_deps"]` |
| DAP | `codelldb`, `delve`, `python` (`debugpy`) | `lua/core/settings.lua` 的 `settings["dap_deps"]` |

## PATH 优先但不严格排除 Mason

这些 DAP 配置使用 `vim.fn.exepath()`。由于 Mason 被追加到 `PATH` 后面，系统可执行文件会优先；但如果系统路径里没有对应工具，仍可能使用 Mason 的版本。

| 类型 | 工具 | 配置位置 |
| --- | --- | --- |
| DAP | `lldb-vscode` | `lua/modules/configs/tool/dap/clients/lldb.lua` |
| DAP | `codelldb` | `lua/modules/configs/tool/dap/clients/codelldb.lua` |
| DAP | `go-debug-adapter` | `lua/modules/configs/tool/dap/clients/delve.lua` |
| DAP | `dlv` | `lua/modules/configs/tool/dap/clients/delve.lua` |

`debugpy` 是例外：它在 `lua/modules/configs/tool/dap/clients/python.lua` 中明确从 `$MASON/packages/debugpy/...` 启动。

## 维护清单

以后如果要把其他工具也改成本地系统版本：

1. 如果必须排除 Mason，使用 `system_exepath()`，不要只用 `vim.fn.exepath()`。
2. 如果不希望 Mason 继续安装对应工具，从 `lsp_deps`、`null_ls_deps` 或 `dap_deps` 中移除它。
3. 覆盖 null-ls source 时，保留默认 filetypes 和 extra args，除非确实要改变行为。
4. 修改后用 `:LspInfo`、`:NullLsInfo` 或对应 DAP adapter 配置确认实际路径。
