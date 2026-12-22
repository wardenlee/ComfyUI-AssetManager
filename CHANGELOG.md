# Changelog

All notable changes to **ComfyUI-AssetManager** are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> 本文件记录 **ComfyUI-AssetManager** 的所有重要改动，遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与[语义化版本](https://semver.org/lang/zh-CN/)。

## [1.3.17] - 2026-12-22

### Changed · 变更

- **Folder-view left column: 4 equal-width button columns, no wasted space.** The two button rows (`新建 / 改名 / 删除 / 刷新` and `多选 / 剪切 / 粘贴 / 下载`) used to be flexbox with content-sized buttons, leaving empty space on the right of the 252px column. They are now a 4-column grid (`repeat(4, minmax(0, 1fr))`) that fills the full width, with a uniform 12px font size, centered labels, and tree rows that fill the column width as well.
  **文件夹视图左栏：4 列等宽按钮，右侧不留空。** 原来两行按钮（新建/改名/删除/刷新、多选/剪切/粘贴/下载）按文字长短排列，252px 左栏右侧空一块。现在改成 4 列等宽网格铺满整栏，字号统一 12px、文字居中，文件夹树行也占满整栏宽度。
- **One root button replaces the redundant breadcrumb + tree root row.** Between the buttons and the divider, the breadcrumb used to repeat the currently selected folder that was already highlighted in the tree below. That line is now a single 「根目录」 button that takes you back to root and highlights when you're already at root; the hardcoded 「根」 row at the top of the tree is removed. `↑` / `↓` keyboard navigation and Shift-range folder selection now operate on real subfolders only.
  **一行「根目录」按钮取代重复的面包屑和树顶「根」行。** 按钮与横线之间原来显示当前所在文件夹路径，和下面树里高亮的那行重复。现在改为一行「根目录」按钮（点它回根，在根目录时高亮），树里原本硬编码的第一行「根」同时移除。`↑` / `↓` 键盘导航与 Shift 连选现在只针对真实子目录。

### Notes · 说明

- **Unchanged by design:** the **last download record** pinned to the bottom of the left column stays persistent across folder switches, view switches, panel close/reopen and page reload — it only changes when a new download finishes. The automatic restoration of the last-used view (grid / calendar / folder) on panel open also stays as is.
  **刻意保持不变：** 左栏底部「上次下载」记录持久不消失，切文件夹、切视图、关面板、刷新页面都不改它，只有新的下载完成才覆盖；打开面板时自动恢复上次所用视图（网格 / 日历 / 文件夹）的行为也保持原样。

## [1.3.16] - 2026-12-21

### Added · 新增

- **Video cards stream the first frame instead of waiting for ffmpeg.** The single biggest remaining cause of "slow thumbnails" was videos: each card pointed at `/asset/thumb?src=...`, and the first view of every video had to wait for ffmpeg to decode a frame and write a cache file before anything appeared. Cards now render a muted, looping `<video>` that streams straight from the source — the browser shows the first frame as bytes arrive, with **zero server-side wait**. Archived entries reuse the `thumb.jpg` already written at archive time as a `poster`; output videos skip extraction entirely. If the browser can't decode a stream (unsupported codec / `moov` at EOF), the card falls back to the old poster + canvas capture path.
  **视频卡改为流式首帧，不再等 ffmpeg。** "缩略图慢"最后的大头是视频：每张卡都指向 `/asset/thumb?src=...`，第一次看每个视频都要等 ffmpeg 解码一帧、写缓存才有画面。现在卡片直接渲染静音循环的 `<video>`，从源文件流式拉取 —— 浏览器边下边显首帧，**服务端零等待**。归档条目复用归档时写好的 `thumb.jpg` 当 `poster`；output 视频完全不抽帧。浏览器解不了流（编码不支持 / `moov` 在文件尾）时，卡片回退到老的封面 + canvas 截帧兜底。
- **Lazy media loading via IntersectionObserver.** Video cards don't set `src` until they're within 400px of the viewport (`rootMargin: "400px 0px"`), so a 200-item folder no longer kicks off dozens of simultaneous video downloads. Images keep the browser's native `loading="lazy"`. Once a card enters view it's unobserved, so scrolling back is instant.
  **视频卡用 IntersectionObserver 眼到加载。** 视频卡进入视口前 400px 才赋 `src`（`rootMargin: "400px 0px"`），200 个文件的文件夹不会一上来就并发下几十个视频。图片仍用浏览器原生 `loading="lazy"`。卡片进视口即取消观察，滚回来是瞬时的。
- **Batched rendering (60 at a time).** `renderGrid` / `renderFolder` no longer build the entire grid in one pass. The first 60 cards go in via a `DocumentFragment`, the rest are appended one frame at a time. Selection still works against the full `list`, so Shift-range selection, keyboard navigation and multi-select are unchanged — a new verifier pins both layers.
  **分批渲染（每批 60 张）。** `renderGrid` / `renderFolder` 不再一次性建整个网格。前 60 张用 `DocumentFragment` 一次插入，其余逐帧追加。选中逻辑仍基于全量 `list`，所以 Shift 连选、键盘导航、多选完全不变 —— 新验证器钉死这两层。

### Changed · 变更

- **Image thumbnails: WebP first, EXIF-correct, ETag-304.** Thumbnails now prefer WebP (smaller at the same width, falls back to JPEG if Pillow lacks WebP), honour EXIF orientation so phone photos aren't sideways, and carry an ETag derived from the cache filename. A repeat request with `If-None-Match` returns `304` instead of re-sending bytes; `Cache-Control` is now `public, max-age=0, must-revalidate` instead of a one-week hard cache, so an overwritten source is reflected on the next view.
  **图片缩略图：WebP 优先、EXIF 转正、ETag-304。** 缩略图优先 WebP（同宽更小，Pillow 没编 WebP 就退 JPEG），按 EXIF 转正避免手机照片躺倒，并用缓存文件名派生 ETag。带 `If-None-Match` 的重复请求返回 `304` 而不是重传字节；`Cache-Control` 从一周硬缓存改为 `public, max-age=0, must-revalidate`，源文件被覆盖后下一次查看就能反映。
- **Thumbnail cache hygiene: in-flight coalescing + bounded pruning.** Concurrent requests for the same image now share one decode via an `Event` (leader does the work, followers wait), so a screenful of duplicates no longer spins up three Pillow passes. Every 200 builds the cache directory is swept and trimmed to at most 20,000 files by mtime, so long-lived installs don't grow without limit.
  **缩略图缓存卫生：并发合并 + 有界淘汰。** 同一张图的并发请求现在用 `Event` 共用一次解码（leader 干活、followers 等），一屏里的重复卡片不会再起三遍 Pillow。每生成 200 张扫一次缓存目录，按 mtime 裁到最多 20,000 个文件，长期使用的安装不会无限膨胀。

### Notes · 说明

- **Known boundary: videos with `moov` at the end of the file may still buffer.** Browsers need the MP4 index before they can show a frame; files not written with fast-start may wait until enough bytes arrive. The poster fallback covers the decode-failure case, but a slow first frame on such files is a property of the source encoding, not this plugin. Re-encoding with fast-start (`-movflags +faststart`) fixes it.
  **已知边界：`moov` 在文件尾的视频仍可能要缓冲。** 浏览器需要 MP4 索引才能出帧；没写 fast-start 的文件可能要等到足够字节到位。poster 兜底覆盖的是解码失败的情形，这类文件首帧慢是源编码的属性，不是插件的问题。用 fast-start 重编码（`-movflags +faststart`）可解决。

## [1.3.15] - 2026-12-14

### Added · 新增

- **The grid loads thumbnails, not originals.** Until now every image card pointed straight at the full file (`/asset/output_file`), so a 7×4 screenful pulled dozens of MB and decoded well over a hundred megapixels — the real reason the panel "arrived quickly and then filled in slowly". `/asset/thumb` now also serves **images**: `ensure_image_thumb` downsizes to `thumb_width` (480px by default) as a JPEG into the cache directory, keyed by **path + size + mtime + width**, at most 3 generations at a time. The original is fetched only when you open a preview or download. Measured on a 1200×900 noisy PNG: **3.1 MB → 55 KB**.
  **网格拉的是缩略图，不再是原图。** 以前每张图片卡都直接指向完整文件（`/asset/output_file`），一屏 7×4 就是几十 MB、上亿像素的解码 —— 这才是"面板先出来、图片慢慢刷"的真因。`/asset/thumb` 现在也管**图片**：`ensure_image_thumb` 按 `thumb_width`（默认 480px）压成 JPEG 落缓存目录，键是**路径 + 大小 + mtime + 宽度**，同一时刻最多生成 3 张。只有打开预览或下载时才取原图。实测 1200×900 的噪声 PNG：**3.1 MB → 55 KB**。
- **Archive entries show their existing `thumb.jpg`.** Archiving has always written a 480px JPEG next to each entry, but the archive grid ignored it and loaded the original. The image branch now prefers `r.thumb` when it exists — zero new files, immediate win.
  **归档条目直接用已有的 `thumb.jpg`。** 归档时一直都会在旁边写一张 480px JPEG，但归档网格没用它，还是拉原图。图片分支现在优先用 `r.thumb` —— 不新增任何文件，立刻见效。
- **The archive index is cached by a content signature.** `_archive_index` re-read every `info.json` in the archive on **every folder click and every poll**, because `list_output` asks it "does this file have a backup?". It is now cached and rebuilt only when `archive_sig` (date-directory names + mtimes + run-directory names, no file reads) changes. In-place `info.json` rewrites don't move a directory mtime, so `_rewrite_archive_source` invalidates explicitly, and a 30-second maximum age covers anything that slips through.
  **归档索引按内容指纹缓存。** `_archive_index` 以前在**每次点文件夹、每轮轮询**时把归档库里所有 `info.json` 重读一遍（因为 `list_output` 要问"这个文件有没有备份"）。现在有缓存，只有 `archive_sig`（日期目录名 + mtime + 运行目录名，不读文件内容）变了才重建。原地改 `info.json` 不动目录 mtime，所以 `_rewrite_archive_source` 显式失效；再加 30 秒最长有效期兜住漏网的情形。

### Changed · 变更

- **Polling: 8 s → 15 s, and none at all when nobody is looking.** The refresh timer used to fire no matter what, and each round re-pulled the whole list *and* the whole folder tree. `pollRefresh` now returns immediately when the panel is closed or the tab is hidden, and the interval is 15 s. Manual refresh is unaffected.
  **轮询 8 秒 → 15 秒，没人看时干脆不轮询。** 以前定时器无论如何都会响，每一轮都要重拉整张表**和**整棵文件夹树。现在面板关着或标签在后台时 `pollRefresh` 直接返回，间隔改为 15 秒。手动刷新不受影响。
- **The background scanner skips the walk when nothing changed.** `scan_all` runs every 10 s and walked the entire output tree each time, competing with the reads the UI needed. It now compares a cheap signature (output root + directories down to depth 2) first; unchanged → no walk at all. Every **30th** round forces a full scan (`force=True` on the manual 「扫描」 button too).
  **后台扫描在"没变"时整棵跳过。** `scan_all` 每 10 秒跑一次，每次都走完整个 output 树，跟界面要用的读抢 IO。现在先比一个便宜的指纹（output 根 + 深度≤2 的目录）；没变就完全不走。每 **30** 轮强制全扫一次（手动「扫描」按钮也走 `force=True`）。

### Notes · 说明

- **Known boundary: changes deeper than level 2 wait for the periodic full scan.** A file added inside `a/b/c` does not change any directory that the shallow signature watches, so it is picked up by the forced full scan instead — within 30 rounds, i.e. ~5 minutes at the default `interval_sec = 10`. New files at depth 0–2 (the normal ComfyUI layout) are still detected on the very next round. Pushing the depth further costs more `scandir` per round, which is exactly what this change is trying to avoid.
  **已知边界：深于第 2 层的改动要等定期全扫。** 在 `a/b/c` 里新增文件不会改动浅层指纹盯着的任何目录，所以它靠强制全扫兜 —— 30 轮之内，默认 `interval_sec = 10` 时约 5 分钟。深度 0–2（ComfyUI 的常规布局）仍是下一轮就发现。把深度再加只会让每轮更多 `scandir`，正是这次要避免的。
- **`folder_tree` was deliberately left uncached.** On Windows `os.scandir` already returns sizes and timestamps with the directory listing, so the tree walk costs almost nothing extra; caching it would add staleness to the per-folder `opened` markers for no measurable gain. Its cost is handled by polling less often instead.
  **`folder_tree` 故意没加缓存。** Windows 上 `os.scandir` 本身就带出大小和时间戳，树遍历的额外开销很小；给它加缓存只会让每个文件夹的 `opened` 标记变陈旧，收益却量不出来。它的开销改用"少轮询"来解决。
- **First visit to each image pays the generation cost.** Roughly 30–60 ms for a 2K PNG, in a thread, at most 3 at a time. It lands in the cache directory (`<user>/asset_manager_thumbs`) and is not generated again unless the file changes. If Pillow is unavailable, generation fails cleanly and the frontend falls back to the original image once.
  **每张图第一次要付生成成本。** 2K PNG 约 30–60 ms，在线程里跑，最多同时 3 张。生成物落在缓存目录（`<user>/asset_manager_thumbs`），文件不变就不再生成。没有 Pillow 时生成干净失败，前端回退原图（只回退一次）。
- **Animated GIFs keep loading the original.** A thumbnail would freeze them to the first frame, so `.gif` bypasses the thumbnail path.
  **动图 GIF 仍然拉原图。** 缩略图会把它冻成第一帧，所以 `.gif` 不走缩略图这条路。

## [1.3.14] - 2026-12-07

### Added · 新增

- **Downloads keep the output folder structure by default.** Files used to be flattened into one directory — `项目A/子目录/b.png` arrived as `110358_ComfyUI_00016_b.png` in the root — which lost the layout you built in the folder view and made big batches unreadable. There is now a **「下载布局」** three-way setting: **按输出目录结构** (new default — recreates `项目A/子目录/b.png` under the save folder *and* inside the ZIP), **全部平铺** (the old behaviour, still there), **每张图一个文件夹** (the old checkbox). It replaces the 「下载保留每张图的文件夹」 checkbox, which was a boolean and could not express the new middle option.<br>
  **下载默认保留输出目录结构。** 以前所有文件都被摊平到一个目录 —— `项目A/子目录/b.png` 到手变成根目录里的 `110358_ComfyUI_00016_b.png`，你在文件夹视图里建的层级全丢，批量下载时更是一堆看不出关系的名字。现在设置里多出 **「下载布局」** 三选一：**按输出目录结构**（新默认，保存目录里和 ZIP 内都还原 `项目A/子目录/b.png`）、**全部平铺**（旧行为，保留）、**每张图一个文件夹**（就是原来那个勾选框）。它取代了「下载保留每张图的文件夹」勾选框 —— 布尔值表达不了这个新的中间档。
- **The last download is shown at the bottom of the left panel.** A fixed line under the folder tree reads `上次下载：12 个文件 → ComfyUI_dl（12-07 15:42）`. It is written **only when a download actually finishes** — switching folders, switching views or reopening the panel never touches it, and it survives a page reload (localStorage `am_last_dl`).<br>
  **左栏底部显示上一次下载。** 文件夹树下方固定一行 `上次下载：12 个文件 → ComfyUI_dl（12-07 15:42）`。**只有真的完成一次下载才写** —— 切文件夹、切视图、重开面板都不动它，刷新页面也还在（存 localStorage `am_last_dl`）。

### Changed · 变更

- **The left column is now a flex column: scrollable tree on top, fixed download record at the bottom.** `.asm-fside` used to own `overflow:auto`, so anything appended scrolled away with the tree. The scroll container moved to an inner `.asm-fscroll` and the record sits below it, pinned. The scroll-position memory (`fSideScroll`) follows the scroll container, so restoring the tree position still works.<br>
  **左栏改成上下两段：上面树可滚动，下面下载记录固定。** 原先 `.asm-fside` 自己就是滚动容器，往里加任何东西都会跟着树滚走。滚动容器下移到内层 `.asm-fscroll`，记录钉在它下面。滚动位置记忆（`fSideScroll`）跟着滚动容器走，所以"记住树滚到哪"照旧有效。

### Notes · 说明

- **Writing a nested structure into a chosen folder works now.** `saveBlobToLocal` only ever created **one** level (`getDirectoryHandle(subdir)`); a tree layout needs `项目A/子目录`, so it now walks the path segment by segment. If a level cannot be created it falls back to the save root rather than throwing — a file in the wrong folder beats a lost file.<br>
  **向授权目录写多级结构现在才真正可行。** `saveBlobToLocal` 以前只会建**一级**目录（`getDirectoryHandle(subdir)`）；树形布局要的是 `项目A/子目录`，所以改成按段逐级创建。某一级建不出来就退回根目录而不是抛错 —— 文件放错位置总比丢了强。
- **The absolute path cannot be shown, only the folder name.** Browsers deliberately hide the full path of a folder picked through the file-system picker; when nothing is picked the files go to the browser's default download folder. So the record shows the folder **name** plus the file count and time, nothing more.<br>
  **绝对路径显示不了，只能显示目录名。** 浏览器刻意不把用户所选目录的完整路径暴露给网页；没选过目录时文件走浏览器默认下载目录。所以这行只给**目录名** + 文件数 + 时间，别的一概没有。
- **Backup entries without `source_rel` fall back to flat naming.** Entries archived before the source path was recorded cannot be placed back into a folder tree, so they keep the old `条目名_文件名` name (and the download result says nothing is lost — only the folder hint is).<br>
  **没有 `source_rel` 的老备份条目退回平铺命名。** 早期归档没记源路径的条目无法放回目录树，仍用旧的 `条目名_文件名`；文件不会少，只是缺了目录线索。

## [1.3.13] - 2026-12-02

### Changed · 变更

- **The panel is narrower: `88vw` → `80vw` (cap `1800px` → `1600px`), which drops the grid from 8 columns to 7.** v1.3.12 gave the panel the whole screen, and on the user's 1920×1080 logical desktop that came out as 1690px wide — the grid's `repeat(auto-fill, minmax(190px, 1fr))` then packed **8** columns, so the panel covered more canvas than it was worth ("感觉宽了，挡多了"). At 80vw (1536px) the same grid resolves to **7** columns, and each card actually gets *bigger* (≈195px → ≈205px) because the leftover width is spread over fewer of them.<br>
  **面板收窄：`88vw` → `80vw`（上限 `1800px` → `1600px`），网格从 8 列掉到 7 列。** v1.3.12 让面板把屏幕占满，在用户 1920×1080 逻辑桌面上就是 1690px 宽，网格的 `repeat(auto-fill, minmax(190px, 1fr))` 于是排成 **8** 列，挡住的画布比带来的收益还多（用户原话「感觉宽了，挡多了」）。80vw（1536px）下同一套网格正好排 **7** 列，而且每张卡片反而更大（≈195px → ≈205px）—— 因为余量分给了更少的卡片。
- **Why 80% and not "however narrow":** the column count is a step function of width. With `W = panel − 28px padding − 15px scrollbar` and `columns = floor((W + 12) / 202)`, 7 columns need `W ≥ 1402px`, i.e. **panel ≥ 1445px = 75.3%** of the 1920px viewport — below that it drops to 6. The upper side needs no guarding any more: the `1600px` cap kicks in at 83.3%, so going wider than that buys no extra width and the 8th column can't reappear. 80% therefore sits 4.7 percentage points (95px of usable width) above the only remaining cliff.<br>
  **为什么是 80% 而不是"越窄越好"：** 列数是宽度的阶梯函数。按 `W = 面板宽 − 28px 左右内边距 − 15px 滚动条`、`列数 = floor((W + 12) / 202)` 算，7 列要求 `W ≥ 1402px`，也就是面板 **≥ 1445px = 屏宽的 75.3%**，再窄就掉 6 列。上侧现在不需要再防：`1600px` 上限在 83.3% 就接管，比它更宽也不会多出宽度，第 8 列冒不回来。所以 80% 离唯一剩下的那道悬崖还有 4.7 个百分点（可用宽 95px）。
- **The toolbar still fits on one row.** Narrowing the panel takes the row's usable width from ≈1661px to **≈1508px** while the always-visible controls need ≈1304px, so ≈204px of headroom is left (it was ≈357px). Nothing wraps; the elastic search box simply ends up ~150px narrower. Height is untouched at `94vh`.<br>
  **工具栏仍然只占一行。** 收窄后面板这一行的可用宽度从约 1661px 变成 **约 1508px**，常显控件约 1304px，余量约 **204px**（原来 357px）—— 不会换行，只是弹性搜索框窄了约 150px。高度仍是 `94vh`，没动。

## [1.3.12] - 2026-12-01

### Changed · 变更

- **The panel now uses the screen instead of shrinking away from it.** The overlay hugs the bottom edge (`align-items:flex-end`) and the panel is `88vw × 94vh` (`max-width:1800px`, top corners rounded only), so it reads as a full workspace sheet rather than a floating box. On the user's 3840×2160 @200% screen (1920×1080 logical) the panel goes from `1204×994` to `1690×1015`, and the area **above** the toolbar shrinks to the 6% strip that is left over. Old: `94vw × 92vh`, `max-width:1600px`, centred, all four corners rounded.<br>
  **面板改成"贴底铺开"，不再往里缩。** 遮罩改为底部对齐（`align-items:flex-end`），面板 `88vw × 94vh`（`max-width:1800px`，只圆上面两角）—— 观感是铺开的工作区，而不是浮在中间的方框。在用户的 3840×2160 @200% 屏（逻辑 1920×1080）上，面板由 `1204×994` 变成 `1690×1015`，工具栏上方只剩 6% 的屏幕边。旧值：`94vw × 92vh`、`max-width:1600px`、居中、四角圆角。
- **Two rows at the top collapsed into one, and the bottom row is gone entirely.** The title row used to be a separate `.asm-header` (title + version + ✕, 42px) stacked on top of the toolbar (buttons, 42px), with a third row at the bottom reserved for status text. The title is now the first item *inside* the toolbar, and the status line became a floating toast (`position:absolute`, 2.5 s fade, `pointer-events:none`) that reserves no height. Net effect: **one** row at the top, **zero** rows at the bottom, and the freed height goes to the media area. The toolbar is `flex-wrap:nowrap` with an elastic search box (`flex:1 1 150px; min-width:92px`) so nothing wraps — at 1920 logical width the always-visible controls take ≈1304px inside a ≈1661px row, leaving ≈357px of headroom.<br>
  **顶部两行并成一行，底部那行直接取消。** 以前是独立的 `.asm-header`（标题 + 版本号 + ✕，42px）压在工具栏（按钮，42px）之上，底部还留了一行状态文字。现在标题是工具栏里的第一项，状态文字改成浮动 toast（`position:absolute`、2.5 秒淡出、`pointer-events:none`），**不占任何高度**。结果：顶部**一行**、底部**零行**，省下的高度全给看图区。工具栏 `flex-wrap:nowrap` + 弹性搜索框（`flex:1 1 150px; min-width:92px`）保证不换行 —— 1920 逻辑宽下常显控件约 1304px，行内可用约 1661px，余量约 357px。
- **Icons and the version number are gone from the top.** The emoji in front of every button label (`🗂 ⬇ 🔍 🗑 ⬇ ⬇` …) was eating real width and pushing the toolbar toward a second line, so the labels are now plain text (`多选` / `删除选中` / `下载` / `下载选中` / `下载确认` / `扫描` / `设置`). The version that used to sit next to the panel title moved to the **bottom of the settings panel** ("当前版本: v1.3.12"), where it still does its job — after a `git pull` + hard refresh you can tell whether the browser picked up the new build — without costing the main panel a row.<br>
  **顶部的图标和版本号都去掉了。** 每个按钮前的 emoji（`🗂 ⬇ 🔍 🗑 ⬇ ⬇` …）实实在在吃宽度、把工具栏往第二行挤，现在标签一律纯文字（`多选` / `删除选中` / `下载` / `下载选中` / `下载确认` / `扫描` / `设置`）。原先跟在标题旁的版本号移到**设置面板底部**（「当前版本: v1.3.12」）—— `git pull` + 硬刷新后照样能确认浏览器有没有加载新版本，但不再占主面板的行。
- **「⚙ 资产设置」 renamed to 「设置」 and moved to the far right.** It now sits just left of the ✕ (after the `更多 ▾` menu), i.e. the right edge of the row is: `更多 ▾` → `设置` → `✕`.<br>
  **「⚙ 资产设置」改名为「设置」，挪到最右侧。** 现在就在 ✕ 左边（`更多 ▾` 之后），行的最右边依次是 `更多 ▾` → `设置` → `✕`。
- **Single-item preview: the data and the buttons moved from the bottom to a right-hand column.** The preview dialog used to stack everything vertically — media on top, then file info, then the prompt box, then the button row — which left the image with very little height, especially the single-image preview (where the prompt box competed with it). It is now a horizontal split: media on the left (the `←` / `→` arrows and the `n / total` pager still float on top of it) and a **340px right column** holding the params block, the prompt textarea (elastic, so it absorbs leftover height) and the action buttons. Media height went from ≈707px to ≈943px at 94vh; `video{max-height:55vh}` was deleted because it capped the *left* column for no reason. The horizontal layout is scoped to `.pn.split`, used only by the two preview dialogs — settings / browse / audit / trash / cleanup keep the vertical `.pn` shape they were designed for.<br>
  **单图预览：数据和按钮从底部挪到右侧一栏。** 预览弹窗原先一路竖排 —— 媒体在上、文件信息、提示词框、按钮行 —— 留给图的高度很少，单图预览尤其明显（提示词框在跟图抢高度）。现在是左右分栏：左边媒体（`←` / `→` 箭头与 `n / 总数` 翻页器仍浮在它上面），右边一栏 **340px** 放参数块、提示词输入框（弹性，吃掉剩余高度）和操作按钮。94vh 下媒体高度由约 707px 变成约 943px；顺带删掉 `video{max-height:55vh}`（它没道理地去限高左栏）。横向布局只作用于 `.pn.split`，仅两个预览弹窗使用 —— 设置/目录点选/体检/回收站/清理仍保持原来竖排的 `.pn`。
- **Toolbar buttons split by frequency, and the 排序 label is gone.** `下载` / `扫描` stay inline (daily use); `体检` / `回收站` / `修复` / `清理旧产物` fold into a 「更多 ▾」 dropdown that closes on an outside click or `Esc` and disappears together with the backup library. The word 「排序」 in front of the sort dropdown is removed — the dropdown's own options are self-explanatory.<br>
  **工具栏按钮按频率分层，「排序」二字去掉。** `下载` / `扫描` 留在外面（日常操作）；`体检` / `回收站` / `修复` / `清理旧产物` 收进「更多 ▾」下拉（点空白处或 `Esc` 关闭，备份库隐藏时整个一起消失）。排序下拉前的「排序」二字删掉 —— 下拉项本身已经说得清楚。

### Notes · 说明

- No backend, config or on-disk format change in this release; `assets_core.py` and every route are untouched, and old `config.json` files keep working as-is. Purely a layout release for `web/js/asset-manager.js`.<br>
  本次没有改后端、配置或磁盘格式；`assets_core.py` 与所有路由一行没动，老 `config.json` 照常可用。纯粹是 `web/js/asset-manager.js` 的布局改动。

## [1.3.11] - 2026-11-25

### Fixed · 修复

- **Deleting from a single-file preview did nothing after the first click.** In the folder-view preview (and, since v1.3.8, in the grid/calendar preview when the backup library is hidden), the delete button called a helper that referenced the preview's local paging list from the outer scope. The file was removed on disk, but the preview then threw `ReferenceError: list is not defined` — so it never advanced to the next item and never refreshed; clicking delete again hit a file that no longer existed and silently failed. The helper now takes a completion callback from the preview, which removes the item from its own list and shows the next one (or closes the preview when the list is empty).<br>
  **单文件预览里删除按钮第一次之后就没反应。** 文件夹视图预览（以及 v1.3.8 起隐藏备份库时的网格/日历预览）的删除按钮调用了一个辅助函数，而它引用了预览内部的翻页列表等局部变量（跨作用域）。文件其实已在磁盘上被删掉，但预览随后抛出 `ReferenceError: list is not defined` —— 既不切到下一张也不刷新；再点删除时文件已不存在，静默失败。现在该辅助函数接收预览传入的完成回调，由预览自己把条目从列表中移除并显示下一张（列表空了则关闭预览）。

## [1.3.10] - 2026-11-21

### Added · 新增

- **Audio is now a first-class asset type.** Files from minimax / yue / stable-audio-3 and friends (`.flac .mp3 .wav .ogg .opus .m4a .aac .aiff .aif`) used to fall into `kind == "other"`, which meant never archived and filtered out of every view — you could generate audio and see nothing at all. `AUDIO_EXT` now joins `ALL_EXT`, so archiving, the residual counter, the folder view and the folder-download manifest all pick audio up; `kind` gains a third value `"audio"`; the grid/calendar get a 「音频」 filter button and a 「音」 count tag, and cards preview, download and delete like any other asset.<br>
  **音频升为第一类资产。** minimax / yue / stable-audio-3 这类节点产出的 `.flac .mp3 .wav .ogg .opus .m4a .aac .aiff .aif` 原先一律归到 `kind == "other"` —— 既不归档，又被所有视图过滤掉，等于"生成了却什么都看不到"。现在 `AUDIO_EXT` 并入 `ALL_EXT`，归档、残留统计、文件夹视图、下载文件夹清单全部带上音频；`kind` 增加第三个值 `"audio"`；网格/日历多出「音频」筛选按钮与「音」计数标签，卡片照常预览、下载、删除。
- **Audio covers are waveforms, not identical icons.** Audio has no frame to extract, so the cover is rendered by `ffmpeg showwavespic` into `thumb.jpg` (archive time) or into the poster cache (`/asset/thumb`, on demand). With no ffmpeg the cover is left empty and the card falls back to a ♪ tile — no broken images, and you can still tell clips apart at a glance.<br>
  **音频封面是波形图，不是统一的图标。** 音频没有画面帧可抽，封面改由 `ffmpeg showwavespic` 画成波形图：归档时落 `thumb.jpg`，不勾选备份时由 `/asset/thumb` 按需生成并进封面缓存。没有 ffmpeg 就留空、卡片退回 ♪ 图标块 —— 不会出现破图，一眼也还能分辨。

### Changed · 变更

- **Preview autoplays and loops; no second click needed.** Opening an audio or video item starts playing and keeps looping until you hit the native pause button or leave the preview. Video tries unmuted first and falls back to muted autoplay if the browser's autoplay policy refuses (so the picture still moves); audio is left to the user in that case, since a silently playing waveform is meaningless. Switching pages or closing now explicitly pauses and detaches the previous media — a detached media element keeps playing in Chrome, which with looping would stack sound.<br>
  **预览点开即自动循环播放，不用再点一下。** 打开音频/视频条目就开始播并一直循环，直到按原生暂停键或退出预览。视频先尝试有声播放，被浏览器的自动播放策略拒绝时退回静音自动播放（画面照样在动）；音频此时留给用户自己点（静音播波形没有意义）。切换上一张/下一张或关闭预览现在会显式暂停并卸载上一段媒体 —— 媒体元素脱离 DOM 后 Chrome 仍会继续播，加了循环就会叠音。
- **Unplayable audio containers stay visible, unlike `.mkv`.** A `.aiff` can still be drawn as a waveform and downloaded, so hiding it (the `.mkv` treatment) would only be more confusing; the preview shows "浏览器无法播放该音频，可用「下载文件」保存后用本地播放器打开" instead.<br>
  **放不出来的音频容器仍然可见（与 `.mkv` 刻意不同）。** `.aiff` 照样能画波形、能下载，按 `.mkv` 的做法藏起来只会更困惑；预览里改为提示「浏览器无法播放该音频」。

### Known limitation · 已知限制

- Audio nodes generally do not embed prompt metadata the way PNG does, so a backed-up audio entry usually has empty `positive` / `negative` and the card shows "(未检测到提示词)". Filename, time, size and the waveform are still there; recovering the prompt from the ComfyUI execution context is a separate follow-up, deliberately not bundled here.<br>
  音频节点一般不像 PNG 那样内嵌提示词元数据，所以备份条目的 `positive` / `negative` 通常是空的，卡片会显示「(未检测到提示词)」。文件名、时间、大小、波形仍然齐全；"从 ComfyUI 执行上下文取提示词"作为后续单独一项，这次刻意不塞进来。

## [1.3.9] - 2026-11-20

### Changed · 变更

- **The visibility switch no longer touches collection; it is now just "show the backup directory".** v1.3.8 coupled the two ("switch off = stop archiving"), which the user rejected: the point of the directory is that it *is* a backup. Now off = the backup library is invisible and read-only (scan / audit / trash / repair / cleanup / download / delete all refused), while the background backup keeps running; the grid and calendar list the output directory in that mode. On = the full backup library. Internal identifiers (`show_archive`, `archive_dir`, the `/asset/*` routes, `info.json` fields) are unchanged, so existing configs and data keep working.<br>
  **显示开关不再管采集，它的职责就一条：要不要看见备份目录。** v1.3.8 把两者绑在一起（关＝停止归档），被用户否掉 —— 那个目录的意义就是"备份"。现在：关＝备份库不可见、不可操作（扫描/体检/回收站/修复/清理/下载/删除一律拒绝），后台备份照常跑，网格/日历此时列输出目录；开＝完整备份库。内部标识（`show_archive`、`archive_dir`、`/asset/*` 路由、`info.json` 字段）一个没动，老配置与老数据继续可用。
- **UI wording「归档」→「备份」throughout the panel.** The settings row, the two checkboxes, the status badges (已备份/未备份/备份失效), the calendar title, the empty states, the delete confirmations, the trash item type (备份条目) and the error hints (非法的备份路径 / 未找到该备份条目) now all say 备份; English strings follow (Backup directory / Auto-backup / Backed up …). The obsolete 「归档」L10N keys are removed, and the "no dropped translations" checks now resolve a renamed key through its successor, so a rename can't silently lose a translation.<br>
  **面板里的「归档」统一改称「备份」**：设置项、两个复选项、状态角标（已备份/未备份/备份失效）、日历标题、空态、删除确认、回收站条目类型（备份条目）以及错误提示（非法的备份路径 / 未找到该备份条目）全部换成「备份」，英文同步（Backup directory / Auto-backup / Backed up …）。停用的旧「归档」L10N 键已删除；"翻译不许被删"的断言改成按"改名继任键"核对，改名不会静默丢翻译。

### Fixed · 修复

- **Same file archived twice no longer piles up a second copy.** Re-archiving a changed source now **overwrites that entry in place** (media + info.json + prompt.txt + thumb) instead of creating `run_id_2` and retiring the old one into `_trash` (v1.3.4). Probe before/after: rewrite 1× = 2 sets → now 1 set; rewrite 2× = 3 sets → now 1 set. Overwriting requires the same `source_abs` fingerprint, so a same-named file from a different output directory can never swallow the previous backup.<br>
  **同一个文件被归档两次不再多出一套。** 源文件变了再归档时，现在**原地覆盖**那条条目（媒体 + info.json + prompt.txt + 缩略图），不再新建 `run_id_2`、也不再把旧条目塞进回收站（v1.3.4 的老做法）。探针前后对比：重写 1 次 2 套 → 现在 1 套；重写 2 次 3 套 → 现在 1 套。覆盖要求 `source_abs` 指纹一致，所以"切了输出目录但文件名相同"的文件绝不会把上一份备份吞掉。
- `_retire_old_runs` is kept for rollback / external scripts but is no longer called by `scan_all` (its side effect was exactly the extra on-disk copy users complained about).<br>
  `_retire_old_runs` 保留供回滚与外部脚本使用，但 `scan_all` 不再调用它（它的副作用正是用户抱怨的"磁盘上多一套"）。

## [1.3.8] - 2026-11-20

### Fixed · 修复

- **Turning the archive switch off now really stops the copies — one generation, one file.** Root cause of "one generation, two extra identical sets": the switch only governed UI visibility (v1.3.7), so archiving kept running, and every re-archived source is retired into `_trash` (v1.3.4) instead of being deleted — a video node that writes a file and then remuxes it produced one live entry plus one trash entry per generation (probe: no rewrite = 1 set, rewritten once = 2 sets, rewritten twice = 3). Both archive triggers are now gated on the switch: the background watcher and `POST /asset/scan`. Off ⇒ nothing is copied, so the output directory keeps exactly one file.<br>
  **不勾选就真的不复制了 —— 一次生成只留一套。**「一次生成却多出 2 套相同文件」的根因：v1.3.7 的开关只管界面可见性，后台归档照跑；而 v1.3.4 起同源重归档会把旧条目移进回收站（不是删除），所以视频节点"写完再 remux"就会一次生成留下「1 套可见 + 1 套回收站」（实测探针：不重写 = 1 套、重写 1 次 = 2 套、重写 2 次 = 3 套）。现在两个归档入口（后台线程与 `POST /asset/scan`）都听开关：关 ⇒ 一个字节都不复制，输出目录里就那一套。
- **Grid and calendar work with the switch off.** They used to show an "archive hidden" empty state because `/asset/list` returned nothing while the folder view still listed the output directory — a jarring inconsistency. With the switch off they now list the output directory's images/videos directly (grouped by file date, same media-only filtering), and preview / download / delete all work through the output routes.<br>
  **开关关着，网格和日历也能用了。** 以前关掉后 `/asset/list` 返回空，网格/日历只剩「归档库已隐藏」空态，而文件夹视图照样能看到文件 —— 观感割裂。现在关着时网格/日历直接列输出目录里的图片/视频（按文件日期分日、同样只列媒体），预览/下载/删除全部走输出目录接口。
- **The scan button no longer lies.** `status_summary` was called as `(output_dir, archive_dir, …)` while its signature is `(archive_dir, output_dir, …)`, so a manual scan actually scanned the archive directory and always reported "0 new"; archiving only ever happened through the background thread, which hid the bug.<br>
  **「扫描」按钮不再说谎。** 调用 `status_summary` 时实参顺序写反了（签名是 `(archive_dir, output_dir, …)`，实参传的是输出在前），手动扫描其实在扫归档库，所以永远报「新增 0」；归档只靠后台线程，缺陷一直被掩盖。

## [1.3.7] - 2026-11-20

### Added · 新增

- **A switch to hide the whole archive library.** Asset settings now has a 「显示归档库目录」 (show the archive library directory) toggle, off by default. When off, the grid and calendar views show a "archive hidden" empty state instead of the archived entries, and every archive operation — preview-delete, download, audit, trash, repair, cleanup, backup, plus the archive-side file/workflow/thumb endpoints — is refused; the folder view is unaffected. Toggling it on restores all v1.3.6 behavior. Backend auto-archiving keeps running regardless: the switch governs UI visibility and operations only, never the collection pipeline.<br>
  **一个开关整体隐藏归档库。** 资产设置新增「显示归档库目录」开关，默认关闭。关闭时，网格/日历视图显示「归档库已隐藏」空态而非归档条目，归档库的全部操作（预览删除、下载、体检、回收站、修复、清理旧产物、备份，以及归档侧的取文件/取工作流/取封面接口）一律拒绝；文件夹视图不受影响。打开开关即恢复 v1.3.6 的全部功能。后台自动归档照常运行：开关只管 UI 可见与操作，不碰采集链路。

## [1.3.6] - 2026-11-19

### Fixed · 修复

- **Videos finally show a picture in every view.** Root cause: `ffmpeg` was configured as an empty string by default, and `resolve_exe("")` returned `None` — so no video thumbnail (and no video metadata) was ever produced. The archived views then fell back to `<img src="clip.mp4">` (broken image) and the folder view to `<video preload="metadata">` (never paints a frame), i.e. a black or blank card for every video. `ffmpeg` is now auto-detected (configured path → `PATH` → the `imageio-ffmpeg` bundle), and a new on-demand poster endpoint (`GET /asset/thumb?src=arch|out&p=…`) extracts the first frame for **any** video, archives or not, caching it by path+size+mtime. If the server cannot produce one, the browser grabs the frame with `<video>`+canvas, so a card always has a picture.<br>
  **视频在所有视图里终于有画面了。** 根因：`ffmpeg` 默认配置为空串，而 `resolve_exe("")` 直接返回 `None` —— 视频缩略图（以及视频元数据）从来就没生成过。归档视图退化成 `<img src="clip.mp4">`（破图），文件夹视图退化成 `<video preload="metadata">`（永远不出帧），所以每条视频都是黑块/空白卡片。现在 `ffmpeg` 自动探测（配置路径 → `PATH` → `imageio-ffmpeg` 自带包），并新增按需封面接口 `GET /asset/thumb?src=arch|out&p=…`：**任何**视频（无论是否已归档）都能抽首帧，按「路径+大小+mtime」落盘缓存；服务端生成不了时浏览器用 `<video>`+canvas 截帧兜底，卡片一定有画面。

### Added · 新增

- **Folder view recovers instead of going blank.** If the remembered folder no longer exists (renamed, deleted, or the output directory was changed), the view now falls back to the root and says so; an empty folder also prints its real absolute path, so a mis-configured output directory is visible at a glance.<br>
  **文件夹视图不再空白。** 记忆的目录若已不存在（改名/删除/换了输出目录），自动回到根目录并提示；空目录会显示真实绝对路径，输出目录配错一眼可见。
- **Hover a video card to preview it in place.** After 450 ms the card plays the video muted and looped; moving away or opening the preview stops it immediately. Finding the right clip no longer requires opening them one by one and remembering index numbers.<br>
  **悬停卡片原地试播。** 悬停 450ms 后卡片静音循环播放；移开或打开预览立刻停止。找视频不用再一个一个点开、靠记序号和位置。
- **Existing videos are covered too.** Posters are generated lazily on first view, so the videos already in your library (archived before this fix, without `thumb.jpg`) get their preview as you scroll — no re-archive needed.<br>
  **存量视频同样生效。** 封面在第一次看到时按需生成，本修复之前归档、没有 `thumb.jpg` 的老视频滚动到时就会补上，不需要重新归档。

## [1.3.5] - 2026-11-19

### Changed · 改动

- **All views now show images and videos only.** Non-media files (`.json` / `.txt` / `.py` / `.exe` / …) no longer take a slot in the folder view grid, the folder download manifest or any list — they stay on disk untouched, but are no longer treated as browsable assets. The archive (grid/calendar) already only carried media; now the whole UI is consistent with that.<br>
  **所有视图现在只显示图片和视频。** 非媒体文件（`.json` / `.txt` / `.py` / `.exe` …）不再占位——文件夹视图网格、整文件夹下载清单和任何列表里都不再出现；文件本体留在磁盘上原样不动，但不再被当作可浏览资产。归档（网格/日历）原本就只收媒体，现在整个界面与之一致。

### Added · 新增

- **No blank frames when opening a preview.** Both previews now paint the already-cached thumbnail (scaled, not stretched) plus a small "loading" chip first, then swap in the real image or video seamlessly — the chip drops the moment the media is ready, and stays visible if it fails, so you never see an empty frame.<br>
  **打开预览不再出现白屏。** 两个预览先铺已缓存的缩略图（等比缩放、不拉伸）与"加载中"角标，原图/原视频就绪后无缝替换；角标在媒体就绪时自动消失，加载失败则保留，不再出现整块空白。
- **Videos start faster.** When you open a preview, the video next to it is warmed by fetching just its first 64 KB (a `Range` request) in the background, so playback doesn't start from a cold connection; the request is cancelled the moment you close the preview.<br>
  **视频起播更快。** 打开预览时，相邻视频会通过后台只取前 64KB（`Range` 请求）预热，播放不再从冷连接开始；关闭预览时该请求立即中止。
- **Polling no longer interrupts your scroll.** The 8-second refresh now swaps data without rebuilding the whole grid — it keeps your scroll position, loaded images and multi-select intact, and only re-renders when you change views yourself.<br>
  **轮询不再打断滚动。** 8 秒自动刷新只换数据、不再整格重建 DOM，滚动位置、已加载图片和多选状态全部保留；整格重绘只发生在你自己切换视图时。
- **Opening a preview prefetches the batch.** On opening the grid preview, the next few images (up to 6, images only) are prefetched in the background so clicking around them is instant; already-fetched ones are not re-requested.<br>
  **打开预览即预取一批。** 打开网格预览时，后台会预取接下来最多 6 张图片（只图片、不含视频），之后点击这些卡片即可秒显；已预取的不会重复请求。

## [1.3.4] - 2026-11-11

### Fixed · 修复

- **One generation now leaves exactly one archive entry per video.** Real-world report: a video node writes the mp4 once, then post-processing rewrites the same file; the six-second write-stability window only guards *within* a single scan, so the pre-rewrite version got archived first and the finished one second — two grid/calendar entries for one file, the first one unplayable (and downloaded copies too). After a successful re-archive, the scanner now **retires the older same-source entries into the trash** (restorable, keeping `info.json`), so the library keeps only the newest, playable version. Different sources are untouched, and nothing is deleted without going through the trash.<br>
  **一次生成现在只留一条归档。** 真机反馈：视频节点先写一版 mp4、后处理又重写同一文件——6 秒写入稳定窗只守单次扫描之内的变化，两次扫描之间完成的重写会先后归档两条，先归档的是写一半的版本（无法预览、下载也无法播放）。现在重新归档成功后，扫描器会把**同源的旧条目移入回收站**（保留 `info.json`、可恢复），库里同源只留最新可播放版本；不同来源互不影响，一切旧数据都经回收站可找回。

## [1.3.3] - 2026-11-11

### Added · 新增

- **The panel remembers where you were.** Current view, image/video filter, folder-view path and the scroll positions of both panels are saved locally and restored the next time you open the panel (corrupt state silently falls back to defaults).<br>
  **面板记住你的位置。** 当前视图、图片/视频筛选、文件夹视图所在目录与两栏滚动位置都会本地保存，下次打开面板自动恢复（损坏的状态静默回退默认）。
- **Cleanup old assets.** A new no-icon `清理旧产物` button asks for a day threshold, then shows a **read-only candidate list** (entries whose generated time is older — with per-item and total disk usage), where you tick what to clean and confirm. Confirmed items move into the trash together with their output source files (restorable, same safety as manual delete). Nothing is deleted without the list + confirm.<br>
  **清理旧产物。** 新增无图标「清理旧产物」按钮：输入天数阈值 → 显示**只读候选清单**（生成时间早于阈值的条目，含单项与合计占用）→ 勾选并确认。确认后所选条目连同 output 源文件一起移入回收站（可恢复，与手动删除同一安全语义）。没有清单+确认绝不删除。

## [1.3.2] - 2026-11-11

### Added · 新增

- **Download progress with cancel.** The `下载文件` button (both previews) now streams the file and shows a live percentage progress bar in the status line, with a `取消` button that aborts mid-transfer ("已取消下载", not an error). Small files without length headers fall back to the old whole-blob path. Backend is unchanged — aiohttp's FileResponse was already streaming with `Content-Length`; progress is computed in the browser from the response stream.<br>
  **下载进度与取消。** 两个预览的「下载文件」按钮现在流式下载并在状态栏显示实时百分比进度条，带「取消」按钮可中途中止（状态栏显示"已取消下载"，不算失败）。无长度头的小文件自动退回整段下载。后端零改动——aiohttp 的 FileResponse 本就是流式带 `Content-Length`，百分比在浏览器侧从响应流计算。

## [1.3.1] - 2026-11-11

### Added · 新增

- **Archive status at a glance + one-click repair.** Folder-view cards show a `未归档` badge for files that have never been archived (archived files show nothing — no noise). The scan button's status line now summarizes: `新增 N 条, 跳过 M 残留, K 条归档失效`. A new no-icon `修复` button runs a safe repair pass: it **relinks** archive entries whose source file was renamed/moved (byte-size match against unclaimed output files, rewriting `source_rel` and migrating the state key), **rebuilds** a missing `info.json` from the media file itself (marked `orphan`/`rebuilt`), and **marks** orphaned entries with an `orphan` flag — **it never deletes anything**.<br>
  **归档状态一眼可见 + 一键修复。** 文件夹视图卡片为从未归档的文件显示 `未归档` 角标（已归档不显示，常态不噪）。扫描按钮的状态栏现在汇总：`新增 N 条, 跳过 M 残留, K 条归档失效`。新增无图标「修复」按钮执行安全修复：**对齐**（源文件被改名/移动后，按字节匹配未占用文件改写 `source_rel` 并迁移状态键）、**重建**（条目缺 `info.json` 时从媒体文件重建并标 `orphan`/`rebuilt`）、**标孤立**（`source_rel` 落空的条目写 `orphan` 标记）——**不删任何文件**。

## [1.3.0] - 2026-11-11

### Added · 新增

- **Trash view — deleting is now reversible.** All three delete paths (grid/calendar preview "delete from disk", folder-view file delete, folder-view folder delete) now move things into a trash folder under the archive library (`_trash/<timestamp>_<n>/`, with a manifest recording original paths) instead of wiping them. A new `回收站` button opens the trash view: every batch shows its time, kind, item count and disk usage, with `恢复` (restore to the original location) and `彻底删除` (permanent delete, confirmed) per batch, plus `清空回收站` for everything (double-confirmed). Deleting an asset still takes both its archive copy and the original output file — but now into the same batch, so restoring puts both back.<br>
  **回收站 —— 删除从此可回滚。** 三条删除路径（网格/日历预览「从硬盘删除」、文件夹视图删文件、删文件夹）统一改为移入归档库下的回收站（`_trash/<时间戳>_<序号>/`，manifest 记录原始路径）。新增「回收站」按钮：每批显示时间/类型/件数/占用，可整批「恢复」（回原位）或「彻底删除」（二次确认），顶部「清空回收站」二次确认全清。删资产仍会同时移走归档副本与 output 原始文件——但进同一批次，恢复时一起回来。
- Deleting no longer claims "cannot be undone": confirmation dialogs now say the items go to the trash and can be restored from there. Legacy callers that omit the archive directory keep the old direct-delete behavior (backwards compatible).<br>
  删除确认框不再说"无法恢复"，改为"移入回收站，可在回收站恢复"。未传归档目录的旧调用保持原直接删除语义（向后兼容）。

## [1.2.9] - 2026-11-11

### Added · 新增

- **Archive audit — a read-only health check for your library.** A new `体检` button in the toolbar scans every archive entry (including ones hidden by earlier releases) and reports four kinds of bookkeeping debt: duplicate `source_rel` groups (with counts, disk usage, oldest/newest), non-previewable entries (media missing / 0-byte / unplayable container), orphaned entries (the source file in output no longer exists), and same-content suspects (same size + identical first 64 KB hash). Each section shows what it found and how much disk it occupies; the dialog has **no delete buttons** — cleanup comes in a later release after you review the list.<br>
  **归档库体检 —— 只读的资产库健康检查。** 工具栏新增「体检」按钮，扫描**全部**归档条目（含此前被隐藏的），分四类报告坏账：重复 `source_rel` 组（份数/占用/最早最新）、不可预览条目（媒体缺失 / 0 字节 / 容器不可播放）、孤儿条目（output 源文件已不存在）、同内容疑似重复（同大小 + 前 64KB 哈希一致）。每节列出发现与占用；弹窗**没有任何删除按钮**——等你过目清单后，清理属后续版本。

## [1.2.8] - 2026-11-11

### Changed · 改动

- **The archive no longer writes a `workflow.json` file per entry.** The workflow is already embedded in every PNG/MP4 (verified on real data: the embedded metadata and the archived `workflow.json` compared key-by-key and matched), so the loose file added nothing — and its filename made pairing awkward. Existing entries keep their `workflow.json` on disk untouched; new entries simply don't get one. Nothing is lost: the full workflow stays inside each entry's `info.json` (`workflow_json`) and the PNG/MP4 itself.<br>
  **归档不再为每个条目写 `workflow.json` 散落文件。** 工作流本就内嵌在每个 PNG/MP4 里（真机对拍：内嵌元数据与归档 `workflow.json` 逐键一致），散落文件没有增量价值、文件名还难以配对。存量条目的 `workflow.json` 原样保留；新条目不再生成。数据不丢：完整工作流仍保存在每条的 `info.json`（`workflow_json` 字段）与 PNG/MP4 本体里。
- **The previews gain a `保存 workflow.json` button.** Grid/calendar and folder previews can now reassemble and download the workflow from the entry's `info.json` on demand, named `<媒体名>.workflow.json` so it always pairs with its asset (disabled for files that were never archived). This is the replacement for the loose file — the UI never offers a raw scattered `workflow.json`, but the workflow is always one click away.<br>
  **两个预览弹窗新增「保存 workflow.json」按钮。** 网格/日历与文件夹视图的预览可随时从归档 `info.json` 重组下载工作流，文件名为 `<媒体名>.workflow.json`、永远和资产配对（未归档的文件该按钮置灰）。这就是散落文件的替代品——界面不再提供散落的 `workflow.json`，但工作流永远一键可取。

## [1.2.7] - 2026-11-11

### Fixed · 修复

- **Half-written files no longer pollute the library.** Partial-download suffixes (`.part` / `.tmp` / `.crdownload` / `.download`) are skipped by the scanner and hidden from every list, the folder tree and folder downloads. 0-byte media files (a generation that died mid-write) are likewise never archived, never listed, not counted in the folder tree and excluded from folder downloads. Once the file exists with real content, the next scan admits it normally.<br>
  **写一半的文件不再污染资产库。** 半成品后缀（`.part` / `.tmp` / `.crdownload` / `.download`）被扫描器跳过、不出现在任何列表/左栏树/文件夹下载里；0 字节媒体文件（写一半崩掉的残留）同样不归档、不显示、不计入树的文件数、不参与下载。等文件有了真实内容，下一次扫描自然入库。
- **Broken archive entries no longer show up as un-previewable cards.** Runs whose media file was deleted from the archive, or whose media copy is 0 bytes, are hidden from the grid and calendar views (the entry stays on disk, untouched).<br>
  **坏掉的归档条目不再以无法预览的卡片出现。** 归档条目的媒体文件已被删除、或媒体副本是 0 字节时，网格/日历不再显示该条目（条目数据保留在盘上，不动）。

### Changed · 改动

- **Files without a preview (📄 "other") no longer open an empty preview dialog.** Clicking one in the folder view shows a status hint instead ("该文件不支持预览，可用「下载文件」保存"), and the folder-view paging sequence (`←` / `→`) now contains only previewable media; the "filter leaves 1 item" paging fallback still ignores the filter but only counts previewable media.<br>
  **无预览能力的文件（📄「其他」类）不再弹出空预览窗。** 在文件夹视图点它只给状态提示（"该文件不支持预览，可用「下载文件」保存"）；文件夹视图预览的翻页序列（`←` / `→`）只含可预览媒体；"筛选后剩 1 项"的翻页回退照旧忽略筛选，但只统计可预览媒体。

## [1.2.6] - 2026-11-11

### Fixed · 修复

- **Animated `.gif` outputs are now previewable.** `.gif` was classified as a video, so it was handed to a `<video>` element — which browsers refuse to play, showing a black box instead of the animation. GIFs are now rendered as images everywhere (cards and previews in all views).<br>
  **`.gif` 产物现在可以预览了。** `.gif` 此前被归为视频，被塞进 `<video>` 元素——浏览器直接拒绝播放，只显示黑框。现在所有视图（卡片与大图预览）都按图片渲染动图。
- **Videos the browser cannot play no longer show up as unplayable black boxes.** Non-browser containers like `.mkv` are now excluded from every list, the folder tree, folder downloads and the grid/calendar views (the files themselves are still archived — just not shown). And if a video still fails to load in the preview (e.g. HEVC), the dialog now shows a clear "the browser cannot play this video" panel with the filename instead of a black screen.<br>
  **浏览器放不出来的视频不再以黑框形式出现。** `.mkv` 这类非浏览器容器已从所有列表、左栏树、整文件夹下载与网格/日历视图中排除（文件本体仍会归档，只是不展示）；若预览里仍有视频加载失败（如 HEVC），弹窗会明确显示"浏览器无法播放该视频"和文件名，而不是黑屏。

### Changed · 改动

- **The preview's `下载 workflow.json` button is now `下载文件`.** It downloads the file itself — the original output file in the folder view, the archived media copy in the grid/calendar views — for videos, images and everything else. (The `workflow.json` file is still kept in the archive on disk; the UI no longer offers a button for it.)<br>
  **预览里的 `下载 workflow.json` 按钮改为 `下载文件`。** 它下载文件本体——文件夹视图里是 output 的原始文件，网格/日历里是归档库中的媒体副本——视频、图片、其他文件都可以。（`workflow.json` 仍保留在归档库磁盘上，只是界面不再提供该按钮。）

## [1.2.5] - 2026-11-07

### Fixed · 修复

- **Preview thumbnails and archive/backup files no longer show up as browsable assets.** Every archive entry carries `thumb.jpg` / `info.json` / `prompt.txt` / `workflow.json`; the folder view used to list those as if they were your images and let you open them. They are now excluded from the folder list, the folder tree, folder downloads and the asset scan.
  **预览用缩略图与归档/备份文件不再作为资产出现。** 每个归档条目都带 `thumb.jpg` / `info.json` / `prompt.txt` / `workflow.json`；文件夹视图以前会把它们当成你的图片列出来、还能点开。现在这些文件已从文件夹列表、左栏树、整文件夹下载与扫描中排除。

- **The archive and backup directories are never browsed or scanned.** If `archive_dir` or `backup_dir` lives inside the output directory, they used to appear as ordinary folders (so you could walk into the library and see its internals), and — worse — the scanner **re-archived the archive itself**: in a reproduction, one scan produced six bogus entries (including a `thumb.jpg` "asset") and kept chaining. Those roots are now hidden entirely and skipped by the scanner.
  **归档目录与备份目录不再被浏览或扫描。** 当 `archive_dir` / `backup_dir` 落在输出目录内时，它们以前会作为普通文件夹出现（于是你能走进库里看到它的内部文件），更糟的是扫描器会**把归档库自己再归档一遍**：复现中一次扫描产生了 6 条假条目（其中一条是 `thumb.jpg`"资产"）并持续连锁。现在这两个根目录被整体隐藏、扫描也跳过。

- **Legacy bogus entries are hidden (not deleted).** Library entries already created by that self-archiving bug — ones whose `media` is a preview thumbnail or whose `source_rel` points inside the archive — are filtered out of every view. **No file is removed from disk**, so nothing is lost if you want to inspect them manually.
  **历史遗留的假条目只隐藏、不删除。** 那个自噬缺陷已经产生的条目（`media` 是预览缩略图、或 `source_rel` 指向归档库内部）会从所有视图里过滤掉，**磁盘上一个文件都不删**，想人工检查随时能看到。

### Notes · 说明

- The rules are deliberately narrow: only the plugin's own fixed filenames (`thumb.<image ext>`, `info.json`, `prompt.txt`, `workflow.json`, `archive_state.json`, `open_state.json`, `ComfyUI_asset_backup_*.zip`) are treated as artifacts. A normal file such as `my_thumb.jpg` or `thumbnail.png` is still listed as your asset.
  规则刻意收窄：只有插件自己的固定文件名（`thumb.<图片扩展名>`、`info.json`、`prompt.txt`、`workflow.json`、`archive_state.json`、`open_state.json`、`ComfyUI_asset_backup_*.zip`）被当作产物。`my_thumb.jpg`、`thumbnail.png` 这类正常文件仍作为你的资产列出。
- Edge case: if `archive_dir` **is** the output directory itself, scanning is skipped entirely (it would otherwise archive itself forever); if `backup_dir` is the output directory, only the backup zips are hidden and browsing still works.
  边界：若 `archive_dir` **就是**输出目录本身，扫描会被直接跳过（否则会永久自我归档）；若 `backup_dir` 就是输出目录，只隐藏备份 zip，浏览仍正常。

## [1.2.4] - 2026-11-03

### Added · 新增

- **The running version is now shown in the panel.** Next to the panel title you'll see `v1.2.4`, so after a `git pull` + hard refresh you can tell at a glance whether the browser has picked up the new build (the `version` field is served by `GET /asset/config`).<br>
  **面板标题旁现在显示运行版本。** 标题右侧会显示 `v1.2.4`，`git pull` + 硬刷新之后一眼就能确认浏览器是否已经加载新版本（`GET /asset/config` 响应里新增 `version` 字段）。

### Fixed · 修复

- **Folder-view paging arrows no longer vanish when a filter leaves a single item.** Paging normally follows the list you're looking at (same as the grid and calendar views). But if the search box or the image/video filter narrowed the folder down to one item while the folder actually holds more, the left/right arrows were hidden — the folder view now falls back to the **whole folder's file list** for paging in exactly that case.<br>
  **筛选后只剩一张时，文件夹视图的翻页箭头不再消失。** 翻页正常遵循"你正在看的那一批"（与网格/日历一致）；但如果搜索框或图片/视频筛选把文件夹收窄到只剩一项、而文件夹里其实还有别的，左右箭头就会被隐藏——现在遇到这种情况会改用**整个文件夹的文件列表**来翻页。
  > 说明：`←`/`→` 箭头自 **1.2.2** 起就已存在于文件夹视图的大图预览（`1.2.1` 确实没有）；若你在界面上看不到，请先确认标题旁的版本号并 Ctrl+F5 硬刷新。<br>
  > Note: the `←`/`→` arrows have existed in the folder view's preview since **1.2.2** (they were genuinely missing in 1.2.1); if you don't see them, check the version next to the title and hard-refresh with Ctrl+F5.

## [1.2.3] - 2026-11-03

### Fixed · 修复

- **The folder tree no longer jumps up and down.** The breadcrumb row used to be hidden entirely while you were at the root, so clicking `根` / any folder made the whole tree shift by about 30px. That row now keeps a fixed height and stays in place, so the tree stays put.<br>
  **文件夹树不再上下跳动。** 以前在根目录时面包屑整行被隐藏，于是点 `根` 或点文件夹都会让整棵树挪动约 30px。现在该行保留固定高度、始终占位，树不再移动。
- **Folder view: files now have the same buttons as the other views.** The large preview in the folder view previously offered only `关闭`; it now has the same `复制提示词` / `下载 workflow.json` / `🗑 从硬盘删除` as the grid and calendar previews (plus the existing `←` / `→` paging). Files that were never archived have the prompt / workflow buttons greyed out, and the delete confirmation says when the archive copy will be removed too.<br>
  **文件夹视图里的文件现在和其他视图有相同的按钮。** 文件夹视图的大图预览以前只有 `关闭`；现在与网格/日历预览一样有 `复制提示词` / `下载 workflow.json` / `🗑 从硬盘删除`（外加原有的 `←` / `→` 翻页）。从未归档过的文件，提示词与 workflow 两个按钮置灰；删除确认框会说明是否会连带删掉归档副本。

### Changed · 改动

- **Left panel buttons regrouped into two rows.** Row 1 is folder actions (`新建` / `改名` / `删除` / `刷新`) and row 2 is selection actions (`多选` / `剪切` / `粘贴` / `下载`); the duplicated `多选` is no longer shown in the top toolbar while the folder view is active, so no action appears twice.<br>
  **左栏按钮重新分两行。** 行1 是文件夹操作（`新建` / `改名` / `删除` / `刷新`），行2 是选中项操作（`多选` / `剪切` / `粘贴` / `下载`）；文件夹视图下顶部工具栏不再显示重复的 `多选`，同一个功能不会出现两次。

### Added · 新增

- New route `POST /asset/delete_output_file` deletes a single file from the output directory, removing its archive entry too when it has one (same behaviour as deleting an asset from the grid), so both views agree on what deleting means.<br>
  新增路由 `POST /asset/delete_output_file`，删除输出目录里的单个文件；若它有归档条目则一并删除（与在网格里删除资产的行为一致），两个视图对"删除"的语义保持统一。

## [1.2.2] - 2026-11-03

### Changed · 改动

- **Independent scrolling · 滚动独立** — in the folder and calendar views the left panel and the right image area now scroll **independently**; the tree / calendar no longer drags the images along with it.<br>
  **滚动独立** —— 文件夹视图与日历视图里，左栏与右侧图片区**各自独立滚动**；翻树 / 看日历不再把图片一起带走。
- **Folder view polish · 文件夹视图细节** — the `output 根` caption at the top of the left panel is gone, and a `根` (Root) row now sits at the top of the folder tree; long folder names **wrap** instead of being cut off with an ellipsis.<br>
  去掉左栏顶部的 `output 根` 说明，改在文件夹树顶加一行 `根`；文件夹名过长**自动换行**，不再用省略号截断。
- **Folder preview paging · 文件夹视图翻页** — previewing an image in the folder view now supports `←` / `→` paging (wraps around, shows `n / total`, preloads neighbours), matching the grid and calendar views.<br>
  在文件夹视图里预览图片现在支持 `←` / `→` 翻页（循环、`n / 总数`、相邻预加载），与网格 / 日历视图一致。
- **Folder multi-select with visible ticks · 多选文件夹且勾选可见** — one multi-select mode whose selection type is **mutually exclusive** (files vs folders), with a visible `✓` on tree rows. `剪切` / `粘贴` are file-only, `下载` works for either type, and `删除` removes the ticked folders (one combined confirmation listing each file count) or the current folder when nothing is ticked.<br>
  **多选文件夹且勾选可见** —— 一套多选模式，文件与文件夹选中**互斥**，树行显示可见的 `✓`；`剪切` / `粘贴` 只对文件，`下载` 两者都行，`删除` 删掉勾选的文件夹（一次性确认框列出各自文件数），没勾选时删当前文件夹。
- **Download whole folders · 下载整个文件夹** — tick folders and press `下载` to save everything inside them, **sub-folders included**. New route `GET /asset/output_files` returns the recursive file list in a single request; the download is capped at 5000 files and stops with a message above that, instead of silently dropping files.<br>
  **下载整个文件夹** —— 勾选文件夹后点 `下载`，会把里面的东西**连子目录**一起存下来。新增路由 `GET /asset/output_files`，一次请求返回递归文件清单；上限 5000 个文件，超过则提示并中止，不会静默少下。

## [1.2.1] - 2026-11-03

### Changed · 改动

- **Folder view layout reworked · 文件夹视图布局重排** — folder actions moved to the **top of the left panel** as one compact button row, and the right panel is now a **pure image grid with no button bar**, so nothing eats into the viewing area. The left panel holds a clickable breadcrumb plus the **whole folder tree** of the output directory (indented, with a file count per folder).<br>
  **文件夹视图布局重排** —— 文件夹相关按钮全部移到**左栏顶部**的紧凑按钮行，右栏变成**纯图片网格**（去掉按钮条），不再挤占看图区域。左栏是可点面包屑 + 输出目录的**整棵文件夹树**（按层级缩进，带每个文件夹的文件数）。
- **Keyboard navigation · 键盘导航** — click any folder in the tree, or walk it with `↑` / `↓`, and the right panel switches to that folder's images immediately. The clickable breadcrumb replaces the old "up" button, so jumping to any parent takes one click. The keys are strictly scoped (panel open + folder view + no preview open + focus not in a text field), so ComfyUI's canvas shortcuts are unaffected.<br>
  **键盘导航** —— 点树中任一文件夹，或用 `↑` / `↓` 走树，右侧立刻切到该文件夹的图片。可点面包屑取代原来的「上级」按钮，回任一层只要一次点击。按键有严格作用域（面板已打开 + 文件夹视图 + 未开预览 + 焦点不在输入框），不影响 ComfyUI 画布自身的快捷键。
- **Space savings · 省空间** — the search box is now a fixed, narrower width, and the buttons added in 1.2.0 (`文件夹` / `新建` / `改名` / `删除` / `多选` / `剪切` / `粘贴` / `刷新`) carry **no icons**.<br>
  **省空间** —— 搜索框改为固定窄宽度；1.2.0 新增的按钮（`文件夹` / `新建` / `改名` / `删除` / `多选` / `剪切` / `粘贴` / `刷新`）全部**不带图标**。
- `改名` / `删除` now act on the **current folder** (previously on a separately selected sub-folder), and `新建` creates inside the current folder. The search box and the image/video filter now also apply to the folder view's image grid.<br>
  `改名` / `删除` 改为作用于**当前文件夹**（此前作用于单独选中的子文件夹），`新建` 建在当前文件夹内；搜索框与图片/视频筛选在文件夹视图里也开始生效。
- New route `GET /asset/folder_tree` returns the whole folder tree in a single request (the folder view no longer needs one request per folder).<br>
  新增路由 `GET /asset/folder_tree`，一次请求返回整棵文件夹树（文件夹视图不再需要每个文件夹发一次请求）。

## [1.2.0] - 2026-11-03

### Added · 新增

- **Folder view · 文件夹视图** — a third view alongside grid and calendar that browses the ComfyUI output directory as a folder tree, laid out as a folder list on the left and an asset grid on the right (same idea as [ComfyUI-Load-Image-Media-Browser](https://github.com/wardenlee/ComfyUI-Load-Image-Media-Browser)). It lists sub-folders with an asset count and files with thumbnails (archive thumbnails are reused when the asset is archived), plus breadcrumbs and an *Up* button for navigation.<br>
  在网格、日历之外新增第三个视图，把 ComfyUI 输出目录当文件夹树浏览，左栏文件夹列表 + 右栏资产网格（思路同 [ComfyUI-Load-Image-Media-Browser](https://github.com/wardenlee/ComfyUI-Load-Image-Media-Browser)）。子文件夹带资产数量，文件带缩略图（已归档的复用归档缩略图），并提供面包屑与「上级」导航。
- **Folder management · 文件夹管理** — create, rename and delete folders at any level of the output directory. Empty folders are removed right away; deleting a non-empty folder is a two-step confirmation that first reports how many files are inside. Names are validated, and the output root can neither be renamed nor deleted.<br>
  可在输出目录任意层级**新建 / 改名 / 删除**文件夹。空文件夹直接删；删非空文件夹走两步确认，先告诉你里面有几个文件。名字会做合法性校验，输出根目录既不能改名也不能删除。
- **Cut & paste to move assets · 剪切粘贴搬资产** — multi-select assets in the folder view, press `✂ Cut`, enter the target folder and press `📋 Paste`. The move is **whole-entry**: the file on disk is moved, the archive entry's recorded source path is rewritten, and the archive state key is migrated. As a result the asset keeps its prompt / params / models / workflow / thumbnail after the move, deleting it still removes both the archive copy and the original file, and the moved file is **not archived a second time**. Name collisions in the destination are resolved with an `_1`, `_2`… suffix instead of overwriting.<br>
  文件夹视图里多选资产 → `✂ 剪切` → 进入目标文件夹 → `📋 粘贴`。搬移是**整条目**的：磁盘文件搬走、归档条目记录的来源路径改写、归档状态键迁移。因此搬完后提示词/参数/模型/工作流/缩略图依然挂着，删除时归档副本与原始文件仍会一起删掉，并且**不会被当成新产物重复归档**。目标里同名冲突自动加 `_1`、`_2`… 后缀，不覆盖任何文件。

- **Renaming keeps everything attached · 改名同样不脱链** — renaming a folder relinks **every** asset inside it, recursively (its archive entry's source path *and* the archive state key), so a renamed folder never gets re-archived and its thumbnails stay attached. The recorded "last opened" time follows moves and renames too, so sorting by it stays correct.<br>
  文件夹改名会把里面**每一个**资产（递归含子目录）的归档链接一起改写（归档条目的来源路径**与**归档状态键），所以改过名的文件夹不会被重复归档、缩略图也不会掉。记录的「打开时间」同样跟着搬移与改名一起迁移，按它排序依然正确。

### Changed · 改动

- **Unified sorting · 统一排序** — a single Sort dropdown in the toolbar now applies to the folder list, the folder view grid, the grid view and the calendar day list. Options: created time ↓/↑, last-opened time ↓/↑, name A→Z / Z→A; **the default is newest created first**. Items with no timestamp always sort last. The choice is remembered in the browser.<br>
  工具栏新增一个共用的「排序」下拉，同时作用于文件夹列表、文件夹视图网格、网格视图与日历当天列表。选项：新建时间 ↓/↑、打开时间 ↓/↑、名称 A→Z / Z→A，**默认最近新建在前**；没有时间戳的项一律排在最后；选择会被浏览器记住。
- **"Last opened" is tracked by the plugin · 「打开时间」由插件记录** — opening an asset in the preview (or entering a folder) records that moment in `open_state.json` inside the archive directory, so "last-opened" sorting reflects how *you* actually use the library instead of the OS access time (which Windows usually does not maintain).<br>
  在预览里打开资产（或进入某个文件夹）时，插件把这一刻记到归档目录下的 `open_state.json`，所以「打开时间」反映的是**你**实际的使用顺序，而不是操作系统访问时间（Windows 通常不维护它）。
- Asset listings now also expose `source_rel`, `created`, `mtime` and `opened`, and newly archived assets record their creation time and source modification time.<br>
  资产列表新增 `source_rel` / `created` / `mtime` / `opened` 字段；新归档的资产会记录创建时间与来源文件的修改时间。

### Notes · 说明

- Archiving is still a copy; the folder view only ever touches files **inside the configured output directory** (every path is normalised and prefix-checked, so `..` and absolute paths are rejected).<br>
  归档依然是复制；文件夹视图只会动**配置的输出目录之内**的文件（所有路径都做规范化与前缀校验，`..` 与绝对路径一律拒绝）。
- No new configuration keys, no new dependencies, no build step.<br>
  没有新增配置项、没有新增依赖、没有构建步骤。

## [1.1.1] - 2026-10-31

### Fixed · 修复

- Downloads never include thumbnails, even with `download_include_metadata` enabled.<br>
  即使打开了 `download_include_metadata`，下载也绝不再包含缩略图。

## [1.1.0]

### Added · 新增

- Clean downloads (assets only, flattened by default) with two settings to bring metadata and per-asset folders back.<br>
  干净下载（默认只下资产本体并平铺），两个开关可恢复元数据与每资产文件夹。
- Preview navigation with `←` / `→` inside the large-image dialog.<br>
  大图预览内用 `←` / `→` 翻页。

[1.2.6]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/4fff87f5...HEAD
[1.2.5]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/02a7d41c...4fff87f5
[1.2.4]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/452927af...02a7d41c
[1.2.3]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/2abd11b3...452927af
[1.2.2]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/d06d239...2abd11b3
[1.2.1]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/29a9c05...d06d239
[1.2.0]: https://github.com/wardenlee/ComfyUI-AssetManager/compare/74dcc0a...29a9c05
