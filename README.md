# GracemeriaRecomp 简体中文语言包

将已有的《皇牌空战 6》简体中文资源适配到 GracemeriaRecomp 的语言包格式。适用于 Windows 电脑和运行 Windows 的掌机。

## 下载与安装

1. 打开 [GracemeriaRecomp-zh-CN.zip](./GracemeriaRecomp-zh-CN.zip)，点击下载原始文件。压缩包约 195 MB。
2. 退出游戏，把 ZIP 解压到 AceCombat6.exe 所在的目录。确认路径如下：

   ```text
   游戏目录/
   ├── AceCombat6.exe
   └── localization/
       └── zh-cn/
           ├── language.toml
           └── packages/
   ```

3. 启动游戏，按 **F4 → Game → Language**，选择 **Simplified Chinese**，然后退出并重新启动游戏。

## 配音与字幕

- **日语配音 + 中文字幕**：保持语言为 **Simplified Chinese**，打开 **Force Japanese Audio**，然后重启。游戏内语音／字幕选项请选择带中文字幕的档位。
- **英语配音 + 中文字幕**：保持语言为 **Simplified Chinese**，关闭 **Force Japanese Audio**。
- 若语言菜单里没有 **Simplified Chinese**，检查 ZIP 是否被解压到额外的一层目录。正确路径是 AceCombat6.exe 同级目录下的 localization/zh-cn/language.toml。
- 如需卸载，退出游戏，将 localization/zh-cn 移出游戏目录，再在下次启动时选择所需语言。

## 测试范围

Windows 版 v1.1.2 和 v1.1.4 均通过 44 个替换包的加载测试。v1.1.4 已核对中文主菜单、战役选单和引擎内开场字幕，也实测了日语语音的开场字幕重定时。独立剧情影片的播放和完整战役覆盖尚未实测。

ZIP 的 SHA-256 为 `36854351c2f9ea1739b5ea5891e2b5e2a01fddb065241b3debe7c85a62b7a7b9`。

## 分工与来源

**Codex 负责文件部分**，包括整理和比对已有汉化资源、适配语言包目录、校验、打包及安装验证。汉化文本与字库来自已有汉化资源。运行时由 [GracemeriaRecomp 项目](https://github.com/Dipshet/GracemeriaRecomp) 提供。
