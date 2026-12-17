# 开发记录

## [2026-10-26 19:38] 归档等价无穷小的四个疑问

- **需求/问题描述**：
  > 根据用户提供的学习总结，整理等价无穷小代换的适用条件、主要项抵消、和差代换及整体代换四个疑问。

- **实际实现的功能与改动**：
  - 建立四条 `open` 疑问及最小疑问模板，保留例题和待本人复述的“我的理解”。
  - 补充积商比值证明、和差代换的总误差判据及整体代换的恒等变形；说明一般渐近等价与等价无穷小的区别。
  - 初始化本次任务的协作、计划、进度、验证与注意事项记录。
  - 验证：4 条记录的 YAML、日期、状态、标签、章节、公式块及 10 个内部链接检查通过；原极限及三个等价关系在正负邻近点的数值交叉检查通过；数学推导写入正文。`git diff --check` 通过。
  - 仓库没有测试套件及复习脚本，未执行复习流程或视觉验证。

- **涉及文件**：
  - `templates/question.md`
  - `questions/2026-10-26-等价无穷小的积商代换.md`
  - `questions/2026-10-26-主要项抵消与高阶无穷小.md`
  - `questions/2026-10-26-和差中的等价代换条件.md`
  - `questions/2026-10-26-整体等价与局部代换.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`708772acf243cc198c9cfcfe7db881a632653b49 docs: archive four questions on equivalent infinitesimal substitution`，已推送至 `origin/main`。

---

## [2026-10-28 22:21] 归档 C 自增与自减笔记

- **需求/问题描述**：
  > 整理用户提供的 Notion 截图中关于自增、自减运算的内容。

- **实际实现的功能与改动**：
  - 新增 C 知识笔记，转录原代码与输出，整理四种运算的对照表、逐句执行过程及可迁移的教训；保存原始截图并引用。
  - 区分表达式值与变量最终值；没有错误过程或具体疑问，不填写错因、掌握程度或本人理解。
  - 使用 Apple Clang 17.0.0 按 C17 编译运行，输出与截图一致；四组运算断言、YAML、章节、图片链接和图片 SHA-256 一致性检查通过。
  - 原示例 `int main()` 产生一条 `-Wstrict-prototypes` 警告，已在笔记中注明；未执行复习流程或额外视觉验证。
  - 验证中间文件位于 `.agent/work/` 并由 `.gitignore` 排除；更新计划、进度与验证记录。`git diff --check` 通过。

- **涉及文件**：
  - `programming/c/2026-10-28-自增与自减.md`
  - `assets/2026-10-28-自增与自减-1.png`
  - `.gitignore`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`cb0b5be3a46013dae92f2c112fe30149c967994b docs: archive C increment and decrement notes`，已推送至 `origin/main`。

---

## [2026-11-05 10:15] 归档导数定义与可导性学习总结

- **需求/问题描述**：
  > 整理用户提供的导数定义、含绝对值函数的可导性、极限与导数、左右导数及夹逼定理学习总结。

- **实际实现的功能与改动**：
  - 按现有模板新增四条 `open` 疑问，保留待本人复述的“我的理解”；区分明确疑惑与总结中的推测。
  - 新增夹逼定理知识笔记，保留原题和推导，注明掌握情况未经验证。
  - 补充有限导数、邻域及夹逼条件，注明 $x^2|x|=|x|^3$；没有原始个人错误过程，不创建错题或虚构错因。
  - 验证：Ruby 标准库检查五份记录的 YAML、日期、标签、状态、章节、公式块及 12 个内部链接通过；六个正负邻近点的差商与夹逼上界交叉检查通过。数学依据写入正文，采样不作为极限证明。
  - `git diff --check` 通过；未执行复习流程或视觉验证。检查脚本位于已忽略的 `.agent/work/`。

- **涉及文件**：
  - `questions/2026-11-05-含绝对值函数的可导性.md`
  - `questions/2026-11-05-函数极限与导数的区别.md`
  - `questions/2026-11-05-导数定义与差商极限.md`
  - `questions/2026-11-05-左右导数与可导性.md`
  - `math/analysis/2026-11-05-夹逼定理在导数定义中的应用.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`f905c14f0aa03b8aecd126a1c7b09ad18df32fdd docs: archive derivative definition and differentiability notes`，已推送至 `origin/main`。自动审批曾拒绝推送；用户了解目标为公开仓库并明确确认后，普通推送成功。实际提交哈希由后续文档提交补记。

---

## [2026-11-07 11:28] 归档 C 条件表达式的两条疑问

- **需求/问题描述**：
  > 整理第（5）题的条件真假判断和第（6）题的嵌套条件表达式。

- **实际实现的功能与改动**：
  - 分别归档两条 `open` 疑问，保留原表达式和给定数值，补充示例与分支求值过程。
  - 验证：两个 C17 示例在 Apple Clang 17.0.0 下无警告编译，运行结果与文档一致。YAML、模板章节、三个内部链接及 `git diff --check` 检查通过。

- **涉及文件**：
  - `questions/2026-11-07-C条件表达式的真假判断.md`
  - `questions/2026-11-07-C嵌套条件表达式的结合性.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`818f4f62ce29f719730b8328c27c08a4f267fc3d docs: archive C conditional expression questions`，已推送至 `origin/main`。

---

## [2026-11-07 11:36] 归档 C++ 1003 最大连续区间和复习清单

- **需求/问题描述**：
  > 将 1003 最大连续区间和的复习清单写入仓库，归为 C++。

- **实际实现的功能与改动**：
  - 保存三条已提出的疑问、五条待自测项和逐元素手算练习，说明相同区间和时的更新行为。
  - Ruby 标准库核对 YAML 和清单结构通过，`git diff --check` 通过。材料未附 C++ 源代码，未运行程序。

- **涉及文件**：
  - `programming/cpp/2026-11-07-1003-最大连续区间和.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`1801d093a2323c9177f18f5ea7299551d9f9dbda docs: archive C++ problem 1003 review checklist`，已推送至 `origin/main`。

---

## [2026-11-07 13:07] 按需创建归档目录的规则

- **需求/问题描述**：
  > 将按需创建文件夹并写入对应目录的规则写入 AGENTS.md。

- **实际实现的功能与改动**：
  - 疑问、错题和知识笔记按科目与主题归档，优先复用目录，缺少合适目录时按需创建文件夹。
  - 更新疑问命名、处理和期末复盘约定，同步 `CLAUDE.md`；`questions/` 保留现有历史记录。
  - 验证：`cmp AGENTS.md CLAUDE.md` 和 `git diff --check` 通过；已检查差异范围，仅修改归档规则及协作记录，未迁移现有疑问。

- **涉及文件**：
  - `AGENTS.md`、`CLAUDE.md`
  - `memory/gotchas.md`、`memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`21bc2dcb71f43e13b29bcdfa3a96d7943b0efaeb docs: organize questions by subject directory`，已推送至 `origin/main`；实际提交哈希通过后续文档提交补记。

---

## [2026-11-09 00:12] 归档反对称矩阵乘积的充要条件错题

- **需求/问题描述**：
  > 根据第 8 题（3）的学习总结，整理矩阵因子消去、对称与反对称定义，以及充要条件证明中的问题；用户已确认题面。

- **实际实现的功能与改动**：
  - 新增线性代数错题，保留总结提供的错误步骤、错误归纳和复习顺序，状态为 `未掌握`，主错因为 `概念不清`。
  - 补全两种矩阵定义及完整等价证明，说明同侧可逆因子的消去规则、零矩阵边界；区分本次使用正确的乘积转置与需要巩固的符号规则。
  - 来源仅为所贴总结和用户确认的题面；没有原始手写或红笔修改，不补写缺失的修改过程，不确认本人已掌握。
  - 验证：Ruby 检查 YAML、必需章节和公式块通过；729 对三阶整数反对称矩阵及一对乘积非零的四阶反对称矩阵交叉检查通过，并验证可逆矩阵的异侧因子也不能直接消去。数学证明写入正文，样例不替代证明。
  - `git diff --check` 通过；检查脚本保存在已忽略的 `.agent/work/`。仓库没有测试套件及复习脚本，未执行复习调度或视觉验证。

- **涉及文件**：
  - `math/linear-algebra/2026-11-09-反对称矩阵乘积的充要条件.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`49a1e0ba93c1c8c01554d25cc242af308197da79 docs: archive skew-symmetric matrix product proof`，已推送至 `origin/main`；实际提交哈希通过后续文档提交补记。

---

## [2026-11-10 23:02] 归档第 236 题

- **需求/问题描述**
  > 整理第 236 题中识别幂指极限、构造第二个重要极限和凑导数差商的思路。

- **实际实现的功能与改动**
  - 依据学习总结复原题面，记录最初的思路卡点和后来独立完成的差商拆分。错因记为「思路卡住」。
  - 补齐底数为正、去心邻域内 $u\ne0$ 及左右两侧的推导，得到极限 $e^2$。
  - Ruby 检查 YAML、必需章节、公式块及四个正负邻近点的计算通过。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-10-第236题-幂指极限与导数定义.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `d4f8297398c939f4f58c5734f1e959632c04ea22 docs: archive problem 236 power limit`，已推送至 `origin/main`。

---

## [2026-11-10 23:06] 归档第 235 题

- **需求/问题描述**
  > 将题图中的第 235 题录入数学分析错题，记下第一次没有做出来。

- **实际实现的功能与改动**
  - 转录题面，附上去除元数据的题图，记为「思路卡住」与「未掌握」。
  - 根据比值极限和连续性求出 $f(x_0)=0$，再拆成两个导数差商，得到 $f'(x_0)=1/6$。
  - YAML、章节、公式、题图链接、图像像素与四个正负步长的差商检查通过。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-10-第235题-等价无穷小与导数定义.md`
  - `assets/2026-11-10-第235题-等价无穷小与导数定义-1.png`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `191710abfdda1995f3894d15baeb13696c85b115 docs: archive problem 235 derivative exercise`，已推送至 `origin/main`。

---

## [2026-11-10 23:11] 归档课堂例 4.2

- **需求/问题描述**
  > 将照片中的课堂例 4.2 整理进仓库。

- **实际实现的功能与改动**
  - 在数学分析目录保存完整题面和去除元数据的课堂照片，作为待复习例题。个人解题过程和错因待补充。
  - 由乘积求导构造辅助函数，逐项验证罗尔定理的条件，给出完整证明与复习要点。
  - YAML、章节、公式块、图片链接和有理数样例核对通过。归档图片与原图的 RGB 像素哈希一致。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-10-例4.2-构造辅助函数应用罗尔定理.md`
  - `assets/2026-11-10-例4.2-构造辅助函数应用罗尔定理-1.png`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `acb1a2bf04ddb630765d0f83a4d5a91c59ae884f docs: archive classroom example on Rolle theorem`，已推送至 `origin/main`。

---

## [2026-11-11 12:35] 归档第 249 题

- **需求/问题描述**
  > 将第 249 题的错题与知识盲点总结整理进仓库。

- **实际实现的功能与改动**
  - 在数学分析目录保存错题，记录原函数和反函数的一阶导数混淆、分式化简与求导变量问题。原题函数式和所求表达式标为待补。
  - 用复合函数写法解释链式法则中的内层导数，补充反函数二阶导数通用公式及适用条件。状态为「未掌握」，主错因为「概念不清」。
  - YAML、必需章节、公式块和四个有理数样例检查通过。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-11-第249题-反函数的二阶导数.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `2bd1ff7f47dbe53c7fa01e5c9fc96b900dc3fef2 docs: archive problem 249 inverse function derivatives`，已推送至 `origin/main`。

---

## [2026-11-11 18:37] 归档第（5）题的不定积分

- **需求/问题描述**
  > 将第（5）题的错题和知识点总结整理进仓库。

- **实际实现的功能与改动**
  - 根据学习总结复原题面，记录漏查分子的对数误用、反正切识别和换元系数，状态为「未掌握」，主错因为「概念不清」。
  - 给出 $a\ne0$ 的换元推导与 $a=0$ 的原函数，补充积分常数可在零点两侧分别取值，保留原函数识别表。
  - YAML、章节、公式块、识别表和八组求导数值交叉检查通过。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-11-第5题-平方和分母的不定积分.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `f7a39ed74f069cce91d5718b08d88b0cd99e4ab2 docs: archive arctangent integral exercise`，已推送至 `origin/main`。

---

## [2026-11-14 11:09] 归档 11 月 13 日数学分析复盘

- **需求/问题描述**
  > 将 11 月 13 日的数学题目复盘整理进仓库。

- **实际实现的功能与改动**
  - 在数学分析目录记录第 270、271（1）、271（2）、272、275 题的卡点、证明与方法提示，保留薄弱点和复习顺序，将自测界面整理为五条 Markdown 自测。
  - 核对区间、端点值、辅助函数求导和定理适用条件。Ruby 检查 YAML、章节、公式块、表格、自测、复习顺序及链接通过。补充不等式题标为待补。

- **涉及文件**
  - `math/analysis/2026-11-13-中值定理与辅助函数复盘.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `cfd8a08db37cf26362e5064d12145e759cbd392e docs: archive November 13 calculus review`，已推送至 `origin/main`。

---

## [2026-11-14 13:19] 归档第 4 题

- **需求/问题描述**
  > 将第 4 题及六处卡点整理进数学分析错题仓库。

- **实际实现的功能与改动**
  - 转录完整题干和选项，保留求导过程、六处卡点及复习顺序，关联第 249 题。主错因记为「概念不清」，初始状态为「未掌握」。
  - 对照 Notion 和 GitHub 核对题干。YAML、章节、公式块和相对链接检查通过，以两种有理数计算核对答案 B（2，4）。本次材料包含文字记录，五张手写原图待补。

- **涉及文件**
  - `math/analysis/2026-11-14-第4题-反函数与复合函数的二阶导数.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `5bcb40780dabc0aeabb31d26953b6404c5c506a4 docs: archive problem 4 inverse and composite derivatives`，已推送至 `origin/main`。

---

## [2026-11-14 13:55] 归档第 8 题

- **需求/问题描述**：
  > 整理第 8 题第一次作答时卡住的思路，并区分看解析后写出的过程。

- **实际实现的功能与改动**：
  - 归档完整题干和原图，保留首次换元与看解析后的解法。解释如何根据给定导数找出差商分母，并沿原换元推得极限 $a^2$。
  - YAML、章节、公式块、图片链接与字节一致性检查通过，八组双侧步长数值交叉检查通过。`git diff --check` 通过。

- **涉及文件**：
  - `math/analysis/2026-11-14-第8题-用导数定义求对数差值的极限.md`
  - `assets/2026-11-14-第8题-用导数定义求对数差值的极限-1.png`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`80f62deafda4d184db8a6123a7ae0bb8ae4a11de docs: archive problem 8 derivative limit`，已推送至 `origin/main`。

---

## [2026-11-14 14:34] 归档高阶导数与等价无穷小复盘

- **需求/问题描述**
  > 将两道工科数学分析题的错因、推导和复习重点归档。

- **实际实现的功能与改动**
  - 新增数学分析专题复盘，整理链式法则、主要项抵消、加减同一项及对数差式的二阶主项。分别推导第二题两种括号写法的极限，标注原题括号待核对。
  - YAML、章节、7 个公式块、2 个相对链接及导数与极限的数值交叉检查通过。

- **涉及文件**
  - `math/analysis/2026-11-14-高阶导数与等价无穷小复盘.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`da118ad2b226b25f64cc4cc53e71738d8a8cd6b9 docs: archive higher derivatives and infinitesimal review`，已在本地提交。

---

## [2026-11-14 15:13] 归档第 11 题

- **需求/问题描述**
  > 将第 11 题的解题卡点、辅助函数构造和三个薄弱知识点整理归档。

- **实际实现的功能与改动**
  - 保留拉格朗日中值定理和只减二次项的两种尝试，补齐一次项求法和两轮罗尔定理的适用条件。将复原的题设标为待核对，关联第 272 题。
  - Ruby 检查 YAML、章节、公式块、复习清单和链接，九组有理数多项式交叉检查通过。回读确认题干、解析与复习清单位于 Notion 题库 11 月 14 日栏目。

- **涉及文件**
  - `math/analysis/2026-11-14-第11题-二阶导数存在性与罗尔定理.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`e4097f3bed4c9c542f3da371de932020f0bf76b5 docs: archive problem 11 on Rolle theorem`，已推送至 `origin/main`。

---

## [2026-11-14 15:56] 归档第 12 题的辅助函数疑问

- **需求/问题描述**
  > 将第 12 题中没有想通的辅助函数构造过程整理进错题仓库。

- **实际实现的功能与改动**
  - 记录端点连线作差、由二阶导数倒推三个零点、用待定系数补零点三处卡点，保留疑问的 `open` 状态。
  - 复核两轮罗尔定理的条件。Ruby 检查文档结构、公式块、链接和九组有理数验算样例通过。

- **涉及文件**
  - `math/analysis/2026-11-14-第12题-如何构造辅助函数补出第三个零点.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`
  - `docs/CHANGELOG.md`

- **Git 提交**　`269374a72e8bfdefa21b4fab22c122fe48b5143d docs: archive problem 12 auxiliary function question`，已推送至 `origin/main`。

---

## [2026-11-14 18:35] 归档极限中的减法与等价替换

- **需求/问题描述**
  > 整理一道将函数极限值直接代入分子而算错的数学分析题。

- **实际实现的功能与改动**
  - 保留错误代入、加一减一的推导、自查清单和四项薄弱点，说明误差除以分母后趋于 $-1$ 的影响。
  - Ruby 检查 YAML、文档结构和链接。Python 检查 8 个双侧样点的三个商与拆分恒等式。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-14-极限中的减法与等价替换.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**　`62060f89c22a59f4db2441bf3e31557458888c42 docs: archive limit subtraction and substitution error`，已推送至 `origin/main`。

---

## [2026-11-14 19:57] 整理第 11 题的分段函数复习

- **需求/问题描述**
  > 把分段函数第 11 题的证明过程、六个薄弱点和复习清单整理进本地仓库。

- **实际实现的功能与改动**
  - 按复盘整理两问题面，补充两次洛必达法则的适用条件及整个实数轴上的连续性证明，保留 0/6 的复习进度。题面完整措辞待核对。
  - Ruby 核查 YAML、章节、公式块、六个薄弱点和六项复习清单，并用三次多项式进行六组双侧验算。`git diff --check` 通过。

- **涉及文件**
  - `math/analysis/2026-11-14-第11题-分段函数的导数与连续性.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `aaacc7187f999fe26dd35f3931f79a49cb2455ae docs: archive piecewise derivative review`，已在本地提交。

---

## [2026-11-14 20:28] 归档第 12 题的极值点与泰勒公式证明

- **需求/问题描述**
  > 将第 12 题的证明、两次中值定理的尝试和复盘整理进数学分析错题仓库。

- **实际实现的功能与改动**
  - 根据文字复盘整理题面，记录中值定理在点间距离估计上的卡点，写入完整泰勒证明、五项复盘要点和三项复习清单。原题措辞待核对。
  - 核对定理的适用条件。Ruby 文档结构检查和 18 组有理数交叉验算通过。

- **涉及文件**
  - `math/analysis/2026-11-14-第12题-极值点与泰勒公式.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `a9784cdb46c43578146c5cfacecc7b76e4c820b7 docs: archive problem 12 Taylor proof`，已推送至 `origin/main`。

---

## [2026-11-28 08:55] 归档洛谷 P5729 工艺品制作

- **需求/问题描述**
  > 将提供的 P5729 讲解和 C++ 参考代码整理进学习仓库。

- **实际实现的功能与改动**
  - 新增 C++ 知识笔记，整理题面、切割区域重叠的反例、三维数组模拟、复杂度、参考代码和易错点。
  - Ruby 核查 YAML、题面链接和 6 个章节。Apple Clang 17 用 C++17 编译通过，7 组用例结果符合预期。`git diff --check` 通过。

- **涉及文件**
  - `programming/cpp/2026-11-28-P5729-工艺品制作.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**　`536d4b18cefc2c10b5648d5475298984249f64b4 docs: archive Luogu P5729 C++ notes`，已推送至 `origin/main`。

---

## [2026-12-08 15:52] 归档 261208 思政刷题盲点

- **需求/问题描述**
  > 整理 261208 思政刷题中画星和做错的题，并推送至盲点仓库。

- **实际实现的功能与改动**
  - 归档 14 道题，包含 9 道星标题和 10 道错题，其中 5 道重合。保留题面、页码、原作答、参考答案和复习要点。
  - 补充第 150 题和第 1132 题疑问笔记的原作答及订正，并与合辑互相链接。
  - 核对 14 道题的题干、选项及参考答案，检查 3 份笔记的 YAML、4 条相对链接和 `git diff --cached --check`。检查通过。

- **涉及文件**
  - `general/ideological-morality-and-law/2026-12-08-思政刷题盲点.md`
  - `general/ideological-morality-and-law/2026-12-08-第150题-理想的超越性.md`
  - `general/ideological-morality-and-law/2026-12-08-第1132题-法律权利与义务的目的手段关系.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**　`441eba48487896793acc106b4029f4838e4796d1 docs: 归档 261208 思政刷题盲点`，已推送至 `origin/main`。

---

## [2026-12-12 18:45] 整理 261212 数学错题

- **需求/问题描述**
  > 先拉取当前分支，再整理 reference/261212 中做错的题目。

- **实际实现的功能与改动**
  - 快进至 `e6f7b2a`，核对七份原卷。按题号索引 25 道错答、过程错误或证明缺口，另列 6 道方法卡点。
  - 新建 17 份笔记，修订 10 份历史记录，补全题设、来源及订正，保留原复习状态。
  - 检查 31 条索引和 30 份笔记的元数据、相对链接和公式定界符，抽查极限、导数、行列式及矩阵恒等式，均通过。

- **涉及文件**
  - `reports/2026-12-12-数学错题索引.md`
  - `math/analysis/` 中 13 份新笔记、8 份 11 月 14 日笔记
  - `math/linear-algebra/` 中 4 份新笔记、2 份 11 月笔记
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**　`bf196415f635a5befcb7c8513b27c304cd38b63d docs: 整理 261212 数学错题与方法卡点`，已推送至 `origin/main`。

---

## [2026-12-16 20:22] 工科数分与高数复习重点

- **需求/问题描述**
  > 结合个人记录总结工科数学分析与高等数学需要重点复习的知识点。

- **实际实现的功能与改动**
  - 归纳极限、求导、证明与积分四项重点，列出复习顺序、代表题和自查标准。
  - 核对 64 份记录的状态，检查 29 个链接和公式定界符，抽查两道极限题的代换误差和分段点左右差商，均通过。

- **涉及文件**
  - `reports/2026-12-16-工科数分与高数复习重点.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**　`2c730d014e117a840579acc15b43b458e560bc48 docs: 整理工科数分与高数复习重点`，已推送至 `origin/main`。

---

## [2026-12-17 11:33] 线性代数复习重点

- **需求/问题描述**
  > 根据个人错题与疑问总结线性代数需要复习的内容。

- **实际实现的功能与改动**
  - 按五项重点整理代表题与自查问题，列出第一轮重做的三道题，保留原学习记录。
  - 核对 23 份记录、24 个链接及公式定界符，验算行列式递推、分块求逆与换行符号，均通过。

- **涉及文件**
  - `reports/2026-12-17-线性代数复习重点.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**　`329a0ce2aa52cf099e70b703b0ed18db09cc2f44 docs: 整理线性代数复习重点`，已推送至 `origin/main`。

---
