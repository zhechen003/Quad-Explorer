# Research log

## 2026-11-17 — Initial project website

- **Purpose and changes:** Create the public Quad-Explorer project website in an independent repository. Add the author-provided full paper title, six existing Building experiment videos, extracted video posters and a final-map teaser, responsive styling, and single-video playback behavior. Omit authors, abstract, paper links, and citation information as requested. Add a GitHub Pages workflow that publishes only `website/`; reserve the repository root for future source code.
- **Validation:** Confirmed all six videos use H.264 at 2560 × 1080 and each is smaller than 30 MB; copied-file SHA256 hashes match the originals. Local asset and fragment links, exact paper title, six players, JavaScript syntax, and whitespace checks passed. Headless Chrome checks passed at desktop (1440 px) and mobile (390 px) widths with no horizontal overflow: all images loaded, all six video metadata loads succeeded, two videos played, playing the second paused the first, and navigation worked. No page errors or HTTP failures were observed. Desktop and mobile screenshots were visually inspected. A focused static review found no material issues.
- **Execution notes:** GitHub Pages was initially unconfigured (expected 404); it is now configured for workflow publishing. Browser tooling was installed outside the project for local checks. The tool-install shell command returned 1 because a following optional `command -v chromium` lookup failed; installation succeeded and checks used the installed Google Chrome executable. The first push failed because the empty local clone initialized as `master`; renamed it to `main` to match the workflow and retried. No website validation failures occurred.
- **Pending:** Initial push, deployment, and live URL verification. Full robot tests were not run because this change only publishes existing media.
- **Kept:** Website source and existing video files. The development repository is unchanged. This update does not constitute a new robot experiment.

- **Upload retry:** Two combined 169 MB pushes failed with HTTP 408, including an HTTP/1.1 buffered retry. The page and image-only initial push then succeeded. Uploading the six unchanged videos in separate commits before adding the deployment workflow.
- **Media batch 1/6:** Add `building_1_chenruiqiu.mp4` (29512485 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.
- **Media batch 2/6:** Add `building_2_dongxiayuan.mp4` (29430082 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.
- **Media batch 3/6:** Add `building_3_dongzhongyuan.mp4` (29397556 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.
- **Media batch 4/6:** Add `building_4_longbinlou.mp4` (29571821 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.
- **Media batch 5/6:** Add `building_5_puyuan.mp4` (29409352 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.
- **Media batch 6/6:** Add `building_6_xiayuan.mp4` (29453216 bytes); source/copy hash and local browser checks passed as recorded above. Deployment remains pending until all videos and workflow are pushed.

## 2026-11-17 — Enable GitHub Pages deployment

- **Changes:** Add the Pages workflow after all six media batches uploaded successfully. It publishes only `website/` and runs on website/workflow changes to `main` or manual dispatch. Set the repository description to the supplied paper title and its homepage to the project URL.
- **Validation:** All six separate video pushes succeeded. The exact source state passed local asset, hash, JavaScript, desktop/mobile browser, video metadata/playback, and screenshot checks recorded above. Workflow structure and publication path were reviewed against GitHub's static-site starter.
- **Pending:** First workflow execution and public URL/media verification. No new robot experiments or repository-wide tests were run. Configuration is retained.

## 2026-11-17 — Public deployment verified

- **Result:** The initial Pages workflow completed successfully in 28 seconds for source commit `d8ab09c69088f05383303302094b1e1723e21498`: https://github.com/zhechen003/Quad-Explorer/actions/runs/44093021583. The public project URL is https://zhechen003.github.io/Quad-Explorer/.
- **Validation:** The public homepage returned HTTP 200. Headless Chrome checks against the public URL passed at 1440 px desktop and 390 px mobile widths. All images and all six videos' metadata loaded; two videos actually played, and the second paused the first. Exact title, experiment navigation, single-column mobile layout, and absence of horizontal overflow passed. No browser errors or HTTP failures occurred. Live screenshots and verification results are kept separately from the published source.
- **Notes and scope:** GitHub emitted runner/action runtime deprecation notices, but all deployment steps passed. Only the website and existing experiment videos were published; robot source code, development history, and unrelated development materials were not uploaded. Authors, abstract, paper links, and citation information remain omitted as requested. No new physical experiments or full robot tests were performed. Website, media, and deployment configuration are retained.

## 2026-11-17 — Real-world experiment settings

- **Changes:** Add Experiment Settings above the six Building videos: Robot — Unitree GO2W; Onboard Computer — Jetson Orin NX 16GB; LiDAR — Livox MID-360S. Hardware information is supplied by the author. Display three columns on desktop and one column on mobile.
- **Validation:** Headless Chrome checks at 1440 px and 390 px confirmed all three entries, the expected column layouts, and no horizontal overflow. Inspected the settings screenshot; whitespace checks passed. No failures. This content/layout change does not require robot or video tests.
- **Publication and failures:** Initial deployment run `44093881708` failed with a GitHub Pages HTTP 502. Re-running its failed job produced duplicate `github-pages` artifacts and failed; its status watcher also encountered a transient TLS handshake timeout. Started a fresh manual workflow run without changing the workflow. Run `44094865294` succeeded for commit `ad4d892c12e309101ce71481ea76c2c194118517`: https://github.com/zhechen003/Quad-Explorer/actions/runs/44094865294. The public homepage returned HTTP 200 and contained all three hardware entries; the published stylesheet contains the new settings layout. Changes are retained and live. The development repository is unchanged.

## 2026-11-17 — Refresh experiment video layouts

- **Purpose and changes:** Replace the six Building videos with author-updated layouts, without re-encoding. Regenerate the six 28-second posters and use content-versioned video/poster URLs so refreshed pages request the new media. Prepare on a temporary branch and fast-forward main after all media uploads, producing one site deployment.
- **Validation:** All source/copy SHA256 hashes match. All six files are H.264/AAC at 2560 × 1080 and below 30 MB. Local browser checks passed for six metadata loads, actual playback of two videos and automatic pausing, desktop/mobile layouts, images and navigation, with no page errors. Versioned asset paths and whitespace checks passed; the updated Building 1 poster was visually checked. No failures. Source videos and the development repository are unchanged. No new physical experiments or robot tests.
- **Publication:** Uploading the unchanged video bytes separately to avoid the combined-upload timeouts observed in the initial site setup. Deployment and live verification pending.
- **Updated media 1/6:** `building_1_chenruiqiu.mp4`, 29509954 bytes, SHA256 `5d120e81bb3812602d54d3de12d247af60a5dd61a3ec2bc5d867f51042f3497a`; source/copy hash and local browser metadata check passed.
- **Updated media 2/6:** `building_2_dongxiayuan.mp4`, 29425440 bytes, SHA256 `2b280d0947ee7ea69fd4456e4daea59aae17dd8bc0f09819f43adc7355f6f9e8`; source/copy hash and local browser metadata check passed.
- **Updated media 3/6:** `building_3_dongzhongyuan.mp4`, 29394677 bytes, SHA256 `e6daa0d325ddb4612c04da82dfc4e7c5d38caa09ef0b81d22e6f89418b188541`; source/copy hash and local browser metadata check passed.
- **Updated media 4/6:** `building_4_longbinlou.mp4`, 29570563 bytes, SHA256 `41b722854763754113164b6f448153583ce0de7beddabc4fad1fa7f540eea671`; source/copy hash and local browser metadata check passed.
- **Updated media 5/6:** `building_5_puyuan.mp4`, 29407947 bytes, SHA256 `e724204ffcf1f3f672e0da76bd95ea6ba95414a43abca0cf493ff7db48a9e236`; source/copy hash and local browser metadata check passed.
- **Updated media 6/6:** `building_6_xiayuan.mp4`, 29457837 bytes, SHA256 `334aac0e57f8bc0adedd79ee5c9c1d8ae2e0ce89a086d7c962426058ba7d4fef`; source/copy hash and local browser metadata check passed.
- **Media references and posters:** All six separate video uploads succeeded. Commit the regenerated posters and content-versioned media URLs together, then fast-forward `main` for a single deployment. Local browser and asset checks above passed with this exact content.
- **Published and verified:** Pages run `44098866008` succeeded in 36 seconds for `b10b9b417b40c515a168231bab79e3da81ad13a2` (https://github.com/zhechen003/Quad-Explorer/actions/runs/44098866008). The public page references all six new media versions. Each live video has the expected new byte size and matches its local first 64 KB; all six live poster SHA256 hashes match. Live browser checks passed for desktop/mobile layouts, all six video metadata loads, two actual video playbacks and automatic pausing, images, and navigation, with no page errors or HTTP failures. Remote complete-video hashes were not downloaded; full source/copy hashes were checked locally. QA manifests, screenshots, and results are retained separately on SSD. No failures in this refresh; the development repository and its original media remain unchanged.

## 2026-11-17 — Improve video loading and recovery

- **Problem and evidence:** Author reports intermittent video loading failures. Each original is ~29 MB. Checked MP4 atoms: all originals already have metadata before video data. A live 64 KB range request returned HTTP 206, so no malformed-file or missing-range-support cause was established; the author's failing network was not reproduced.
- **Changes:** Generate six 1280 × 540 H.264/AAC inline previews with full source durations, 30 FPS, constrained video bitrate and fast-start metadata; total bytes fall from 176766418 to 77914033 (~55.92% smaller). Original 2560 × 1080 videos are retained behind Original 1080p links. Use click-to-load sources, release the previous source when switching, restore playback position, display loading/buffering status, and offer a cache-refreshed retry after errors or a 15-second wait. Version CSS/JS URLs and update the README. No hosting infrastructure changes.
- **Validation:** All six previews passed full audio/video decoding, duration/codec/resolution checks, and fast-start atom checks. Inspected a representative 28-second frame; the inline copy has visible compression, while original links retain prior quality. Browser integration checks passed: zero idle media requests, actual playback of all six previews, release of previous source, resume, and mobile layout. An injected network failure displayed Retry and then recovered actual playback. Simulated 1 Mbps / 200 ms conditions started the first preview in 2253 ms and played past 8 seconds; this is a local simulation, not a measurement on the author's connection. JS syntax, whitespace checks, and a focused player-code review passed.
- **Execution notes:** The first edit patch was rejected because delete/add operations targeted the same path; reapplied as an update successfully. No browser or media validation failures. Generated scripts, manifests, decode logs, screenshots and test results are kept separately on SSD. No new robot experiments or full project tests.
- **Publication:** Retain the changes. Upload previews in separate batches on a temporary branch, then fast-forward main once player and all media are present. Deployment and live checks pending.
- **Preview batch 1/3:** `building_1_chenruiqiu.mp4` (11997054 bytes, SHA256 `71be3e339d0fb94a1e782970f59fe38b5dcb7f663cafda813569c8b97c81e310`); `building_2_dongxiayuan.mp4` (12057082 bytes, SHA256 `d6e269fb54138163083b5aab3ccdb51f2a2ed11fafb599b0637f827b6dc1f504`). Full decoding and local playback passed as above.
- **Preview batch 2/3:** `building_3_dongzhongyuan.mp4` (12134370 bytes, SHA256 `3b7c4abce665442f995e4571f0eb4e75fdf0a9f94e585ec55cf5b866104af081`); `building_4_longbinlou.mp4` (17458284 bytes, SHA256 `706e4a0e40b164c94f26eef590068d4f3e834ee925528eac4e575c1171e99572`). Full decoding and local playback passed as above.
- **Preview batch 3/3:** `building_5_puyuan.mp4` (12133051 bytes, SHA256 `ca4394c22a59eed8bb30a5bfa20f722406079604962abae1a705ac209106f901`); `building_6_xiayuan.mp4` (12134192 bytes, SHA256 `3df782767763040e23bc0bdfa201cd5a0ce46a92cb5533d443d0d45134537f49`). Full decoding and local playback passed as above.
- **Player publication batch:** All preview uploads succeeded. Commit the player, versioned CSS/JS references, original-quality links, and README together; local playback/recovery/weak-network checks above passed against this exact player. The UI screenshot and preview frame were visually inspected.
- **Published and verified:** Pages run `44102127628` succeeded in 46 seconds for `de1b5fb0aab09bccf346264455a2b84b351bb421` (https://github.com/zhechen003/Quad-Explorer/actions/runs/44102127628). Against the public URL, all six previews played; initial idle media requests were zero; switching released the prior source; resume and mobile layout passed. An intentionally aborted first media request showed Retry and recovered on click. Under browser-simulated 1 Mbps / 200 ms conditions against the public site, first playback took 2357 ms and progressed beyond 8 seconds. This is simulated network verification, not proof of reliability on every user network. No browser page errors. Full SHA256 checks confirm all six original files are unchanged and the six previews match their verified encode outputs. Changes and QA results are retained. The development repository is unchanged.

## 2026-11-17 — Automatic original quality in fullscreen

- **Purpose and changes:** Author wants fast lower-resolution inline playback and automatic original 1080p quality in fullscreen. Add paired HD source URLs for all six players. Fullscreen events switch the same video element between 1280 × 540 preview and 2560 × 1080 original, preserving position, playing/paused state, playback rate, volume and mute. Exiting fullscreen restores the inline source. Retain click-to-load, previous-player release and retry; version the JS entry and update page guidance/README. Existing video files are unchanged.
- **Validation and fixes:** A focused review identified pending-switch state being lost on Retry; fixed it so an interrupted HD switch retains paused state, seek and playback rate after retry. The first browser test failed its seek assertion because the temporary Python static server does not serve byte ranges; tracing confirmed it could not seek even before switching. Stopped that server and repeated against real GitHub-hosted media with locally overridden page/player source, without publishing the test override. Actual desktop Chromium fullscreen tests then passed: 540p inline → 1080p fullscreen → 540p inline, paused/playing states, 12.5-second seek, 1.25× playback, volume/mute, rapid enter/exit, and a second player. An injected HD failure and Retry retained pause, 4-second seek and 1.5× playback. No idle video requests or browser page errors. JS syntax and whitespace checks passed; fullscreen screenshot inspected.
- **Scope and publication:** Native Safari fullscreen events are handled, but no physical iOS device was tested. No media re-encoding, robot experiment or full repository tests. QA source overrides, screenshots and results are kept separately on SSD. Retain changes; deployment/live verification pending. The development repository is unchanged.
- **Published and verified:** Pages run `44104175162` succeeded in 55 seconds for `e0dace41e4508d285a921755a3750abb327f185d` (https://github.com/zhechen003/Quad-Explorer/actions/runs/44104175162). Repeated the actual Chromium fullscreen tests against the public URL without local source overrides: 2560 × 1080 in fullscreen and 1280 × 540 after exit, playback/paused state, position, rate, volume/mute, rapid toggle, second player and injected HD failure retry all passed. Zero idle media requests and no browser page errors. No physical iOS/Safari device verification. Existing original and preview files remain unchanged; the change is retained and live.


## 2026-12-13 — Quad-Explorer 项目网站重设计与论文楼号同步

- 目的与实际修改：按用户要求重做项目网站的静态视觉风格，采用浅色背景、深色大标题、绿色点缀、留白和清晰分区，无新增动画或复杂交互。采用最新预印本的完整题名、Zhe Chen / Han Zheng / Yifan Zhang / Yudong Huang / Ming Yang / Tong Qin 六位作者、上海交通大学和通讯作者信息。标题下加入 arXiv / GitHub / Bilibili 标签；用户确认 arXiv 与 B 站尚未发布，因此标 Coming soon，GitHub 使用既有仓库。首部居中加入用户指定 Quad-Explorer_v5_50MB_original_resolution.mp4，方法区加入论文 pipeline.jpg 并支持点开原图，新增 lanweilou_final5_20MB_original_resolution.mp4 视觉辅助搜救区。沿用点击加载、单视频播放和全屏高清机制；主视频及搜救片使用用户原文件。README 同步页面内容及播放说明。
- 楼号与视频修改：论文 Building 1–6 依次为 longbinlou / xiayuan / dongzhongyuan / dongxiayuan / chenruiqiu / puyuan，对应旧视频编号 4 / 6 / 3 / 2 / 1 / 5；网页顺序、文字、尺寸、轨迹长度、探索时长、占据体积均采用最新预印本。用户进一步确认修改视频本身左侧栏，保留右侧画面与原剪辑。已阅读 20261117 原 render_videos.py 与 update_floors.py，沿用原 Instrument Sans 字体和面板绘制方法，从 final_demos/large 原高质量成片重新叠加六个静态面板及楼层数，生成高清版、行内预览和新封面；保留原动态进度、速度标记、右侧剪辑和音轨。原输入文件未覆盖。
- 已执行验证：桌面1440、平板768、手机390像素浏览器检查通过，无横向溢出；作者、资源标签、论文楼号顺序、全部图片、锚点导航、八段视频实际播放、单视频播放及全屏切换2560/1280像素通过，最终无网页异常或HTTP失败。JavaScript语法与 git diff --check 通过。六栋楼高清及预览共12个视频完整解码通过，分辨率、帧数、帧率、时长与源片核对通过，12份音频流SHA256与源片一致；六个28秒抽帧的静态面板像素误差检查通过，已目视检查六栋楼合图及桌面/手机页面。主视频和搜救文件复制前后SHA256一致。
- 过程与未验证项：首轮只替换标题的临时编码已被最终从原母版重绘的版本替代；素材仍在改写时启动的首轮浏览器播放检查有一次45秒超时，待最终编码全部完成后重跑全部八段实际播放通过。未逐帧人工审查、全程审听或执行机器人/ROS/仿真测试；本次是网站与既有录像编辑，不代表新实机实验。
- 位置与保留：实际网站仓库 /home/ubuntu/ssd1/boundary_map_artifacts/workspaces/Quad-Explorer/，静态内容 website/；制作脚本、原设计复用记录、面板、抽帧、桌面/手机截图及 page-verification.json / media-verification.json / sidebar-render-results.json 均保存在 SSD /home/ubuntu/ssd1/boundary_map_artifacts/website_qa/Quad-Explorer/redesign-20261213/。保留本批修改和产物，公开网站部署待完成后补记。

- 发布分批记录：Update Building 1 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Update Building 2 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Update Building 3 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Update Building 4 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Update Building 5 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Update Building 6 video sidebar to match paper；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Add project overview film；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布分批记录：Add vision-assisted search and rescue film；该批文件已通过上列本地播放/媒体验证，随对应日志提交到网站准备分支，待全部媒体推送后统一发布。

- 发布与线上验证：已分批推送全部修改媒体，并将网站准备分支快进到 main；部署源提交 87852def5b4473e4b64e37bce8b065776b80a85b，GitHub Pages 工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49112264328 成功。公开地址 https://zhechen003.github.io/Quad-Explorer/ 。线上1440/768/390像素布局、六位作者、资源标签、楼号顺序、全部图片、锚点、八段视频实际播放、自动单视频播放、全屏高清切换全部通过，浏览器未记录网页异常或HTTP失败；截图及结果存上述 QA 目录 live/。补充的 Python urllib 逐文件远端字节/哈希抽查因 SSL EOF 握手失败未完成，不计为通过；本地完整媒体验证与公开浏览器播放验证已通过。GitHub 查询工具第一次使用的参数名不符，改用 repo_full_name/commit_sha 后成功读取部署结果。最终保留已发布网站、全部制作/验证记录和本条日志；未进行新的机器人实验。


## 2026-12-13 — 网站改用论文 Abstract、删除说明文字并放大字体

- 目的与实际修改：按用户反馈，删除原 The idea 区全部文案并替换为最新预印本 main.tex 的完整 Abstract 原文；导航同步为 Abstract。删除各 section 的编号小标题、说明段落、方法步骤补充说明、视频/流程图图注、统计宣传栏、搜救补充描述及六栋楼的场地名称和描述；删除作者上标及相应脚注，保留作者和单位。保留必要实验数据、资源状态及操作按钮。
- 可读性：保留网页文字在1920×1080下至少20 CSS px，Abstract为24px、作者24px、章节标题48px、建筑标题与实验数值30px。页面最大宽度1536px；探索视频从双列改为每行一个大幅播放器，使既有视频内侧栏随画面放大。手机端保留16px以上操作文字和20px摘要，数据改为单列。视频源文件和既有剪辑未修改，沿用现有播放器。
- 已执行验证：原文逐字对比确认 Abstract 与预印本完全一致；已删除区块/图注/建筑名称元素数量为0。1920×1080实测保留网页文字无小于20px项、视频宽1534px、单列；1920/1440/390px均无横向溢出，图片加载、Abstract导航及实际视频播放通过，无网页异常。已目视查看1920×1080摘要及建筑视频截图；git diff --check通过。初次HTML写出多一个末尾空行，检查提示后已修正并复查通过。未重跑媒体解码或机器人测试，因本批仅改HTML/CSS。
- 产物与保留：制作脚本、check.cjs、verification.json及页面截图存SSD /home/ubuntu/ssd1/boundary_map_artifacts/website_qa/Quad-Explorer/abstract-readable-20261213/；网站仓库 /home/ubuntu/ssd1/boundary_map_artifacts/workspaces/Quad-Explorer/。保留本批修改和日志，发布结果随后补记。

- 已发布并验证：网站提交7bf9e830d2d19f8d2e41cf349adb07ded7ed3466，Pages工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49113078925 成功；公开页面1920/1440/390px摘要原文、说明/建筑名称移除、至少20px桌面网页文字、单列大视频、图片、导航和实际播放全部通过，结果与截图存同目录live/。保留已发布修改及本日志。


## 2026-12-13 — 缩小视频窗口并恢复探索视频双栏

- 修改：按用户反馈，将主视频和搜救视频最大宽度从1536px缩为居中1100px；六栋楼探索视频在桌面恢复双栏、间距30px，900px及以下保留单栏；保留现有放大字体、论文Abstract、精简文案及视频文件。更新CSS版本参数。
- 验证：1920×1080与1440×1080下实测主视频/搜救窗口均1100px，探索视频双栏、单卡宽753/657px，摘要仍24px；390px下单栏354px，无横向溢出。已目视检查1920截图，git diff --check通过。仅改HTML/CSS，未重跑媒体解码、机器人或完整播放器测试。
- 产物与保留：定向布局检查及截图存SSD /home/ubuntu/ssd1/boundary_map_artifacts/website_qa/Quad-Explorer/compact-videos-20261213/；保留本批修改和日志，部署随后补记。

- 发布完成：提交af15271e5a6b701cd620b4d5d24c265821411a12，Pages工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49113497108 成功；线上1920/1440/390px定向布局复测全部通过，尺寸/双栏/手机单栏与本地一致，无横向溢出；保留已发布版本，线上截图及verification.json存同目录live/。


## 2026-12-13 — 修复视觉搜救视频只有播放时间推进、画面不动

- 问题复现与原因：用户指定输入 website/video/lanweilou_final5_20MB_original_resolution.mp4。该文件SHA256与网站原引用文件完全一致（7e5446f1f8bc3433a0b0c3f01d4251495b0f63ce0e69e2e623bf88be3fbc6db4），实际编码HEVC/AAC。Chrome复现播放时间3.0166秒、readyState=4，但videoWidth=0、totalVideoFrames=0、webkitDecodedFrameCount=0，确实没有解码画面。此前只检验时间推进的测试不足以覆盖这个故障，不将其当作画面正常的证据。
- 修改：直接从用户指定原文件转为H.264/yuv420p网页版本 website/video/lanweilou_final5_web_h264.mp4，保留2560×1080、30fps、4351帧及原AAC音轨，启用faststart；输出28651263字节。只将搜救播放器的行内和全屏URL改为新文件，并加新版本参数；原输入及其既有网页副本、其他视频、布局、播放器脚本不改。
- 验证：新文件完整解码无错误，分辨率/帧率/帧数与源文件完全一致，视频轨时长145.033333秒一致，AAC流SHA256一致；git diff --check通过。Chrome真实播放到25.179和27.196秒，解码帧数765→820，宽高2560×1080，两时刻画面像素SHA256不同，证明画面持续更新。初次用seek截帧在本地简单HTTP服务器中回到了片头，已改为快放推进至25秒再恢复原速，最终截图时间和场景检查通过。
- 产物与保留：输入不覆盖，新网页文件在SSD网站仓库；before.json、media-verification.json、motion-verification.json、两帧截图及定向检查脚本保存 /home/ubuntu/ssd1/boundary_map_artifacts/website_qa/Quad-Explorer/rescue-playback-20261213/。保留本次修改与日志，线上发布随后补记；没有机器人/仿真测试或新搜救实验。

- 已发布并验证：提交426783481a59e9ec2d544c0d1c4ce7cd1c6a65d7，Pages工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49114523406 成功。公开页面搜救播放器已实际请求新H.264文件；25.194→27.213秒解码帧772→821，视频宽高2560×1080，两帧画面像素哈希不同且无网页异常，证实线上画面持续变化。结果与两帧截图保存在同目录live/；保留已发布修复。


## 2026-12-15 — 更新项目网站 arXiv 链接

- 修改：按用户提供的 https://arxiv.org/abs/2612.20830，将标题下 arXiv Coming soon 占位标签改为可点击链接，沿用现有资源按钮样式并在新标签页打开；README同步链接状态，Bilibili保留Coming soon。
- 验证：已打开arXiv页面核对论文标题及作者；定向HTML检查确认链接地址、可点击状态、新标签页属性及唯一剩余的待发布标签，git diff --check通过。仅链接/文档修改，没有运行代码、视频或机器人测试。
- 保留：保留本批修改和日志；发布后补记线上结果。

- 发布结果：提交36c299742eb01ccb79aef9bd3e3fdecda230420c，Pages工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49521093773 成功。Web读取工具无法访问带版本参数的项目页，改用curl读取公开页面并定向解析HTML，已确认arXiv按钮实际指向用户提供的论文链接且不再显示Coming soon。保留已发布修改。


## 2026-12-15 — 更新项目网站 Bilibili 视频链接

- 修改：按用户提供的视频BV1RXC1z1EBt，将标题下Bilibili Coming soon占位标签替换为可点击链接 https://www.bilibili.com/video/BV1RXC1z1EBt/ ，省去分享URL的追踪参数，沿用资源按钮样式并在新标签页打开；README同步状态。
- 验证：定向HTML检查确认Bilibili链接、按钮文字及新标签页属性，arXiv链接保留，无待发布标签；git diff --check通过。Web读取工具无法访问B站页面，未声称已核验平台内的视频内容；使用用户明确提供的视频地址。仅链接/文档修改，没有运行代码、媒体或机器人测试。
- 保留：保留本批修改和日志，发布结果随后补记。

- 发布结果：提交4c1e053d56456afe8b5c05c3448f2b5ac7c7ca73，Pages工作流 https://github.com/zhechen003/Quad-Explorer/actions/runs/49540038682 成功；curl读取公开页面并解析HTML，确认Bilibili按钮已指向BV1RXC1z1EBt且不再显示Coming soon，现有arXiv按钮链接保留。保留已发布修改及日志。
