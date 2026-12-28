# Arcaea Guessc Helper v1.0.2

从一小块 Arcaea 曲绘中识别曲目。粘贴截图后，程序会显示完整曲绘、曲名和曲师，点击 **复制曲名** 即可复制答案。

**[下载 Windows 便携版](https://github.com/dreamspac/Arcaea-guessc-helper/releases/latest)** · [快速上手](#快速上手) · [识别示例](#识别示例) · [更新记录](#更新记录) · [更新曲库](#更新曲库)

## 快速上手

适用于 **Windows 10 / 11（64 位 x64）**。

1. 在发布页的 **Assets** 中下载 `guessc.zip`，完整解压到同一个文件夹。
2. 双击 `Arcaea guessc-helper.exe`，等待曲库准备完成。
3. 将局部曲绘截图复制到剪贴板，切回程序，按 **Ctrl + V** 或点击左上角的 **粘贴曲绘**。
4. 对照完整曲绘确认结果，点击 **复制曲名**。如果有多个相似结果，可以在表格中比较排名、曲名、曲师、匹配分（0–100）和匹配依据。

<details>
<summary>查看解压、启动和识别步骤截图</summary>

### 解压后的文件夹

![解压后的便携版文件和目录](https://github.com/user-attachments/assets/b7cfd218-5759-4b9d-abec-44d53272d43a)

### 启动程序

![Arcaea Guessc Helper 主界面](https://github.com/user-attachments/assets/36dfe3e6-2863-407f-a818-51e839ef5f41)

### 粘贴局部曲绘

![粘贴截图后显示的完整曲绘和候选曲目](https://github.com/user-attachments/assets/3bc5edf1-99aa-4c2f-b3cd-bd5f4e853378)

</details>

## 识别示例

点击缩略图可查看原图。

| 常规曲绘 | Hard 模式（黑白） |
| :---: | :---: |
| [![常规曲绘识别示例一](https://github.com/user-attachments/assets/d230730d-fe7d-4678-8f82-55294dd9ffc1)](https://github.com/user-attachments/assets/d230730d-fe7d-4678-8f82-55294dd9ffc1) | [![黑白曲绘识别示例一](https://github.com/user-attachments/assets/58e2402a-97ac-47d1-931a-fece4cea990d)](https://github.com/user-attachments/assets/58e2402a-97ac-47d1-931a-fece4cea990d) |
| [![常规曲绘识别示例二](https://github.com/user-attachments/assets/657015eb-5802-479e-ab11-b31dbcc98047)](https://github.com/user-attachments/assets/657015eb-5802-479e-ab11-b31dbcc98047) | [![黑白曲绘识别示例二](https://github.com/user-attachments/assets/f8112329-6d81-4445-aac4-7c3f31458bb2)](https://github.com/user-attachments/assets/f8112329-6d81-4445-aac4-7c3f31458bb2) |

<details>
<summary>查看 4 个近纯色曲绘识别示例</summary>

![近纯色曲绘识别示例一](https://github.com/user-attachments/assets/d173cc2b-bca4-4374-a915-96c90e8cefe6)

![近纯色曲绘识别示例二](https://github.com/user-attachments/assets/ff086e73-da24-4876-817e-e6ff9a4377a0)

![近纯色曲绘识别示例三](https://github.com/user-attachments/assets/b8be197d-79c8-4ef6-b037-e5324004ed71)

![近纯色曲绘识别示例四](https://github.com/user-attachments/assets/83e849a6-6a9a-457e-8edd-95ff6a336f4d)

</details>

## 更新记录

- **v1.0.2**　加快曲库加载和截图识别，支持增量更新，统一曲绘文件名。
- **v1.0.1**　新增 21 张曲绘，共 584 张，收录至 [Arcaea 7.3.11](https://wiki.arcaea.cn/版本更新日志)。

## 更新曲库

点击程序右下角的 **打开资源库文件夹**，即可进入 [`resources/`](resources/)。

| 位置 | 内容 |
| --- | --- |
| [`images/`](resources/images/) | 曲绘图片 |
| [`songlist.json`](resources/songlist.json) | 曲目 ID、曲名、曲师和对应的图片路径 |

新增曲目时，按以下步骤手动更新曲库。

1. 将新曲绘命名为 `<songid>.<扩展名>`，放入 `resources/images/`。
2. 打开 `resources/songlist.json`，在 `songs` 数组中按已有条目的格式添加一条记录。填写唯一的 `songid`、曲名 `title`、曲师 `artist` 和图片路径 `image`。
3. 保存文件并重启程序。更新后首次加载曲库可能需要较长时间。

> **路径示例**　如果图片保存在 `resources/images/example.webp`，请将 `image` 填为 `images/example.webp`。
