# AI 智行｜CodeGrader 在线编程评测

面向课堂编程练习的原型。教师建班、发布多题作业并维护测试用例；学生在浏览器内编写代码、提交并查看逐题反馈。

## 评测流程

1. **建班和出题**：为题目配置输入、预期输出，以及公开或隐藏的测试用例。
2. **提交与执行**：使用 Monaco 在线编辑代码；由 Judge0 隔离执行，通过测试输出判分，记录通过、失败、超时或执行错误。
3. **AI 辅助**：Groq 模型生成候选测试用例、提供辅助代码质量评分。模型评分不决定测试用例是否通过，也不作为正确性证明。

## 产品设计与验证

| 使用场景 | 产品决策 | 可验证的结果 |
| --- | --- | --- |
| 教师把一道开放编程题变成可判定练习 | 通过明确输入、预期输出和隐藏用例表达验收规则 | 相同提交按同一组用例判定，不因模型措辞变化而改变通过状态 |
| 学生想知道哪里没过 | 保留逐题、逐用例状态，明确区分未通过、超时和执行错误 | 能区分需要修代码的问题与判题执行问题 |
| 教师需要补用例、补反馈 | 生成候选用例和辅助质量分，与确定性判题分开 | 候选仍需核对；模型输出不是正确性证明 |

要验证产品是否有效，先用自制题目跑通「建班 → 发布 → 学生提交 → 老师复核」。优先记录首次成功提交耗时、不同错误状态的分布和人工复核成本；目前没有可公开复核的用户或性能数据。

## 技术结构

| 模块 | 实现 |
| --- | --- |
| Web | Next.js App Router、React、TypeScript、Monaco |
| 身份 | NextAuth、Google OAuth、教师与学生角色 |
| 数据 | Prisma + PostgreSQL，记录班级、作业、题目、提交与评测 |
| 服务 | Judge0 CE 执行代码，Groq 提供生成与辅助评分 |

## 本地开发

需要 Node.js、npm 和 PostgreSQL。可使用仓库中的 Compose **仅启动数据库**：

```bash
git clone https://github.com/SamYoungGeek/code-grader.git
cd code-grader
docker compose up -d db
npm install
cp .env.example .env
```

PowerShell 使用 `Copy-Item .env.example .env`。用 Compose 数据库时，宿主机端口为 `5173`；数据库名与本地开发凭据见 `docker-compose.yml`。按 `.env.example` 配置 `AUTH_SECRET`、Google OAuth、Judge0 与 Groq。Google OAuth 的本地回调为 `http://localhost:3000/api/auth/callback/google`。不要提交 `.env` 或真实密钥。

```bash
npx prisma db push
npm run dev
```

用浏览器打开 `http://localhost:3000`。只对新建的本地开发库运行上述 `db push`。当前仓库未包含 Compose 应用服务引用的 Dockerfile，因此在宿主机运行 Web 应用。完整评测依赖以上服务接通；请用测试账号和自制题目。

## 来源与范围

本仓记录编程评测原型。现有实现来源见 [Tom-Teixeira/code-grader](https://github.com/Tom-Teixeira/code-grader)。不声明整个项目为独立原创或新增授权，不发布未经独立核验的延迟、吞吐或成功率。
