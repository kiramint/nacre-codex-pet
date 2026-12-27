# Nacre · Codex 像素宠物

Nacre 是一只珍珠白的像素风龙伙伴，有银白长发、象牙色龙角、淡紫龙翼和卷尾。她会眨眼、挥手、跳跃，也会跟随指针转动视线。

![Nacre 的九组像素动画](previews/all-states.gif)

## 安装

适用于支持 v2 自定义宠物的 Codex 桌面端。以下命令适用于 macOS 和 Linux。

```bash
git clone https://github.com/kiramint/nacre-codex-pet.git
cd nacre-codex-pet
pet_root="${CODEX_HOME:-$HOME/.codex}/pets"
mkdir -p "$pet_root"
cp -R -n pets/nacre "$pet_root/"
```

也可以从 GitHub 下载 ZIP 并解压，再将其中的 `pets/nacre` 文件夹复制到 `~/.codex/pets/`。`pet.json` 和 `spritesheet.webp` 应直接位于 `pets/nacre/` 下。

打开 Codex 桌面端的「我的智能伙伴」面板，选择 **Nacre**。如果面板已打开，请重新打开面板。若仍未出现，请重启 Codex 后再看。

## 动画和文件

- [九组动作](previews/all-states.gif)包括待机、向右跑、向左跑、挥手、跳跃、失败、等待、工作和检查结果。
- [视线循环](previews/look-loop.gif)展示从正上方开始顺时针排列的 16 个方向。
- [宠物清单](pets/nacre/pet.json)与[精灵图](pets/nacre/spritesheet.webp)构成完整的安装包。精灵图为透明 WebP，尺寸为 1536 × 2288，分为 8 列、11 行，每格 192 × 208 像素。

本地目录格式见 [OpenAI 的 Codex 宠物规范](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md)。
