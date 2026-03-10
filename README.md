# WeChat Moments Post Skill

用于在 Windows 桌面端微信自动发布朋友圈：打开独立朋友圈窗口、定位发布入口、选择图片、粘贴文案、点击发表并做基础校验。

**目录结构**
- `wechat-moments-post/`：Skill 本体
- `wechat-moments-post/scripts/`：自动化脚本
- `wechat-moments-post/references/`：流程说明

**必填配置**
- `WECHAT_EXE`：微信桌面端可执行文件路径（示例：`C:\Program Files\Tencent\Weixin\Weixin.exe`）
- `WECHAT_MOMENTS_IMAGE`：要发布的图片完整路径（示例：`C:\path\to\image.png`）
- `WECHAT_MOMENTS_CAPTION`：朋友圈文案

**可选配置**
- `WECHAT_MOMENTS_TMP`：临时截图输出目录（默认系统临时目录下 `wechat_moments`）
- `WECHAT_MOMENTS_VERIFY`：OCR 校验关键词，逗号分隔（不填则用文案首尾片段做弱校验）

**使用流程（示例）**
1. 打开微信并完成登录
2. 打开独立朋友圈窗口
3. 执行脚本：先 `relaunch_wechat_open_moments.py`，再 `sweep_publish_icons_fast.py`
4. 选择图片：执行 `select_image_fullpath_now.py`
5. 发布文案：执行 `publish_with_caption_verify.py`
6. 若仍停留编辑页，可再运行 `click_publish_ocr.py`

**打包为 .skill**
使用 OpenClaw 的打包脚本：
```
python path\to\package_skill.py wechat-moments-post
```
也可将 `wechat-moments-post/` 目录压缩为 zip 并改后缀为 `.skill`。

**免责声明**
自动化操作需遵循微信使用规范与本地法律法规，风险自负。
