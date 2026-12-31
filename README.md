# Golden Retriever 360° VR Experience (Meta Quest 3 / 3S)
# 金毛 360° VR 互动体验（Meta Quest 3 / 3S）

An interactive 360° WebXR behavioral study experience built with A-Frame for **Meta Quest 3 / Quest 3S** and desktop/mobile browsers.  
这是一个基于 A-Frame 构建的 360° WebXR 互动行为实验体验，支持 **Meta Quest 3 / Quest 3S 头显** 以及电脑/手机浏览器。

---

## 🔗 Quick Links / 常用链接

| Purpose (EN) | 用途（中文） | URL |
| :--- | :--- | :--- |
| **Participant Test Link (Clean UI)** | **受试者测试链接（干净界面）** | https://miajiao5.github.io/VR--Pet-Dogs-experience/ |
| **Test with Custom Participant ID** | **指定受试者编号测试** | https://miajiao5.github.io/VR--Pet-Dogs-experience/?pid=P01 |
| **Admin Data Dashboard & CSV Export** | **后台数据查看与 CSV 下载** | https://miajiao5.github.io/VR--Pet-Dogs-experience/?admin=1 |

> **Note:** Both the participant URL and the `?admin=1` dashboard are served from the same static `index.html` and share the browser's persistent `localStorage`. Always open `?admin=1` in the **same browser on the same device** used for testing to view and download that participant's data.  
> **提示：** 受试者测试链接与 `?admin=1` 后台共用同一个静态 `index.html` 与浏览器持久化本地存储（`localStorage`）。请在**同一台设备的同一个浏览器**中完成测试后，再打开 `?admin=1` 查看并下载该受试者的数据。

---

## ✨ Key Features / 核心功能

- **4K 360° Seamless Living Room & 1080P Panoramic Videos**  
  Seamlessly blends a 4K 360° living room panorama with two 1080P upscaled panoramic interaction videos (`Pet Head` / `Touch Paw`) on a single sphere — zero screen borders and zero seams.  
  **4K 360° 无缝客厅与 1080P 全景互动视频**：将 4K 360° 客厅全景与两段 1080P 超分全景互动视频（`摸摸头 / Pet Head`、`摸摸爪子 / Touch Paw`）无缝融合在同一球面上，无边框、无接缝。

- **Dual Mode (VR & 2D)**  
  - **Meta Quest 3 / 3S (VR Mode):** Full 360° free head-turning during playback, with semi-transparent smooth-skin `.glb` bare-hand tracking (supports direct fingertip poke, thumb-index pinch, and controller fallback).  
  - **Desktop / Mobile (2D Mode):** Uses the same 360° sphere playback, automatically centers and locks the camera view during video playback (disabling drag), and restores look controls upon returning to the living room.  
  - **双模式自适应（VR 与 2D）**：Quest 3 / 3S 进入 VR 后可 360° 自由转头观看，搭配半透明真实皮肉 `.glb` 裸手追踪（支持指尖戳、捏合与手柄兜底）；电脑/手机 2D 端播放视频时自动回正并锁定视角禁止拖拽，播完返回客厅后恢复视角移动。

- **Preloading & Synced Audio**  
  Preloads both videos in parallel into memory and Cache API before showing choices, and plays paired boosted MP3 audio in sync from `0s` every time a video opens.  
  **开场预加载与配套声画同步**：选项出现前自动并行预加载两段视频进本地缓存，每次打开视频均从 0 秒同步播放配套增益音频。

- **Bilingual Behavioral Data Logger & Admin Dashboard (`?admin=1`)**  
  Silently records touch target, interaction method, hand used, hover/hesitation/watch durations, head orientation, and full touch sequence. The `?admin=1` dashboard includes a top-right **EN / 中文** language switcher.  
  **中英文双语行为数据记录与后台面板（`?admin=1`）**：静默记录碰触位置、交互方式、使用手、悬停/犹豫/观看时长、头部朝向与完整碰触顺序；`?admin=1` 后台右上角支持一键切换 **English / 中文**。

---

## 📊 Experiment & Data Export Workflow / 实验与数据导出流程

### Meta Quest 3 / 3S (VR Headset / 头显端)
1. **Bookmark both links** in Meta Quest Browser: the clean participant test URL and the `?admin=1` dashboard URL.  
   在 Quest 浏览器中分别收藏**受试者测试链接**和 **`?admin=1` 后台链接**。
2. **Run a participant:** Open the clean participant URL and click **Enter VR** (no admin buttons are visible to the participant).  
   **开始测试：** 打开普通测试链接并点击 **进入 VR 模式**（受试者界面完全干净，无任何后台按钮）。
3. **Inspect & export after the session:** Exit VR back to the 2D Quest Browser window and open your **`?admin=1`** bookmark:  
   **测完查看与导出：** 退出 VR 回到 Quest 浏览器 2D 窗口，点开 **`?admin=1`** 书签：
   - Use the top-right **🌐 English / 🌐 中文** button to switch dashboard language.  
     点击右上角 **🌐 English / 🌐 中文** 切换后台显示语言。
   - Review the **Summary Cards**, **Touch Sequence**, and full **15-column Detail Table** directly in the browser.  
     直接在页面上核对**顶部汇总卡片**、**完整碰触顺序**与 **15 列明细表**。
   - Click **⬇ Download CSV** to save the file (e.g., `vr_dog_P01_20261231_1315.csv`) to the headset's local `Download` folder (transfer to PC via USB-C to open in Excel / SPSS / R).  
     点击 **⬇ 下载 CSV 表格**，文件将自动保存到头显本地 `Download` 文件夹（全部测完后用 Type-C 线连电脑拷出，用 Excel / SPSS / R 打开）。
   - Or click **📋 Copy Table** to copy tab-separated rows to the clipboard.  
     或点击 **📋 一键复制表格**，直接粘贴到文档/邮箱/聊天软件。
   - Click **🧹 Reset & Next** to clear the current participant's data, auto-increment the ID (`P01` → `P02`), and jump back to the clean test page.  
     点击 **🧹 清空并开始下一位**，确认后清空当前记录、编号自动顺延（`P01` → `P02`）并跳回干净测试页。

### Desktop (2D Browser / 电脑端)
- Open `?admin=1` to view and download data, or press the **`E`** key directly on the test page to download the 15-column CSV.  
  电脑端同样可打开 `?admin=1` 查看并下载；在测试页直接按键盘 **`E` 键**也可一键导出 15 列 CSV。

---

## 📋 Exported CSV Columns & Units / 导出表头与单位说明

| Column | Description (EN) | 含义（中文） | Unit / Format |
| :--- | :--- | :--- | :--- |
| `participantId` | Participant identifier (auto-incremented `P01`, `P02`… or via `?pid=`) | 受试者编号（自动顺延或 `?pid=` 指定） | string |
| `mode` | Experience mode | 体验模式 | `VR` / `2D` |
| `trial` | Sequential touch number within the session | 本次体验第几次碰触 | `count` |
| `choice` | Target interacted with | 碰触位置 | `head` / `paw` |
| `inputMethod` | Interaction input type | 交互方式 | `poke` / `pinch` / `controller` / `mouse` |
| `handUsed` | Hand used to trigger interaction | 使用哪只手 | `left` / `right` / `none` |
| `hoverDuration_s` | Time spent hovering/aiming on the card before triggering | 悬停/瞄准按钮持续时长 | `s` |
| `hesitationTime_s` | Time from choices appearing until a selection was made | 选项出现后犹豫时长 | `s` |
| `watchDuration_s` | Actual video watch duration (recorded on completion or early exit) | 该次视频实际观看时长 | `s` |
| `completedVideo` | Whether the video finished playing to the end | 是否完整看完该段视频 | `true` / `false` |
| `sequenceSoFar` | Cumulative touch sequence up to this trial | 截至本次的碰触顺序（Sequence） | e.g. `head > paw` |
| `headYaw_deg` | Head horizontal yaw angle at trigger moment | 触发瞬间头部水平角度 | `deg` |
| `headPitch_deg` | Head vertical pitch angle at trigger moment | 触发瞬间头部上下俯仰角度 | `deg` |
| `sessionElapsed_s` | Total elapsed time from page open to end of this trial | 从打开网页到本次结束的累计停留时长 | `s` |
| `localTime` | Local timestamp when triggered | 本地触发时间 | `YYYY-MM-DD HH:mm:ss` |

---

## 💻 Local Preview / 本地预览

Run a local HTTP server from the repository root (在仓库根目录启动本地静态服务):

```bash
python -m http.server 8080
```

- Participant test page (受试者测试页): `http://localhost:8080/`
- Admin data dashboard (后台数据面板): `http://localhost:8080/?admin=1`
