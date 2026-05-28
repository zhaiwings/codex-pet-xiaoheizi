# 小黑子 Codex Pet

这是一个给 Codex 使用的自定义小黑子宠物包。当前版本基于 `imagegen` 生成的高还原样图制作，保留了灰发、红脸颊、黑色高领外套、圆篮球和左右转身移动效果。

## 文件说明

- `pet.json`：Codex pet 配置文件。
- `spritesheet.webp`：宠物动画图集，尺寸为 `1536x1872`。
- `contact-sheet.png`：所有动画状态的预览图，方便检查效果。

## 本地安装

把整个 `xiaoheizi` 文件夹复制到：

```text
~/.codex/pets/xiaoheizi
```

安装后，`pet.json` 和 `spritesheet.webp` 应该位于：

```text
~/.codex/pets/xiaoheizi/pet.json
~/.codex/pets/xiaoheizi/spritesheet.webp
```

## 当前效果

- 背后篮球已改成更圆的篮球形状。
- `review` 行用作 hover/互动候选状态。
- `waving` 行加入轻微互动晃动。
- `running-left` 和 `running-right` 行使用身体整体转向素材，而不是只转眼睛。
- 透明背景和空白格已通过校验。

## 提交到 GitHub

如果只想提交这个宠物包，建议只暂存本目录文件：

```bash
git add pets/xiaoheizi/README.md \
  pets/xiaoheizi/pet.json \
  pets/xiaoheizi/spritesheet.webp \
  pets/xiaoheizi/contact-sheet.png

git diff --cached --name-only
git commit -m "Add Xiaoheizi Codex pet"
git push origin main
```

提交前请确认 `git diff --cached --name-only` 只显示上面 4 个文件，避免把其他未完成改动一起提交。
