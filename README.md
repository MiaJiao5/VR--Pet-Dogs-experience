# Golden Retriever 360° VR Experience (Meta Quest 3 / 3S)

An interactive 360° WebXR behavioral study experience built with A-Frame for **Meta Quest 3 / Quest 3S** and desktop/mobile browsers.

---

## 🔗 Quick Links / 常用链接

| Purpose / 用途 | URL / 链接 |
| :--- | :--- |
| **Participant Test Link (Clean UI / 受试者测试链接)** | https://miajiao5.github.io/VR--Pet-Dogs-experience/ |
| **Test with Custom Participant ID (指定受试者编号)** | https://miajiao5.github.io/VR--Pet-Dogs-experience/?pid=P01 |
| **Admin Data Dashboard & CSV Export (后台查看与下载数据)** | https://miajiao5.github.io/VR--Pet-Dogs-experience/?admin=1 |

> **Tip / 提示**：受试者测试链接与 `?admin=1` 后台共用同一个静态网页和本地存储（`localStorage`）。请在**同一台设备的同一个浏览器**中先用普通链接完成测试，再打开 `?admin=1` 查看和下载该受试者的数据。

---

## ✨ Key Features / 核心功能

- **4K 360° Seamless Living Room & Panoramic Videos**：4K 360° 客厅全景与两段 1080P 超分全景互动视频（`摸摸头 / Pet Head`、`摸摸爪子 / Touch Paw`）无缝融合在单一球面上，零边框、零接缝。
- **Dual Mode (VR & 2D)**：
  - **Meta Quest 3 / 3S VR 模式**：支持 360° 自由转头环绕观看，搭载半透明真实蒙皮 `.glb` 裸手追踪（支持指尖直接戳、拇指食指捏合及手柄兜底）。
  - **电脑 / 手机 2D 模式**：同样使用 360° 球面播放，进入视频后自动回正并锁定视角禁止拖拽，播完返回客厅恢复视角移动。
- **Preload & Synced Audio**：进入选项前自动并行预加载两段视频进本地缓存（支持断点兜底），播放时同步从头播放配套增益音频。
- **Built-in Behavioral Data Logger**：静默记录每次交互的位置、时长、交互方式、头部朝向与完整碰触序列（`Sequence`）。

---

## 📊 Single-Participant Experiment & Data Export / 实验与数据导出流程

### In Meta Quest 3 / 3S（头显端）
1. 在 Quest 浏览器中将上方**「受试者测试链接」**和**「`?admin=1` 后台链接」**分别收藏为书签。
2. 给受试者打开普通测试链接 → 点击 **「进入 VR 模式」** 开始体验（界面完全干净，无任何后台按钮）。
3. 测完后退出 VR 回到 Quest 浏览器 2D 窗口，点开 **`?admin=1`** 书签：
   - 直接在页面上查看**顶部单人汇总卡片**、**完整碰触顺序（`touchSequence`）**和 **15 列明细表**。
   - 点击 **「⬇ 下载 CSV 表格」**：文件会自动保存到头显本地 `Download` 文件夹（如 `vr_dog_P01_20261231_1315.csv`），全部测完后用 Type-C 线连电脑即可拷出用 Excel 打开。
   - 或点击 **「📋 一键复制表格」**：直接粘贴到文档/邮箱/聊天工具。
   - 点击 **「🧹 清空并开始下一位」**：确认后清空当前记录，编号自动顺延（`P01` → `P02`）并跳回干净测试页。

### On Desktop（电脑端）
- 同样可打开 `?admin=1` 查看并下载；在测试页面直接按键盘 **`E` 键** 也可一键导出当前 15 列 CSV。

---

## 📋 Exported CSV Columns & Units / 导出表头与单位说明

| Column | Description / 含义 | Unit / Format |
| :--- | :--- | :--- |
| `participantId` | 受试者编号（自动顺延 `P01`, `P02`… 或 `?pid=` 指定） | string |
| `mode` | 体验模式 | `VR` / `2D` |
| `trial` | 本次体验第几次碰触 | `count` |
| `choice` | 碰了哪里 | `head` / `paw` |
| `inputMethod` | 交互方式 | `poke` / `pinch` / `controller` / `mouse` |
| `handUsed` | 使用哪只手 | `left` / `right` / `none` |
| `hoverDuration_s` | 悬停/瞄准按钮持续多久才触发 | `s` |
| `hesitationTime_s` | 选项出现后犹豫了多久才做出选择 | `s` |
| `watchDuration_s` | 该次视频实际观看了多久（播完或中途退出均准确记录） | `s` |
| `completedVideo` | 是否完整看完该段视频 | `true` / `false` |
| `sequenceSoFar` | 截至本次的碰触顺序（Sequence） | e.g. `head > paw` |
| `headYaw_deg` | 触发瞬间头部水平角度 | `deg` |
| `headPitch_deg` | 触发瞬间头部上下俯仰角度 | `deg` |
| `sessionElapsed_s` | 从打开网页到本次交互结束的累计停留时长 | `s` |
| `localTime` | 本地触发时间 | `YYYY-MM-DD HH:mm:ss` |

---

## 💻 Local Preview / 本地预览

```bash
python -m http.server 8080
```

- Test page: `http://localhost:8080/`
- Admin dashboard: `http://localhost:8080/?admin=1`
