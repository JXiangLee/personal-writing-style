# 个人文风改写

## 一句话安装

把下面这句话发给支持 Agent Skills（`SKILL.md`）的 AI Agent：

> 请从 https://github.com/JXiangLee/personal-writing-style 安装 personal-writing-style。仓库根目录包含 SKILL.md，请安装到当前 Agent 的个人技能目录，并验证能否识别这个技能。

安装需要 Agent 能读取 GitHub，并具备本地技能安装权限。

## 在 Codex 中使用

在 Codex 中输入 `$personal-writing-style` 使用。安装时将本仓库的 `SKILL.md` 复制到 `~/.codex/skills/personal-writing-style/SKILL.md`，再打开新会话。

- **从论文学习**　上传能读取的 PDF 或 DOCX，输入「$personal-writing-style 这是我写的论文，请从讨论部分学习我的中文论文写法。」
- **跨语言改论文**　「用我中文论文讨论部分的写法改这段英文讨论，保留英文输出，把主要发现和证据支持的结论放在显眼处。」也可以用英文样文改中文论文；样文语言与输出语言可自由组合。
- **边学边改**　输入「$personal-writing-style 样文是……；草稿是……。请按样文的语气改写草稿。」
- **通过对话建卡**　输入「$personal-writing-style 我没有现成样文，请用对照句帮我确定中文科普文章的写法。」
- **以后再用**　输入「$personal-writing-style 用我的中文论文文风改写下面这段讨论，只给正文。」

文风卡保存在本机 `~/.codex/personal-writing-style/`，按语言、文体分别保存。可以直接查看和编辑。要长期改变某项偏好，请说「以后也这样写」。首次试改后，指出哪句话你通常会怎么写，有助于进一步校准。
