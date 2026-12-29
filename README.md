# web-vuln — Web 渗透策略 Skill

纯文本、纯策略的 Web 渗透 skill：信任边界 surface、类别×入口点四态记录（含 WEAK）、目标/能力前提分离、身份/角色矩阵、原语组合链、存在性/利用预算分离与无新信息 pivot。


## 组成

- `SKILL.md` — 核心策略：决策协议 `STATE/TEST/BATCH → RESULT`、前两批默认动作、类别×入口点四态覆盖、目标/能力前提分离、身份/角色矩阵、原语组合链、预算/转向、纯策略示例。
- `NO-CLAUDE.md` — 仓库使用约束。

## 安装

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/yqhao-2002/web-vuln-artex.git ~/.claude/skills/web-vuln
# 更新
cd ~/.claude/skills/web-vuln && git pull
```

默认只需要 `SKILL.md`；无脚本、无依赖。

## 自蒸馏使用建议

1. 先验证 `base 无 skill` vs `base + skill` 多采样确有策略指标提升。
2. 按 verifier 成功 + 过程质量（先覆盖后深挖、入口点级四态记录、blocked/能力前提处理、身份交叉验证、原语组合、无信息 pivot、批处理/截断）过滤轨迹。
3. 平衡成功、blocked→解锁、no-signal→pivot、无漏洞正确收尾、escalation 链；不要把评估题放入训练。
4. 防评测污染：策略文本只描述类级方法与决策规则，不写回任何具体题目/产品/机制/payload 线索。
