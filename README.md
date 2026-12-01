# Qinsure 视觉风格 Skill

用自然物承载微缩山河，结合青绿水彩、精细线描、行草笔意与疏密留白，创作 Qinsure 风格艺术海报。

## 预览

![诗歌分享会海报](examples/qinsure-2026-poetry-poster.png)

[查看循环 GIF](examples/qinsure-2026-poetry-animated.gif)

## 使用

将整个仓库文件夹放入 Codex 的 `~/.codex/skills/qinsure-visual-style/`，让 `SKILL.md` 位于该文件夹根目录。重新加载技能后，可使用：

> 使用 $qinsure-visual-style，设计一张诗歌分享会海报，主题为「一叶山河」，采用飞白与枯笔的行草标题。

也可以直接阅读 [SKILL.md](SKILL.md)，在支持自定义指令的图像创作流程中使用其规则。实际图片生成需要当前环境提供可用的图像生成工具。

## 内容

- `SKILL.md`：核心风格、字体偏好与交付规则。
- `agents/openai.yaml`：技能显示名称与简介。
- `references/`：八份参考的风格分支、首作提示词与字体修改提示词。
- `examples/`：诗歌分享会静态海报及循环动图。

默认不生成用户肖像；可用匿名微小人物建立尺度。只包含文字提炼与生成示例，不包含个人照片或原始参考图片。2026 是示例年份，可按新任务修改。

GIF 示例为局部形变和明暗变化组成的循环动效；技能本身不附带自动视频生成服务。
