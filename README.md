# AutoDL QA

AutoDL 平台的问答技能，适用于 Claude Code 等支持 Agent Skills 的工具。覆盖实例租用、GPU 选型、数据管理、环境配置、远程开发、训练任务、计费、镜像迁移、API 和故障排查。

## 目录

```
SKILL.md        入口，核心规则与索引
chapters/       12 个主题章节
cheatsheet.md   决策规则与命令速查
patterns.md     常用操作
glossary.md     术语表
```

## 安装

```bash
npx skills add MaybeBio/autodl-qa --skill autodl-qa
```

或

```bash
git clone https://github.com/MaybeBio/autodl-qa.git ~/.claude/skills/autodl-qa
```

## 使用

直接提问：

- 数据盘满了怎么清理？
- 包年包月转按量怎么退款？
- 训练跑完怎么自动关机？
- 4090 上 GPU 利用率一直是 0 怎么办？

> Best practice -> `monitor skill监控+抢卡，QA skill快速上手查询，实操skill进行执行`，实时监控，即时复盘
> 
> 搭配agent实操skill使用：
> - https://github.com/Dushiqi1987/codex-remote-Skill
> - https://github.com/grenbel/autodl-autogpu
> - https://github.com/LLYG0102/codex-autodl-remote-skill
> - https://github.com/handsomeZR-netizen/autodl-experiment-skill
> - https://github.com/Hanyuyuan6/remote-gpu-trainer  

## 许可

MIT
