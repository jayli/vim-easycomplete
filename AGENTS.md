# vim-easycomplete — agent 记忆

Vim 8.2+ / Neovim 0.7+ 的补全插件。同一份代码同时跑 vimscript（vim）与 lua（nvim），核心匹配算法有 rust / lua 双实现。仓库无测试、无 lint/格式化配置、无 Makefile / package.json。

## 常用命令

仓库里**没有**测试套件、linter、formatter（`.editorconfig` / `stylua.toml` / `luacheckrc` / `vint` / `shellcheck` 均不存在）。能做的只有语法级检查，都在仓库根目录执行：

```bash
# lua 语法检查（需要 luajit；本机 /opt/homebrew/bin/luajit）
for f in $(git ls-files '*.lua'); do luajit -bl "$f" >/dev/null || echo "FAIL $f"; done

# installer shell 脚本语法检查
for f in autoload/easycomplete/installer/*.sh; do bash -n "$f" || echo "FAIL $f"; done

# vimscript 能否被 nvim 加载（无输出即通过）
nvim --headless -u NONE -c "set rtp+=$PWD" -c 'runtime! plugin/easycomplete.vim' -c 'qa!'
```

冒烟检查（确认全部 autoload 可 source、全部 lua 模块可 require）：

```bash
# 1) 全部 autoload vimscript 能否 source（期望 sourced ok: 60, errors: 0）
nvim --headless -u NONE -c "set rtp+=$PWD" -c 'runtime! plugin/easycomplete.vim' \
  -c 'let n=0 | let bad=[] | for f in split(globpath($PWD . "/autoload", "**/*.vim"), "\n") | try | execute "source " . fnameescape(f) | let n=n+1 | catch | call add(bad, f . " => " . v:exception) | endtry | endfor | echo "sourced ok: " . n . ", errors: " . len(bad) | for e in bad | echo e | endfor' \
  -c 'qa!'

# 2) 全部 lua 模块能否 require（期望 require ok: 7/7）
nvim --headless -u NONE -c "set rtp+=$PWD" -c 'runtime! plugin/easycomplete.vim' \
  -c 'lua local ok=0 for _,m in ipairs{"easycomplete","easycomplete.util","easycomplete.pum","easycomplete.cmdline","easycomplete.ghost_text","easycomplete.luasnip","easycomplete.lib.speed"} do local s,e=pcall(require,m) print((s and "OK   " or "FAIL ")..m..(s and "" or (" => "..tostring(e)))) if s then ok=ok+1 end end print("require ok: "..ok.."/7")' \
  -c 'qa!'
```

两条命令末尾都会打印 `Error in command line: E136 ... ShaDa`（headless 下 shada 写不回去），与检查结果无关，忽略即可。

重编译 rust 加速库（**需要 cargo，本机当前未安装**）：

```bash
./build.sh    # 固定 --target x86_64-apple-darwin，产物 target/release/libeasycomplete_rust_speed.dylib
```

在 vim/nvim 内安装 LSP server（装到 `~/.config/vim-easycomplete/servers/<plugin-name>/`）：

```vim
:InstallLspServer          " 当前 filetype
:InstallLspServer lua      " 指定 plugin name
```

## 架构与代码地图

```
plugin/easycomplete.vim        默认值 + 29 个 source 注册 + 命令 + 按键 + autocmd
autoload/easycomplete.vim      补全状态机（FirstComplete / SecondComplete、任务队列、匹配缓存）
autoload/easycomplete/lsp.vim  LSP 客户端（改自 vim-lsp）+ lsp/client.vim + lsp/callbag.vim
autoload/easycomplete/pum.vim  nvim 专用自绘浮动窗口 PUM（vim 走原生 complete()）
autoload/easycomplete/sources/ 每语言一个 source
autoload/easycomplete/installer/  每语言一个 .sh 安装脚本 + 3 个公共脚本
lua/easycomplete/*.lua         nvim 侧模块（util / cmdline / ghost_text / luasnip / pum 包装）
lua/easycomplete/lib/speed.{lua,rs}  匹配算法的 lua 与 rust 双实现
pythonx/EasyCompleteUtil/      python3 辅助（get_arch / is_macos / sha256 / snippets 解析）
dict/  snippets/               词表与 snipmate 片段数据
```

**一次补全的流向**（nvim）：

`TextChangedI` → `easycomplete#TextChangedI` → `s:LazyFireTyping`（去抖，连续同字符 70ms）→ `easycomplete#typing` → `s:DoComplete` → `s:MainCompleteHandler` → `s:CompletorCallingAtFirstComplete`

在 `CompletorCallingAtFirstComplete` 里 source 顺序是硬编码的：`path` 最前（有排他性），然后是带 `command` 的 LSP source，最后是 `buf` / `snips`。每个 source 的 `completor()` 异步回调 `easycomplete#complete()` → `easycomplete#CompleteAdd()` 写入 `g:easycomplete_menuitems` 并标记任务队列；队列全 done 或 500ms 超时后 `s:FirstCompleteRendering` → `easycomplete#util#CompleteMenuFilter`（nvim 走 lua/rust，vim 走 `matchfuzzypos`）→ `s:complete()` → nvim 调 `easycomplete#pum#complete`，vim 调原生 `complete()`。

继续输入走 SecondComplete：`TextChangedP` → `s:CompleteTypingMatch`，在 FirstComplete 的全量结果上重新过滤，不再发 LSP 请求。

**关键约定**

- source 注册：`easycomplete#RegisterSource({name, whitelist, completor, constructor?, command?, gotodefinition?, semantic_triggers?, root_uri_patterns?, cr_handler?})`，LSP server 再用 `easycomplete#RegisterLspServer(opt, config)` 挂到 `g:easycomplete_source[name].lsp`。
- 绝大多数语言 source 只是三行样板：`constructor` 里 `RegisterLspServer` + `completor` 返回 `easycomplete#DoLspComplete()` + `GotoDefinition` 返回 `easycomplete#DoLspDefinition()`。`ts` / `tn` / `path` / `buf` / `snips` 是手写特例。
- 配置全部是 `g:easycomplete_*` 全局变量；`require("easycomplete").config{...}` 只是把它们写进 `vim.g`。`easycomplete#ok('g:easycomplete_x')` 读 `g:`，变量不存在时回落到 plugin 加载时快照 `g:easycomplete_config`。
- rust 加速的开关链：`util.rust_ready()` 要求 `g:easycomplete_rust_enable != 0` **且** `util.get_arch() == "x86_64"` **且** `util.is_macos()` **且** dylib 可执行。后两个条件经 `easycomplete#util#GetArch/IsMacOS` → `easycomplete#python#*` → `py3`，**没有 python3 provider 时返回空串，rust 路径静默关闭**（lua 回退）。Apple Silicon 上永远走 lua。

**生成物，不要手改**

- `target/release/libeasycomplete_rust_speed.dylib` — 已入库的构建产物，只能用 `./build.sh` 重生成。
- `doc/tags` — `:helptags` 产物（当前只有 2 条）。
- `Cargo.lock`。

## 这个仓库特有的坑

**加一门语言要同时改三处，文件名还常常对不上**

1. `autoload/easycomplete/sources/<name>.vim`
2. `autoload/easycomplete/installer/<name>.sh`（文件名必须严格等于 plugin name，`s:DoInstall` 直接拼 `installer_dir . '/' . name . '.sh'`；`:InstallLspServer tabnine` 会被改写成 `tn`）
3. `plugin/easycomplete.vim` 里的 `augroup easycomplete#PluginRegister` 注册块

source 文件名与 plugin name 有 5 处不一致，改的时候别按文件名猜：`bash.vim`→`sh`、`cs.vim`→`c#`、`kotlin.vim`→`kt`、`ruby.vim`→`rb`、`yaml.vim`→`yml`。

**`./build.sh` 会 `rm -rf ./target/release`，而该目录下的 dylib 是 git 追踪的**。跑一次就会产生二进制 diff（且本机无 cargo，跑不起来）。要重编译先确认后果。

**文档里的默认值仍可能与代码不一致，以 `plugin/easycomplete.vim` 为准**。`README.md` / `README-cn.md` 已对齐；`doc/easycomplete.txt` 与 `custom-config.md` 里 `winborder` / `pum_format` / `ghost_text` 的示例和默认值表格仍写的是旧值。改默认值时这四个文件都要跟。

**已知的坏命令 / 死代码**（实测）：

- `:EasyCompleteAiCoding` 在 `plugin/easycomplete.vim` 里注册，但 `easycomplete#AiCoding` 从未定义，执行报 `E117: Unknown function`。
- README 写的 `:LintEasyComplete` 不存在，实际命令是 `:LintEasycomplete`（小写 c）。
- `:CleanLog` / `:CloseLog` / `:Log` 由 `easycomplete#log#init()` 定义，只有在 buffer 触发过 `easycomplete#Enable()` 之后才存在。
- `s:SnippetsInit` 里调的是全局 `LuaSnipSupports()`（仓库内无此定义），必然抛 E117 并被 `catch` 吞掉，导致 UltiSnips 分支的 `g:UltiSnipsSnippetDirectories` / `g:UltiSnipsEnableSnipMate` 永远不会设置；它引用的 `snippets/ultisnips` 目录也不存在（片段实际在 `snippets/`，snipmate 格式，由 `lua/easycomplete/luasnip.lua` 加载）。

**其他容易踩的**

- 没有 `package.json`，但 `.github/workflows/ci.yml` 在跑 `yarn` —— CI 实质空转，别把它当验证信号。
- `easycomplete#ok()` 在空 buffer（`bufname()` 为空）返回 false，整条补全链静默不启动；quickfix / terminal 窗口同理（`easycomplete#util#EnvReady`）。
- 插件入口有双 guard（`g:easycomplete_default_plugin_init` / `g:easycomplete_script_loaded`），重复 source 安全。
- LSP 优先用 `~/.config/vim-easycomplete/servers/<name>/<command>`，其次才用 PATH 里的同名命令。
- `autoload/easycomplete/sources/ts.vim` 会在 `reload` 前把整个 buffer 写到 `tempname()` 临时文件，并 `sleep 5ms` 轮询最多 250ms 等 tsserver reload 完成——大文件下是明确的卡顿来源。
- `lua/easycomplete/util.lua` 里 `util.matchfuzzypos` 无条件调 `rust_speed.matchfuzzypos`，`rust_speed` 为 nil 时会报错（当前无调用方，动它之前先确认）。
