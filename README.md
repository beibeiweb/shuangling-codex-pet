# 🐉 大白龙｜给 Codex 桌面添一只小龙

> 「你好呀，我是大白龙！你忙你的，我在旁边托会儿腮。诶，你的鼠标怎么又跑了？」

白发、紫瞳、淡紫色小龙翼。她会跟着光标转眼睛，也会用不同的姿势告诉你：Codex 正在忙、在等你，还是已经有成果等你看。

**[⬇️ 下载 Windows 纯宠物包（约 2.7 MB）](https://github.com/beibeiweb/shuangling-codex-pet/releases/latest/download/shuangling-pet-v2-enhanced.zip)** · [查看发布说明](https://github.com/beibeiweb/shuangling-codex-pet/releases/latest)

![大白龙眨眨眼，和你打个招呼](pet-only/previews/idle.png)

## 三步把她领回家

1. 下载 `shuangling-pet-v2-enhanced.zip`，**完整解压**到一个文件夹。
2. 打开解压后的文件夹，双击 `Install.cmd`。看到 `Installed pet` 或 `Already up to date` 就可以了。
3. 打开 Codex 桌面版的宠物列表，选择 **大白龙**。列表还显示旧名字「霜铃」的话，重启 Codex 后再看一次。

需要 Windows 和支持 **v2 自定义宠物**的 Codex 桌面版。纯宠物包无需 Python、管理员权限或 API 密钥，里头只有宠物、安装和卸载脚本，以及说明。它不含语音或启动动画，也不改你的快捷方式和通知设置。

## 她在忙什么？

| 你看到的动作 | 大白龙的内心戏 |
| --- | --- |
| 待机时轻轻晃一下、眨眨眼 | 「我在这儿呢。」 |
| 工作时托着腮 | 「这题……让我想想。」 |
| 等你操作时双手合在一起 | 「轮到你啦，我等你～」 |
| 有成果待查看时背着手微笑 | 「嘿嘿，有东西给你看。」 |

| 抱臂小得意 | 偷瞄你的鼠标 |
| :---: | :---: |
| ![大白龙抱着手臂眨眼](pet-only/previews/completion.png) | ![大白龙依次看向 16 个方向](pet-only/previews/gaze.png) |
| 完成动作保留了抱臂姿势，四帧里藏了一个小眨眼。 | 图集准备了 16 个注视方向，光标一移，她的视线也能跟着转。 |

图集清理了轮廓绿边和透明杂点，各组动作也对齐了比例和脚底位置。上面是图集预览；什么时候切换状态、跟不跟鼠标、动作播多久，由你使用的 Codex 客户端决定。

<details>
<summary>展开四种状态的逐帧对比</summary>

![大白龙四种状态对比：待机、工作、等你操作、成果待查看](pet-only/previews/state-comparison.png)

</details>

## 已经养过她？

- **从纯宠物旧版更新：** 解压新包后直接双击 `Install.cmd`。旧称「霜铃」和「大白龙」是同一只宠物；升级沿用原来的内部 ID 和首次安装备份。
- **想卸载：** 双击 `Uninstall.cmd`，恢复首次安装前的宠物文件；你自己加进文件夹的文件会保留。
- **以前装过带语音或启动动画的完整套装：** 如果安装器提示宠物仍由旧套装管理，先用旧套装自带的卸载程序解除管理，再装纯宠物包。见 [旧版套装说明](docs/legacy-full-suite.md)。

<details>
<summary>安装位置、源码与验证</summary>

- 宠物装在 `%CODEX_HOME%\pets\shuangling-white-dragon`。若未设置 `CODEX_HOME`，默认使用 `%USERPROFILE%\.codex`。
- 安装记录和备份保存在 `%LOCALAPPDATA%\ShuanglingCodexPet\PetOnly`。
- [`pet-only/`](pet-only/) 是独立的纯宠物目录。从 GitHub 下载仓库源码后，根目录的 `Install.cmd` 也会调用这个目录的安装器。
- v2 图集为 1536 × 2288，单帧 192 × 208。验证需要 Python 和 Pillow；普通安装不需要。

```powershell
py -3 -m pip install -r requirements-dev.txt
py -3 -m unittest discover -s tests -v
py -3 scripts/pet_atlas.py pet-only/pet --require-new-motion
```

</details>

本项目是社区作品，与 OpenAI 无官方关联。图集组织参考了 [奶蛙项目](https://github.com/timerring/codex-pet-naiwa)，使用大白龙自己的角色图像。软件源码采用 MIT；角色与图像的许可见 [纯宠物素材说明](pet-only/THIRD_PARTY_NOTICES.md)。
