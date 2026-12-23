# 苏诚然 · Technical Designer Portfolio

轻色、响应式的中文作品集网站。包含 5 个项目、6 条项目视频，支持编辑项目与 Feature、新增项目、更新封面及导入/导出 JSON 内容。

## 使用

1. 将整个文件夹保存在同一位置，双击 `index.html` 浏览。建议通过本地服务器运行以获得更稳定的视频加载：在此文件夹运行 `python -m http.server 8000`，打开 `http://localhost:8000`。
2. 点击页面右上角 **编辑模式**。可修改介绍文字、项目信息、技术标签、封面路径、视频路径；可以新增项目或 Feature。
3. 编辑结果自动存入当前浏览器的 `localStorage`，**不会自动更改原始 HTML/JS 文件**。点击编辑面板的“导出内容 JSON”进行备份。更换浏览器或清理缓存可能会丢失未备份编辑。
4. 在正式发布时，若希望所有访问者看到已编辑的默认内容，可修改 `app.js` 顶部的 `INITIAL` 对象，或者进一步将导出的 JSON 文件设为默认加载数据。浏览器中的编辑默认仅自己可见。
5. 新增视频放进 `assets/videos/`，在编辑器中填入 `assets/videos/文件名.mp4`。新增封面放进 `assets/posters/`，填写文件相对路径。临时上传的封面保存在浏览器本地，不会写入网站文件夹。
6. 网站是纯 HTML/CSS/JS，可发布到 GitHub Pages、Netlify、Vercel 等静态网站服务。外部字体需联网加载；断网时自动回退系统字体。

## 目前待补充 / 待核实

- 个人照片：不在网站中展示，视觉区域改为抽象设计装饰
- Dandy 项目封面与演示视频
- Github、LinkedIn、在线简历链接
- TwoSide 日期：原简历写成 `2026.3 - 2025.5`，本作品集暂以 `2026.03 — 2026.05（待核对）` 展示
- 其他想增加的项目、Demo、团队职责及可公开展示的开发过程图

## 视频对应关系

- TwoSide.mp4 → `assets/videos/twoside.mp4`（完整流程）
- HealthBar.mp4 → `assets/videos/healthbar.mp4`（DreamCatchers / HUD）
- teleport(1).mp4 → `assets/videos/teleport.mp4`（DreamCatchers / Teleport）
- voicelight.mp4 → `assets/videos/voicelight.mp4`（DreamCatchers / Voice-light）
- dungeon.mkv → `assets/videos/dungeon.mp4`（反馈感游戏原型）
- creative project.mp4 → `assets/videos/music.mp4`（音乐互动展览）

注：网站视频是为了降低页面体积而重新编码的展示版本，原始高清文件请自行保留。

## V2 更新（2026-12）

- 主题换为柔和天蓝色，背景与标题使用缓慢的呼吸渐变；尊重系统“减少动态效果”设置。
- **点击定位编辑**：点击右上角「编辑模式」，再点击「返回页面，选择要改的内容」。页面蓝色虚线框代表可编辑区域；点击姓名、简介、项目或者 Feature 即可打开并定位对应输入框。编辑时可以随时关闭面板查看全页面。
- 项目筛选：全部 / Unreal Engine / Unity / AI & Gameplay。
- Feature 视频右上角「放大观看」按钮可在全屏遮罩中播放，Esc 关闭。
- 顶部阅读进度条以及滚动后出现的「返回顶部」按钮。
- 所有原有项目、六条视频和浏览器本地保存 / JSON 导入导出均保留。

**注意**：编辑模式中的文字修改储存在**当前浏览器**本地，不会自动改写 ZIP 内的默认文字；跨电脑迁移请通过导出/导入 JSON。新增视频请复制到 `assets/videos/` 并填写相对路径。建议用 VS Code Live Server 或本地 HTTP 服务打开。


## V3 更新（个人信息）
- V4 已移除网站展示的个人照片及照片上传字段，About 区域以天蓝色抽象设计视觉替代。
- GitHub： https://github.com/Su-61
- LinkedIn： https://www.linkedin.com/in/chengran-su-2a8589436
- 中文简历 PDF： `assets/resume_SUCHENGRAN.pdf`，点击网站“下载简历 PDF”。
- 旧版本浏览器缓存中的个人照片数据不会显示在新版页面中；其他项目编辑尽量保留。
- 项目封面在编辑模式中新上传时仍是浏览器临时图片；要永久发布请使用网站资源路径。


## V4 更新（无个人照片版）

- 已删除个人照片显示、上传入口以及 `assets/images/portrait.webp`，不会随网站部署个人照片。
- About 区域换为简洁的天蓝色字母/轨道视觉，保留原有文字、学历和动画布局。
- 五个项目、六条视频、GitHub、LinkedIn、PDF 简历及项目编辑功能均保留。


## V5 更新
- “关于我”彻底移除原照片位置与替代装饰块，改为全宽双栏文字介绍及横向教育背景信息；手机端自动改为单栏。
- 保留已有视频、项目、编辑模式与链接。
