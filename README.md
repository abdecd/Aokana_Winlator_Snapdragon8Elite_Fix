# 苍之彼方四重奏 Winlator 适配

记录《苍之彼方四重奏》Steam 版在骁龙 8 至尊版设备上通过 Winlator 运行时的修复与配置。

## 测试环境

- 骁龙 8 至尊版（Snapdragon 8 Elite）
- Android 15/16
- Winlator：Box64、Wine 9.0+/10.x
- 游戏：Steam 版，AppID `1044620`

## 修复内容

- 修补 Unity 运行时中的浮点运算与变换相关问题。
- 使用原生 `stb_vorbis` 库处理 Ogg 音频。
- 调整游戏程序集中的音频读取调用。
- 建议将游戏数据归档放在 Winlator 容器的 ext4 内部存储中。

## 使用方法

1. 备份游戏目录中的原文件。
2. 将补丁压缩包按原目录结构解压到游戏目录，并覆盖对应文件。
3. 将游戏及 `.dat` 数据归档放在 Winlator 容器的 ext4 内部存储中。
4. 保持 Steam 原版文件，并从 Steam 启动游戏。
