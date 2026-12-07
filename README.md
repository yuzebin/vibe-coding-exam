# AI Vibe Coding 实战考核 | AI Vibe Coding Quest (Age 10)

一套专为 **10 岁儿童（1 年 AI Vibe Coding 学习经验）** 设计的**中英双语图文闯关式能力测评网页**。  
A bilingual, illustrated, interactive **AI Vibe Coding skills assessment** designed for **10-year-olds with 1 year of Vibe Coding experience**.

- **纯静态单页 HTML**：零依赖、离线秒开，所有作答与分数自动保存于浏览器 `localStorage`。
- **50% 情景选择题 + 50% 上机实战**：降低低龄儿童打字与阅读障碍，真实考察需求表达、分步拆解、增量迭代与可见 Bug 排错能力。
- **三语一键切换**：支持 `双语` / `中文` / `EN` 实时切换。
- **老师/考官友好**：第 2、3、4 关常驻老师快捷打分区，成绩单页支持双向同步录入、自动汇总 100 分、判定 **L1–L4 能力段位**，并可一键打印/导出 PDF。

---

## 📁 项目结构 | Project Structure

```text
vibe-coding-exam/
├── index.html                  # 正式考试网页（美式评分 + 图文闯关 + 自动判分 + 成绩单）
├── snake-bug-hunt.html         # 正式考试第 4 关：带 2 个可见暗坑的《霓虹贪吃蛇》
├── practice.html               # 赛前热身练习卷 1（全新题目 + 选择题即时解析）
├── star-catcher-practice.html  # 练习卷 1 第 4 关：带 2 个可见暗坑的《接星星大作战》
├── practice2.html              # 赛前冲刺练习卷 2（全新题目 + 美式评分 + 即时解析）
├── balloon-pop-practice2.html  # 练习卷 2 第 4 关：带 2 个可见暗坑的《戳气球大作战》
└── README.md                   # 项目说明与考官指南
```

- **在线练习卷 1**：`https://vibe-coding-exam.pages.dev/practice.html`
- **在线练习卷 2**：`https://vibe-coding-exam.pages.dev/practice2.html`
- **在线正式考试**：`https://vibe-coding-exam.pages.dev/`

---

## 🎯 考核结构（总分 100 分，建议 60 分钟）

| 关卡 | 形式 | 分值 | 时长 | 核心考察 |
| :--- | :--- | :---: | :---: | :--- |
| **第 1 关：看图选一选** | 10 道图文情景单选（自动判分） | **50 分** | 15 分钟 | 清晰提示词、MVP 拆步、报错排查、翻译模糊反馈、防破坏约束、白屏回退、边界自测、手机适配、手改参数、识破 AI 偷懒 |
| **第 2 关：从 0 到 1 造作品** | 上机二选一（《反应力大挑战》/《随机抽签转盘》） | **20 分** | 20 分钟 | 独立立项、多轮提示推进与自测清单验收 |
| **第 3 关：甲方突袭翻牌** | 3 张翻牌修改单 | **15 分** | 15 分钟 | 加新机制（6分）、优化手感体验（5分）、手机窄屏适配（4分） |
| **第 4 关：贪吃蛇救火抓 Bug** | 借助 AI 修复 `snake-bug-hunt.html` | **15 分** | 10 分钟 | 吃苹果倒扣分修复（5分）、再来一局暗坑修复（6分）、原功能防破坏检查（4分） |

---

## 🚀 使用方式 | Quick Start

1. 克隆或下载本仓库后，直接用 Chrome / Safari / Edge 双击打开 `index.html` 即可开始测评。
2. 顶部菜单支持：
   - **双语 / 中文 / EN** 实时切换
   - **⏱️ 60 分钟倒计时器**（每关也支持单独设置推荐时长）
   - **🎓 考官模式**：开启后显示选择题参考答案解析与第 4 关考官答案卡（默认关闭，防学生剧透）
3. 测评结束后进入 **🏆 成绩单** 页面，确认分数与段位画像，点击 **🖨️ 打印 / 导出 PDF** 保存报告。

---

## 🔑 第四关考官参考答案 | Stage 4 Answer Key

<details>
<summary>点击展开考官参考答案（仅考官查看） / Click to expand (Examiner Only)</summary>

1. **Bug 1（5 分）**：`snake-bug-hunt.html` 的 `step()` 函数中吃苹果写成了 `score -= 10;`（吃苹果反而扣 10 分变负数），应改为 `score += 10;`。
2. **Bug 2（6 分）**：`initGame()` 漏了 `score = 0;` 以及 `if (gameLoop) clearInterval(gameLoop);`，导致点“再来一局”后分数不清零且定时器叠加速度翻倍。
3. **防破坏检查（4 分）**：修完上述两个问题后，确认原有的 **🔊 音效开关**、**🏆 最高分 `localStorage` 保存**、**🎨 双语霓虹样式** 均未被 AI 误删或改坏。

</details>
