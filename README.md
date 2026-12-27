# Breath of Death VII: The Beginning 简体中文汉化补丁

**v1.0.0 正式首发｜Steam Windows 原版**

本项目为《Breath of Death VII: The Beginning》非官方简体中文汉化补丁（不适用于重制版 Reanimated）。游戏需由玩家通过合法渠道取得。补丁保留原配音、音乐、原始剧情和游戏逻辑。

## 下载

- [v1.0.0 正式发布](https://github.com/newbility/Breath_of_Death_VII_CN/releases/tag/v1.0.0)
- [汉化补丁 ZIP](https://github.com/newbility/Breath_of_Death_VII_CN/releases/download/v1.0.0/BOD7_zh-Hans_1.0.0_Steam_25887.zip)
- [SHA-256 校验文件](https://github.com/newbility/Breath_of_Death_VII_CN/releases/download/v1.0.0/BOD7_zh-Hans_1.0.0_Steam_25887.zip.sha256)

## 兼容性与范围

- Steam Windows 原版，App ID **107300**，Build **25887**。安装器通过 21 份原文件的准确大小与 SHA-256 判别版本，未知版本、其他平台及 Reanimated 未验证。
- 包括剧情文字、选项、主菜单、技能及装备、地图地点、战斗及结算、存档预览、界面图字和开场字幕等已完成部分；开场原片中内嵌英文仍可见，保留原片，并另加中文显示字幕。
- 字体采用 Fusion Pixel Font 12px 为主，必要位置按已审原版布局处理，保留原字体和游戏数值的必要部分。
- v1.0.0 沿用已实测的 P258 载荷及原安装器，未重译、未重新编译安装器或更改游戏文件内容。

## 安装与恢复

1. 退出游戏，将 ZIP 完整解压后运行 `Install-BOD7-ZH-P258.exe`（本工具为本地构建的非官方未签名图形安装器）。
2. 选择包含 `BoDVIIPC.exe` 和 `Content` 的原游戏安装目录，不要选择存档目录；先点“检查状态”，验证匹配的原始文件。
3. 通过后点“安装”，等待全部目标校验成功，再通过 Steam 启动游戏。安装器不会自动启动游戏、安装运行库或提升权限。建议至少预留 **128 MiB** 磁盘空间。
4. 恢复时先退出游戏，使用同一安装器选择同一目录，执行“恢复原版”；若安装中断，先检查状态，按界面明确提供的“恢复中断事务”操作。请勿手工混合或覆盖未知版本的文件。
5. 请保留游戏目录中的 `.BOD7-ZH-25887` 备份/恢复目录，直至成功完成卸载与恢复。不要删除或修改正式存档，建议安装前备份重要存档。本补丁不主动迁移存档、改写 Steam 配置或更改玩家存档目录。

安装失败时请保留原始备份、提供安装器的实际状态提示和对应游戏版本；勿上传个人存档或含个人信息的日志。

## 验收边界

- 用户已确认 P258 汉化补丁实际游戏测试通过，提供开场字幕、标题、菜单/地图及战斗四张实机截图。
- 独立发布复核验证实际安装的 **35/35** 个汉化目标哈希，以及 **21/21** 份原始恢复备份哈希均准确。
- 静态验收包括 13 项原版显示投影、288 个原版方法的结构比对、16 个 PE 属性，以及原版 152 项媒体等资源保留证据。范围以项目记录为准，不等于所有游戏分支均实机遍历。
- 同一安装器的 35 项模拟目标和 12 次中断恢复均通过；实际恢复原版和 Steam 云存档同步尚未实机验证，不保证所有设备或未知版本上的表现。保留原游戏英文内嵌标题和必要英文缩写等不是漏译承诺。

## 实机截图

![开场字幕](screenshots/01.png)

![游戏标题](screenshots/02.png)

![地图菜单](screenshots/03.png)

![战斗技能](screenshots/04.png)

## 版权与免责声明

原创中文译文采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)。字体 Fusion Pixel Font 依据 SIL Open Font License 1.1，完整文字随补丁附带；原游戏版权不受上述许可改变。详见 [DISCLAIMER.md](DISCLAIMER.md)，补丁内另附 COPYRIGHT.md、LICENSE-font-OFL.txt 和 ACCEPTANCE.md。

本补丁不包含完整原游戏、原始影片、音频或玩家存档，采用差分资源及独立显示库。仅供非商业学习交流；请支持正版游戏。