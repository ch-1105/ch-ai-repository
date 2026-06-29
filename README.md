# AI Toolkit

个人 AI 相关工具、技能与实验项目。

## 目录

### `clarify/` — 需求澄清 Skill

Claude 桌面端的 skill，用于在用户意图模糊时分阶段引导澄清需求。三轮结构：锚定 → 补全 → 验证收敛，最终输出结构化需求文档。

- 触发方式：`/clarify`
- 适用场景：任何类型的模糊需求，不限于编程

## 环境

- Claude Desktop App（Skills 运行平台）
- Git + VS Code

## 使用

1. 将 skill 目录通过 Claude 桌面端的 skill 管理入口安装
2. 在新会话中输入 `/clarify` 调用
3. 跟随引导完成需求澄清
