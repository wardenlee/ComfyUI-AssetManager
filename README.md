# ComfyUI-AssetManager

An in-panel **asset manager** for ComfyUI that auto-archives every image/video/audio you generate — browse, search, batch-delete, and one-click backup.

集成进 ComfyUI 网页的**资产管理面板**，自动归档你跑出的每一张图/视频/音频，随取随用、可搜索、可批量删除、可一键备份。

## ✨ Features · 功能亮点

- **Auto-archive** — a background thread watches the output directory and archives every asset instantly (on first run it also imports the assets already in the output directory), extracting **prompt / positive-negative / params (seed, steps, sampler…) / models & LoRA / full workflow** metadata (reads PNG/WebP embedded metadata and MP4/WebM ffmpeg metadata).<br>
  **自动归档** — 后台线程自动监视输出目录，新产物即时入库（首次运行也会归档 output 目录里已有的产物），并提取**提示词 / 正负词 / 参数(seed/steps/采样器…) / 模型与 LoRA / 完整工作流**元数据（读 PNG/WebP 内嵌元数据、MP4/WebM 的 ffmpeg 元数据）。
- **Backup library switch · 备份目录开关** — a 「显示备份目录」 toggle in Settings (off by default). **Off = the backup library is invisible and read-only**: scan / audit / trash / repair / cleanup / download / delete are all refused, and the grid/calendar list the output directory instead (preview, download and delete still work there). **The background backup keeps running either way** — the switch never touches collection. **On = the full backup library**: entries with prompts/models plus every backup operation.<br>
  **备份目录开关** — 设置面板里的「显示备份目录」开关（默认关）。**关 = 备份库不可见、不可操作**：扫描/体检/回收站/修复/清理旧产物/下载/删除一律拒绝，网格/日历改为列输出目录（在那边照样能预览、下载、删除）。**后台备份无论开关都照常跑** —— 开关永远不碰采集链路。**开 = 完整备份库**：带提示词/模型的条目，以及全部备份操作。
- **Three views** — grid view + **calendar view** (grouped by date, with daily image/video/audio count badges; click a day to see that day's assets) + **folder view** (see below).<br>
  **三视图浏览** — 网格视图 + **日历视图**（按日期归档，每天显示图/视频/音频数量徽标，点某天看当天产物）+ **文件夹视图**（见下）。
- **Maximised viewing area · 看图空间最大化** — the overlay hugs the bottom edge of the screen and the panel is `80vw × 94vh` (`max-width:1600px`, top corners only) — a width deliberately chosen so the grid shows **7** columns instead of 8, leaving more canvas visible; the title row is merged into the toolbar, so there is **one** row at the top and **none** at the bottom (the status text became a floating toast that fades after 2.5 s); and the single-item preview moved its file info and buttons into a **right-hand column** — media on the left, data on the right. At 1920×1080 logical the grid area gains ≈137 px of height over v1.3.11, and the preview's media area ≈236 px.<br>
  **看图空间最大化** —— 遮罩贴屏幕底边，面板 `80vw × 94vh`（`max-width:1600px`，只圆上面两角）—— 宽度是刻意选的，让网格排 **7** 列而不是 8 列，多露出画布；标题行并入工具栏，顶部只有**一行**、底部**零行**（状态文字改成 2.5 秒淡出的浮动 toast）；单图预览把文件信息与按钮挪到**右侧一栏** —— 左边看图、右边看数据。在 1920×1080 逻辑分辨率下，网格区比 v1.3.11 高约 137px，单图预览的媒体区高约 236px。
- **Folder view** — a third view, side by side with grid and calendar, that browses your output directory as a **folder tree in the left panel** while the **right panel stays a pure image grid** (no buttons eating into your viewing area): **create / rename / delete** folders in place (deleting a non-empty folder asks for confirmation first), click any folder in the tree — or just press `↑` / `↓` — and the right panel switches to that folder's images immediately. A single **「根目录」 (Root folder)** button above the divider takes you back to root in one click and highlights when you're already there. The left and right panels **scroll independently**, so reading the tree never drags the images with it; long folder names **wrap** instead of being cut off.<br>
  **文件夹视图** — 与网格、日历并列的第三个视图：**左栏是文件夹树**，**右栏保持纯图片网格**（不再被按钮挤占看图区域）。可就地**新建 / 改名 / 删除**文件夹（删非空会先二次确认）；点树中任一文件夹、或直接按 `↑` / `↓`，右侧**立刻**切到该文件夹的图片；横线上方一行**「根目录」按钮**一键回根，在根目录时高亮。**左右两栏各自独立滚动**，翻树不会把图片一起带走；文件夹名过长会**自动换行**而不是被截断。
- **Folder preview pages like the other views · 文件夹视图也能翻页** — opening an image inside the folder view gives you the same `←` / `→` (and on-screen arrows) paging as the grid and calendar: wraps around, shows `n / total`, preloads neighbours, `Esc` closes.<br>
  **文件夹视图也能翻页** —— 在文件夹视图里点开图片，和网格/日历一样能用 `←` / `→`（或屏幕箭头）翻页：循环切换、显示 `n / 总数`、相邻预加载、`Esc` 关闭。
- **Multi-select folders and download them · 多选文件夹并下载** — one multi-select mode with **mutually exclusive selection types**: tick files and the folder ticks clear, tick folders and the file ticks clear, and both show a visible `✓`. Select folders and press `下载` to download **everything inside them, sub-folders included** (or tick files to download just those). `删除` removes the ticked folders (one combined confirmation lists the file counts), or the current folder when nothing is ticked; `剪切` / `粘贴` stay file-only, and `改名` always acts on the current folder.<br>
  **多选文件夹并下载** —— 一套多选模式，**两种选中类型互斥**：勾了文件就清掉文件夹勾选，勾了文件夹就清掉文件勾选，两类都有可见的 `✓`。勾选文件夹后点 `下载` 会把**文件夹里的东西全部下下来（含子目录）**；只勾文件就只下这些文件。`删除` 会删掉勾选的文件夹（一次性确认框里列出各自文件数），没勾选时删当前文件夹；`剪切`/`粘贴` 始终只对文件，`改名` 始终作用于当前文件夹。
- **Videos the browser cannot play are handled.** Non-browser containers like `.mkv` never appear in the lists, and if a video still fails to load in the preview (e.g. HEVC) the dialog says "the browser cannot play this video" instead of showing a black box — with the `下载文件` button right there. Animated `.gif` outputs are rendered as images, so they preview correctly too.<br>
  **浏览器放不出来的视频有明确处理。** `.mkv` 这类非浏览器容器不会出现在任何列表里；若预览中仍有视频加载失败（如 HEVC），弹窗会显示"浏览器无法播放该视频"而不是黑屏，旁边就是 `下载文件` 按钮。`.gif` 动图产物现在按图片渲染，也能正常预览。
- **Audio is a first-class asset · 音频是第一类资产** — `.flac .mp3 .wav .ogg .opus .m4a .aac .aiff .aif` from minimax / yue / stable-audio-3 and similar nodes are archived, listed in all three views, filterable by a dedicated `音频` button, counted on the calendar, and preview / download / delete just like images and videos. The card cover is a **waveform** drawn by `ffmpeg` (falls back to a ♪ tile without it), so clips don't all look identical. Audio that the browser cannot decode (`.aiff`) stays visible and says so in the preview — unlike `.mkv`, which is hidden. Prompt metadata is usually absent (audio nodes don't embed it the way PNG does), so those cards show `(未检测到提示词)`.<br>
  **音频是第一类资产** —— minimax / yue / stable-audio-3 这类节点的 `.flac .mp3 .wav .ogg .opus .m4a .aac .aiff .aif` 会被归档、在三个视图里都能看到、有独立的 `音频` 筛选按钮、日历上单独计数，预览/下载/删除和图片视频一样。卡片封面是 `ffmpeg` 画的**波形图**（没有 ffmpeg 时退 ♪ 图标块），不会一堆音频长得一模一样。浏览器解不了的 `.aiff` 仍然可见、在预览里明说 —— 这点和 `.mkv`（直接隐藏）刻意不同。音频节点一般不内嵌提示词，所以这类卡片显示 `(未检测到提示词)`。
- **Preview autoplays and loops · 预览自动循环播放** — open an audio or video item and it starts playing right away and keeps looping; press the native pause button to stop, or just close the preview. Paging to the next item or closing the dialog stops the previous one first (a detached media element keeps playing, which with looping would stack sound).<br>
  **预览自动循环播放** —— 打开音频/视频条目就直接开播并一直循环；要停就按原生暂停键，或直接关闭预览。翻页或关闭弹窗会先停掉上一段（媒体元素脱离 DOM 后仍会继续播，加了循环就会叠音）。
- **Folder preview matches the other views · 文件夹视图预览与其它视图一致** — opening a file inside the folder view gives the same buttons as the grid and calendar previews: `复制提示词`, `下载文件`, `🗑 从硬盘删除` (plus the `←` / `→` paging). `下载文件` saves the file itself (the original output file in the folder view, the archived media copy in the grid/calendar views). Files that were never archived have the prompt button greyed out; the delete confirmation says when the archive copy will be removed too.<br>
  **文件夹视图预览与其它视图一致** —— 在文件夹视图里打开文件，和网格/日历预览有同样的按钮：`复制提示词`、`下载文件`、`🗑 从硬盘删除`（外加 `←` / `→` 翻页）。`下载文件` 保存的是文件本体——文件夹视图里是 output 的原始文件，网格/日历里是归档库中的媒体副本。从未归档过的文件，提示词按钮置灰；删除确认框会说明是否会连带删掉归档副本。
- **Left panel buttons are grouped · 左栏按钮已分组** — two compact rows of **four equal-width columns** at the top of the left panel: row 1 is folder actions (`新建` / `改名` / `删除` / `刷新`), row 2 is selection actions (`多选` / `剪切` / `粘贴` / `下载`). All buttons share one 12px font size and fill the column width with no wasted space on the right. The duplicated `多选` is hidden from the top toolbar while the folder view is active, and a single 「根目录」 button sits above the divider (replacing the old breadcrumb) so **the tree never jumps** between the root and a folder.<br>
  **左栏按钮已分组** —— 左栏顶部两行、每行 **4 列等宽**按钮：行1 文件夹操作（`新建` / `改名` / `删除` / `刷新`），行2 选中项操作（`多选` / `剪切` / `粘贴` / `下载`）。字号统一 12px、铺满整栏，右侧不留空。文件夹视图下顶部工具栏会隐藏重复的 `多选`；横线之上是一行「根目录」按钮（取代原面包屑），**在根目录与子文件夹之间切换时树不会上下跳**。
- **Cut & paste to move assets** — tick assets in the right panel, press `剪切`, open the target folder, press `粘贴`. The asset moves as **one whole entry**: the file on disk, the archive entry's source path and the archive state are rewritten together, so preview / delete / download keep working and the moved file is never archived a second time.<br>
  **剪切粘贴搬资产** — 在右栏勾选资产 → `剪切` → 打开目标文件夹 → `粘贴`；资产按**整条目**搬移：磁盘文件、归档条目的来源路径、归档状态一并改写，预览/删除/下载照旧可用，也不会被当成新产物重复归档。
- **Unified sorting** — a single Sort dropdown shared by every view: **created time** ↓/↑, **last-opened time** ↓/↑, **name** A→Z / Z→A; the default is **newest created first**. "Last opened" is tracked by the plugin (the last time you previewed / opened that item in the panel).<br>
  **统一排序** — 一个「排序」下拉作用于所有视图：**新建时间** ↓/↑、**打开时间** ↓/↑、**名称** A→Z / Z→A，**默认最近新建的排在前面**。「打开时间」由插件记录（你在面板里最后一次预览/打开它的时间）。
- **Search & filter** — full-text search by prompt/model/filename/date; filter by image/video/audio.<br>
  **搜索与过滤** — 按提示词/模型/文件名/日期全文搜索，按图片/视频/音频过滤。
- **Junk and half-written files never pollute the library.** Partial-download suffixes (`.part` / `.tmp` / `.crdownload` / `.download`) and 0-byte media files are skipped by the scanner and hidden from every list, the folder tree and folder downloads; broken archive entries (media deleted or 0-byte) stay out of the grid and calendar. Files that don't support previewing show a hint instead of an empty dialog, and the folder-view paging sequence contains only previewable media.<br>
  **垃圾与半成品文件不会污染资产库。** 半成品后缀（`.part` / `.tmp` / `.crdownload` / `.download`）与 0 字节媒体文件被扫描器跳过，不出现在任何列表/左栏树/文件夹下载里；媒体缺失或 0 字节的坏归档条目不进网格/日历。无法预览的文件点击时只给提示、不弹空窗；文件夹视图翻页序列只含可预览媒体。
- **Workflow is always one click away, without loose files.** The archive no longer drops a `workflow.json` next to every asset (the workflow is already embedded in the PNG/MP4 — verified by key-by-key comparison on real data); the preview's `保存 workflow.json` button reassembles it from the entry's `info.json` on demand, saved as `<媒体名>.workflow.json` so it always pairs with the asset. Existing entries keep their old files untouched.<br>
  **工作流一键可取，不再有散落文件。** 归档不再在每个资产旁写 `workflow.json`（工作流本就内嵌在 PNG/MP4 里——真机逐键对拍验证过）；预览的「保存 workflow.json」按钮按需从条目 `info.json` 重组下载，存为 `<媒体名>.workflow.json`、永远与资产配对。存量条目的旧文件原样保留。
- **Archive audit** — the `体检` button runs a read-only health check over the whole library and lists duplicate-source groups, non-previewable entries, orphaned entries and same-content suspects, with disk usage per group. Read-only by design: it changes nothing, deletion comes later after you review the list.<br>
  **归档库体检** — 「体检」按钮对整个库做只读健康检查，列出重复来源组、不可预览条目、孤儿条目与同内容疑似重复，并给出各组占用。设计上只读：不改任何文件，等你过目清单后再做清理（属后续版本）。
- **Trash — deleting is reversible** — every delete (grid/calendar preview, folder-view file or folder) moves items into a trash inside the archive library; the `回收站` view restores them to their original places or purges them permanently (double-confirmed). Deleting an asset moves its archive copy and the original file together, so restoring brings both back.<br>
  **回收站 —— 删除可回滚** —— 所有删除（网格/日历预览、文件夹视图的文件与文件夹）都会移入归档库内的回收站；「回收站」视图可整批恢复原位或二次确认后彻底删除。删资产时归档副本与原始文件同批移动，恢复时一起回来。
- **Archive status & repair** — folder-view cards badge never-archived files (`未归档`); the scan status line summarizes `新增 N / 跳过 M 残留 / K 条归档失效`; the `修复` button relinks entries to renamed/moved source files, rebuilds missing `info.json`, and marks orphans — read-safe, never deletes.<br>
  **归档状态与修复** —— 文件夹视图给从未归档的文件打 `未归档` 角标；扫描状态栏汇总 `新增 N / 跳过 M 残留 / K 条归档失效`；「修复」按钮把归档条目重新对齐到改名/移动后的源文件、重建缺失 `info.json`、标记孤立条目——只读安全，绝不删除。
- **Download progress & cancel** — large downloads show a live percentage bar with a `取消` button; canceling is not an error ("已取消下载").<br>
  **下载进度与取消** —— 大文件下载显示实时百分比进度条与「取消」按钮；取消不算失败（"已取消下载"）。
- **The panel remembers your place & cleans old assets** — view, filter, folder and scroll positions are restored on reopen; `清理旧产物` lists entries older than N days (read-only checklist) and moves your selection — with its output files — into the trash after confirmation.<br>
  **面板记住位置 & 清理旧产物** —— 视图/筛选/文件夹/滚动位置重开自动恢复；「清理旧产物」按天数列出只读候选清单，确认后把所选条目连同 output 源文件移入回收站。
- **One video, one entry** — when a node writes a video and post-processing rewrites the same file, the library keeps only the newest playable version; superseded same-source entries are retired into the trash automatically (restorable).<br>
  **一个视频一条归档** —— 节点先写视频、后处理重写同一文件时，库里只保留最新可播放版本；被替代的同源条目自动移入回收站（可恢复）。
- **Images and videos only — everywhere** — non-media files (`.json` / `.txt` / `.py` / `.exe` …) never take a slot in any list or folder download; they stay on disk, but the panel is purely your generated images and videos.<br>
  **处处只列图片与视频** —— 非媒体文件（`.json` / `.txt` / `.py` / `.exe` …）不再占位，任何列表与整文件夹下载里都不出现；文件本体留在盘上，面板只呈现你生成的图与视频。
- **Instant previews** — the grid never pulls originals: image cards load a ~480px WebP thumbnail (JPEG fallback, generated once, cached on disk, keyed by path + size + mtime + width + format, EXIF-corrected) and the full file is fetched only when you open a preview or download it — 3.1 MB → 55 KB per card in the measurements. Video cards stream their first frame straight from the browser (muted, looping) with no ffmpeg wait, and don't even request `src` until they're within 400px of the viewport. The grid is drawn 60 cards at a time instead of all at once. Opening a preview never shows a blank frame: the thumbnail appears instantly and the full image/video swaps in seamlessly. Neighbouring videos are warmed with a 64 KB range request, the next few images are prefetched, and the 15-second refresh updates data without rebuilding the grid (scroll and selection stay put) — and it stops entirely while the panel is closed or the tab is in the background.<br>
  **预览秒开** —— 网格永远不拉原图：图片卡只加载约 480px 的 WebP 缩略图（Pillow 不支持时退 JPEG，生成一次即落盘缓存，键是路径 + 大小 + mtime + 宽度 + 格式，按 EXIF 转正），完整文件只在你打开预览或点下载时才取 —— 实测单卡 3.1 MB → 55 KB。视频卡直接用浏览器流式显示首帧（静音循环），服务端零等待 ffmpeg，进入视口前 400px 才请求 `src`；网格每批 60 张渐进绘制，不再一次性建满。打开预览不再白屏：缩略图立刻显示，原图/视频就绪后无缝替换；相邻视频用 64KB 范围请求预热，后续几张图片后台预取；15 秒自动刷新只换数据、不重建网格（滚动与选中都保持），而且面板关着或标签在后台时完全不轮询。
- **视频首帧即显，还能悬停试播** —— 每个视频卡片直接流式播放首帧（浏览器边下边显，服务端不用等 ffmpeg；归档条目复用归档时写好的封面；浏览器解不了流时回退到服务端抽帧 + canvas 截帧兜底）；悬停原地静音循环播放，移开即停。不用再逐个点开、靠记序号找视频。缩略图带 ETag，重复请求返回 304 不重传字节。
- **Preview & reproduce** — view full-size images / play videos, copy prompt, download the file itself (the original output file in the folder view, the archived media copy in the grid/calendar views).<br>
  **预览与复现** — 点开看大图/播视频、复制提示词、下载文件本体（文件夹视图里是 output 的原始文件，网格/日历里是归档库中的媒体副本）。
- **Preview navigation** — inside the large-image preview press `←` / `→` (or the on-screen arrows) to flip through the current batch without closing it; wraps around, shows `n / total`, `Esc` closes, adjacent images are preloaded. The preview dialog is now as tall as the main panel and ~30% wider; the arrows sit outside the image, close to the panel edges.<br>
  **大图翻页** — 大图预览里按 `←` / `→`（或屏幕左右箭头）直接翻当前这批图，不用关掉再点下一张；循环切换、显示 `n / 总数`、`Esc` 关闭、相邻图预加载。预览面板现在与主面板同高、宽约 +30%，箭头在图片外、贴着面板边缘。
- **Batch delete** — multi-select and delete from disk in one click (archive copy + original output file); single delete too.<br>
  **批量删除** — 多选勾选后一键从硬盘删除（归档副本 + output 原始文件），单个删除也可。
- **Downloads keep your folder structure** — the `下载` button saves by default with the **same relative paths as your output directory** (`项目A/子目录/b.png` stays `项目A/子目录/b.png`, in the chosen folder *and* inside the ZIP), so the layout you built in the folder view survives the download. A 「下载布局」 setting offers three modes: **按输出目录结构** (default), **全部平铺** (everything into one folder, duplicates get `_1`), **每张图一个文件夹**. Metadata (`info.json` / `prompt.txt`) is still opt-in and thumbnails are never downloaded. The bottom of the folder-view left column keeps a one-line **last download** record (`上次下载：12 个文件 → ComfyUI_dl（12-07 15:42）`) that only changes when a new download finishes.<br>
  **下载保留你的目录结构** —— 点 `下载` 默认按 **output 目录的相对路径**保存（`项目A/子目录/b.png` 到手还是 `项目A/子目录/b.png`，选中的本地目录里如此、ZIP 内部也如此），你在文件夹视图里建的层级不会在下载时丢掉。设置里「下载布局」三选一：**按输出目录结构**（默认）、**全部平铺**（全塞进一个文件夹，重名自动加 `_1`）、**每张图一个文件夹**。元数据（`info.json` / `prompt.txt`）仍需单独勾选，缩略图始终不下载。文件夹视图左栏底部常驻一行**上次下载**记录（`上次下载：12 个文件 → ComfyUI_dl（12-07 15:42）`），只有新的下载完成才会更新。
- **Range select** — in multi-select mode hold `Shift` and click another card to select everything in between (works in grid and calendar-day lists; `Shift`-click also switches multi-select on).<br>
  **连选一段** — 多选模式下按住 `Shift` 再点另一张，两次点击之间的图全部选中（网格与日历当天列表都生效；未开多选时 `Shift`+点击会自动进入多选）。
- **Live refresh** — the panel auto-syncs every 15 seconds; files manually copied into the output directory get archived, and manual deletions disappear automatically.<br>
  **实时刷新** — 面板每 15 秒自动同步，手动复制进输出目录的文件也会被归档、手动删除也会自动消失。
- **Output directory switching** — change the output directory in settings; new assets save there instantly and it's **restored automatically after ComfyUI restarts**.<br>
  **输出目录切换** — 设置里改输出目录，新产物即时改存；**重启 ComfyUI 后自动恢复**。
- **Directory picker** — the output/archive/backup fields each have a "Browse…" button; pick a folder with the mouse, no manual path typing.<br>
  **目录点选** — 输出/归档/备份三个目录都带「浏览…」按钮，鼠标点选目录，无需手输路径。
- **One-click backup** — package "asset library + workflows + plugin config" into a zip.<br>
  **一键备份** — 把「资产库 + 工作流 + 插件配置」打包成 zip。

### Differentiators · 差异化

- Calendar browsing by date (most similar plugins only have a grid list)<br>
  日历按日期归档浏览（多数同类插件只有网格列表）
- Folder management (create / rename / delete) plus cut-&-paste asset moving **inside the output tree, with the archive relinked** — move a file and its archive entry, prompt, params, workflow and thumbnail all stay attached. The whole folder tree lives in the left panel and is walkable with `↑` / `↓`, so you never have to click "up" over and over.<br>
  文件夹管理（新建/改名/删除）+ 剪切粘贴搬移，**搬运时归档跟着 relink** —— 移动文件后它的归档条目、提示词、参数、工作流、缩略图全都还挂着，不会脱节。整棵文件夹树就在左栏，可用 `↑` / `↓` 逐级走，不必反复点「上级」。
- Batch delete + live scan refresh (manual drag-in/delete also syncs)<br>
  批量删除 + 实时扫描刷新（手动拖入/删除文件也会同步）
- Output directory switching, auto-restored after restart<br>
  输出目录切换且重启自动恢复
- Directory picker — no absolute path typing required<br>
  目录浏览器点选，不依赖手输绝对路径

## 📸 Screenshots · 界面预览

| Grid · 网格视图 | Calendar · 日历视图 |
|---|---|
| ![Grid](assets/screenshots/PixPin_2026-09-19_23-45-58.png) | ![Calendar](assets/screenshots/PixPin_2026-09-20_00-15-18.png) |

| Preview · 预览详情 | Settings · 设置 | Browse · 目录点选 |
|---|---|---|
| ![Preview](assets/screenshots/03-preview.png) | ![Settings](assets/screenshots/04-settings.png) | ![Browse](assets/screenshots/05-browse-dir.png) |

## 📦 Installation · 安装

### Method 1: ComfyUI-Manager (recommended) · 方法一：ComfyUI-Manager（推荐）

Search for `AssetManager` in the Manager and install.<br>
在 Manager 里搜索 `AssetManager` 安装。

### Method 2: git clone · 方法二：git clone

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/wardenlee/ComfyUI-AssetManager.git
```

### Method 3: Manual download · 方法三：手动下载

Download the repo zip and extract it into `ComfyUI/custom_nodes/`, keeping the folder name `ComfyUI-AssetManager`.<br>
下载本仓库 zip，解压到 `ComfyUI/custom_nodes/` 下，目录名保持 `ComfyUI-AssetManager`。

> Dependencies: Python ≥ 3.9 and `Pillow` (bundled with ComfyUI). Video metadata extraction and thumbnails require `ffmpeg`/`ffprobe` (bundled with the portable ComfyUI, or on system PATH, or specified in `config.json`).<br>
> 依赖：Python ≥ 3.9，`Pillow`（ComfyUI 已自带）。视频元数据提取与封面帧需要 `ffmpeg`/`ffprobe`：优先用 `config.json` 里的路径，留空则自动探测系统 `PATH`，再退到 `imageio-ffmpeg` 自带的静态包；都没有时视频卡片由浏览器截帧兜底。

## 🚀 Usage · 使用

1. Start ComfyUI and click "**Asset Manager**" in the top menu bar to open the panel.<br>
   启动 ComfyUI，顶部菜单栏点「**资产管理**」打开面板。
2. Top toolbar — **one single row**: search box, view switch (grid / calendar / **folder**), all/image/video/audio filter, the sort dropdown, multi-select, backup, `下载`, `扫描`, a `更多 ▾` menu holding the low-frequency maintenance actions (audit / trash / repair / cleanup), then `设置` and `✕` at the far right. Buttons carry no icons, so nothing wraps onto a second line; the status text no longer occupies a row of its own — it appears as a toast above the bottom edge.<br>
   顶部工具栏**只有一行**：搜索框、视图切换（网格 / 日历 / **文件夹**）、全部/图片/视频/音频过滤、排序下拉、多选、备份、`下载`、`扫描`、收纳低频维护动作的「更多 ▾」（体检 / 回收站 / 修复 / 清理旧产物），最右侧是 `设置` 与 `✕`。按钮不带图标，所以不会挤到第二行；状态文字不再单独占一行，改成浮出在底部上方的 toast。
3. Click an asset → preview dialog: the media takes the whole left side (with `←` / `→` and `n / total` overlaid on it), while the file info, the prompt box and the buttons (copy prompt / download the file / delete from disk) sit in a right-hand column. (The workflow is still embedded in every PNG/MP4 and kept in each archive entry's `info.json`.)<br>
   点产物 → 预览弹窗：媒体占满左侧整块（`←` / `→` 与 `n / 总数` 浮在它上面），文件信息、提示词框与按钮（复制提示词 / 下载文件 / 从硬盘删除）在右侧一栏。（工作流元数据仍内嵌在每个 PNG/MP4 里，也保留在归档条目的 `info.json` 中。）
4. **Folder view**: the left panel top holds two compact button rows of four equal-width columns (`新建` / `改名` / `删除` / `刷新` for folders, then `多选` / `剪切` / `粘贴` / `下载` for the ticked items — no icons, to save space); below them a single **「根目录」** button and then the **whole folder tree** of your output directory. Click any folder, or walk the tree with `↑` / `↓`, and the right panel switches to that folder's images right away; the tree keeps its place while you move around, so nothing jumps. `新建` creates inside the current folder; `改名` acts on the current folder. To move assets: turn on `多选`, tick the assets in the right panel, press `剪切`, walk to the target folder, press `粘贴`. To download: tick files, or tick folders (the ticks are visible, and folder/file selection are mutually exclusive), then press `下载` — folder downloads include sub-folders. Opening a file shows the same preview buttons as the other views.<br>
   **文件夹视图**：左栏顶部是两行、每行 4 列等宽按钮（文件夹操作用 `新建` / `改名` / `删除` / `刷新`，勾选后的操作用 `多选` / `剪切` / `粘贴` / `下载`，**都不带图标以省空间**）；下面依次是一行**「根目录」按钮**与输出目录的**整棵文件夹树**。点任一文件夹、或用 `↑` / `↓` 走树，右侧**立刻**切到该文件夹的图片；来回切换时树的位置保持不变，不会上下跳。`新建` 建在当前文件夹内；`改名` 作用于当前文件夹。搬移资产：打开 `多选`，在右栏勾选资产 → `剪切` → 走到目标文件夹 → `粘贴`。下载：勾选文件、或勾选文件夹（勾选可见，且文件与文件夹选中互斥），再点 `下载` —— 下载文件夹会**连子目录一起下**。点开文件后，预览里的按钮与其它视图一致。
5. **Sort**: pick created time / last-opened time / name, each ascending or descending — the choice applies to the folder list, the asset grid and the calendar day list, and is remembered.<br>
   **排序**：选新建时间 / 打开时间 / 名称，各有正序与倒序 —— 对文件夹列表、资产网格、日历当天列表同时生效，且会记住你的选择。

## ⚙️ Configuration · 配置

A `config.json` is generated on your first settings save (template at [`config.example.json`](config.example.json)). Everything can also be changed in the panel's "Settings".<br>
首次保存设置时自动生成 `config.json`（模板见 [`config.example.json`](config.example.json)）。所有配置也可在面板「设置」里直接改：

| Key · 键 | Description · 说明 |
|---|---|
| `output_dir` | Custom output directory (empty = ComfyUI default `output`) / 自定义输出目录（空 = 用 ComfyUI 默认 output） |
| `archive_dir` | Asset archive directory (empty = `<ComfyUI>/asset_archive`) / 资产归档库目录（空 = `<ComfyUI>/asset_archive`） |
| `backup_dir` | Backup zip directory (empty = `<ComfyUI>/asset_backups`) / 备份 zip 存放目录（空 = `<ComfyUI>/asset_backups`） |
| `auto_archive` | Auto-archive new assets (true/false) / 是否自动归档新产物（true/false） |
| `archive_existing` | On first run, also archive assets already in the output directory (false = only new assets after install) / 首次运行时是否也归档 output 里已有的历史产物（false = 只归档安装后的新产物） |
| `show_archive` | Master switch for the backup library's visibility (false = backup library hidden and read-only, grid/calendar read the output directory; true = full backup library). Collection is never affected / 备份库可见性总开关（false = 备份库不可见不可操作、网格/日历读输出目录；true = 完整备份库）。采集链路永远不受它影响 |
| `thumb_width` | Thumbnail width (px) — video posters, archive thumbs and the grid's image thumbnails all use it; changing it re-generates into new cache files, the old ones are left alone / 缩略图宽度(px) —— 视频封面、归档缩略图和网格里的图片缩略图都用它；改动后会生成新的缓存文件，旧的原地不动 |
| `interval_sec` | Archive scan interval (seconds) / 归档扫描间隔(秒) |
| `download_include_metadata` | Also download `workflow.json` / `info.json` / `prompt.txt` (default `false` = images/videos only; thumbnails are never downloaded) / 下载时是否附带 json/txt 元数据（默认 `false`＝只下图片/视频本体；缩略图始终不下载） |
| `download_layout` | Download layout: `tree` = keep the output folder structure (default), `flat` = everything into one folder, `per_asset` = one folder per asset / 下载布局：`tree`＝按输出目录结构（默认）、`flat`＝全部平铺、`per_asset`＝每张图一个文件夹 |
| `download_keep_folders` | Legacy boolean, still written for compatibility（`true` ≙ `download_layout: "per_asset"`）；ignored when `download_layout` is set / 旧键，仅为兼容继续写（`true` 等同 `per_asset`）；有 `download_layout` 时以它为准 |
| `ffprobe` / `ffmpeg` | ffmpeg tool paths (empty = auto-detect from PATH) / ffmpeg 工具路径（空 = 自动从 PATH 探测） |

## 📁 Directory structure · 归档目录结构

```
<archive dir>/
└─ 2026-08-12/
   └─ 110358_ComfyUI_00016/
      ├─ ComfyUI_00016_.png       # original asset (workflow embedded inside) / 原产物(内嵌工作流)
      ├─ info.json                # full info (prompt/params/models/workflow) / 完整信息(提示词/参数/模型/工作流)
      ├─ prompt.txt               # human-readable prompt / 人类可读提示词
      ├─ workflow.json            # v1.2.7 and earlier only; preview can save it on demand now / 仅 v1.2.7 及更早条目；新版预览可按需重组下载
      └─ thumb.jpg                # thumbnail (first frame for videos) / 缩略图(视频取首帧)
```

## 📝 Notes · 说明

- Archiving is a **copy**; it doesn't affect ComfyUI previews. Files are only touched on disk when you delete them.<br>
  归档是**复制**，不影响 ComfyUI 预览；删除时才真正动硬盘。
- The archive directory can be migrated anytime — just change `archive_dir` in settings (old data stays where it was).<br>
  归档目录可随时迁移，只要在设置里改 `archive_dir` 即可（旧数据保留在原目录）。
- **Moving an asset (folder view → cut/paste) also moves its archive link.** The archive copy stays in the library where it was; only the entry's recorded source path is updated, so ComfyUI keeps previewing it and deleting the asset still removes both copies. Files that share a name in the destination get an `_1` suffix instead of overwriting anything.<br>
  **在文件夹视图里剪切粘贴搬移资产时，归档链接会一起搬。** 归档副本仍留在库里原来的位置，只改写条目记录的来源路径，所以 ComfyUI 照样能预览、删除时也照样把两份都删掉；目标文件夹里同名冲突会自动加 `_1` 后缀，绝不覆盖。
- **Renaming does the same.** Renaming a folder relinks **every** asset inside it (including sub-folders), so nothing gets archived twice. Your recorded "last opened" time follows the move/rename too, so sorting by it stays correct.<br>
  **改名同理。** 文件夹改名会把里面**每一个**资产（含子目录）的归档链接一起改写，所以不会出现重复归档；你的「打开时间」记录也会跟着搬/改名一起迁移，按它排序依然正确。
- **The running version is visible in the settings panel.** At the bottom of the settings panel you'll see `当前版本: v1.3.16`, so after a `git pull` + hard refresh you can tell at a glance whether the browser actually picked up the new build (the main panel's top row no longer spends space on it).<br>
  **设置面板里能看到当前版本号。** 设置面板底部会显示 `当前版本: v1.3.16`，`git pull` + 硬刷新后一眼就能确认浏览器是否已加载新版本（主面板顶部那一行不再为它让位）。
- **Keyboard navigation is scoped.** `↑` / `↓` only drive the folder tree while the Asset Manager panel is open, the folder view is active, no large preview is open, and the focus is not in a text field — ComfyUI's own canvas shortcuts are untouched in every other case.<br>
  **键盘导航有作用域限制。** 只有「资产面板已打开 + 处于文件夹视图 + 没开大图预览 + 焦点不在输入框」时，`↑` / `↓` 才驱动文件夹树；其余情况完全不影响 ComfyUI 画布自身的快捷键。
- **Folder downloads are recursive and capped.** Downloading a selected folder walks its sub-folders and saves every file at once (5000-file cap — above that the download stops with a message instead of silently dropping files).<br>
  **文件夹下载是递归的，且有上限。** 下载选中的文件夹会遍历子目录、一次存下全部文件（上限 5000 个；超过就提示并中止，而不是静默少下）。
- **Only your assets are listed.** The plugin's own helper files (`thumb.<img>`, `info.json`, `prompt.txt`, `workflow.json`, `archive_state.json`, `open_state.json`, `ComfyUI_asset_backup_*.zip`) never appear as browsable items, and the archive/backup directories are hidden entirely — even when they live inside your output directory. Normal files such as `my_thumb.jpg` are still listed.<br>
  **只列出你的产物。** 插件自己的辅助文件（`thumb.<图片扩展名>`、`info.json`、`prompt.txt`、`workflow.json`、`archive_state.json`、`open_state.json`、`ComfyUI_asset_backup_*.zip`）不再作为可浏览项出现，归档/备份目录整体隐藏——即使它们就放在输出目录里。`my_thumb.jpg` 这类正常文件仍会列出。
- Sub-folders you create in the output directory **do not change the archive layout** — the archive copy still lives at `<archive dir>/<date>/<run id>/`. What is recorded per asset is its path *relative to the output directory* (e.g. `projectA/00001.png`), which is what the folder view matches against.<br>
  你在输出目录里新建的子文件夹**不会改变归档的目录结构** —— 归档副本依旧放在 `<归档目录>/<日期>/<条目 id>/`。每个资产记录的是它**相对输出目录**的路径（例如 `projectA/00001.png`），文件夹视图就是靠这个来对应条目的。
- **Deleting a folder (folder view) only removes files from the output directory.** The library keeps its archive copies, so those assets stay visible in the grid/calendar views; delete them there to remove the archive copies as well.<br>
  **在文件夹视图里删除文件夹，只从输出目录删文件。** 库里的归档副本会保留，所以这些资产在网格/日历视图里依然看得到；要把归档副本也删掉，就去网格/日历里删。

## 📄 License

[MIT](LICENSE) © 2026 Wumihaze
