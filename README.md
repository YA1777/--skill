[README.md](https://github.com/user-attachments/files/30651715/README.md)
# --skill
用于简历优化
# resume-audit-cn

中文技术简历审查 Claude Code Skill。

帮你找简历里最容易被面试官一句话问穿的问题——不是文采，是**算术和逻辑**：项目周期互相压着、老项目里写了当时还不存在的技术、自称 5 年但任职区间加起来只有 3 年 8 个月、技能表写"精通 X"但没有任何项目用过 X。

## 能查什么

| 检查项 | 说明 |
|---|---|
| **项目时间线** | 6 个项目是否串行（不重叠）、项目是否超出公司任职期 |
| **技术时序** | 项目里的技术当时存不存在、老项目段落是否混入了现代 AI 框架 |
| **工作年限** | 自述年限与公司区间并集是否对得上 |
| **项目组合** | 是否满足 2 AI + 1 电商 + 1 IoT + 2 老项目的配置要求 |
| **老项目判定** | 传统技术栈 + 内网/内部/toG/toB 两条件 |
| **公司一致性** | 公司规模、职级、业务域与名下项目能不能对上 |
| **错别字/术语** | 阀值→阈值、布署→部署、K8S→K8s、SpringBoot→Spring Boot 等 |
| **排版** | 中英文空格、全半角标点、日期格式统一 |

## 安装

### Claude Code（推荐）

```bash
# 克隆仓库
git clone https://github.com/你的用户名/resume-audit-cn.git
cd resume-audit-cn

# Windows
xcopy /E /I .claude\skills\resume-audit-cn "%USERPROFILE%\.claude\skills\resume-audit-cn"

# Mac/Linux
cp -r .claude/skills/resume-audit-cn ~/.claude/skills/
```

重启 Claude Code 后生效。

### Codex CLI

```bash
cp -r .claude/skills/resume-audit-cn ~/.agents/skills/resume-audit-cn
```

> **注意**：Codex 不支持 PDF/图片的原生视觉读取，请提供 md/txt/docx 格式。

## 依赖

Python 3.8+，加一个第三方包：

```bash
pip install pyyaml
```

其余全是标准库（zipfile、re、json、difflib 等），不需要额外安装。

## 使用

装好之后，在 Claude Code 里直接说：

- 「帮我审一下简历」
- 「看看我的简历有没有问题」
- 「简历体检」
- 「review my resume」

把简历文件丢给它，支持 **md / txt / docx / pdf / 图片截图**。

Skill 会自动走完 12 个检查步骤，最终输出：

1. **审查报告**：每条问题给严重级别（blocker / high / medium / low）+ 原文定位 + 为什么是问题
2. **机械修副本**：错别字、术语大小写、中英文空格、日期格式统一，写副本不动原文
3. **重写建议**：对判定有问题的表述给可粘贴的修改版，所有技术名和数字来自原文，缺信息的地方留 `?` 不编造

## 可配置项

编辑 `.claude/skills/resume-audit-cn/profiles/default.yaml` 可修改配额要求：

```yaml
quota:
  total: 6        # 项目总数
  ai: 2           # AI 项目数
  ecommerce: 1    # 电商项目数
  iot: 1          # 物联网项目数
  legacy: 2       # 老项目数

companies:
  count: 2        # 公司数
```

## 格式兼容性

| 格式 | Claude Code | Codex | 字符层检查 |
|---|---|---|---|
| md / txt | ✓ | ✓ | ✓ 精确到行号 |
| docx | ✓ | ✓ | ✓ 精确到段落 |
| pdf | ✓（视觉读取） | ✗ | ✗（视觉读取会静默纠字，跳过） |
| 图片/截图 | ✓（视觉读取） | ✗ | ✗（同上） |

## 铁律

- **对任何缺口只提问，不给示例填空**——示例就是教人编造，编造的简历会在面试现场崩掉
- **原文件永不被覆盖**，所有产物写 `output/` 目录
- **配额缺口是事实陈述，不是缺陷**——缺 IoT 项目是既有经历的问题，工具只说「缺 1 槽」，不说「建议补充一个 MQTT 设备管理项目」

## 回归测试

改了规则之后跑：

```bash
cd "项目根目录"
S=.claude/skills/resume-audit-cn
mkdir -p "$S/tests/_run"
for f in F00-clean F01-hell F02-legit-suspicious; do
  echo "=== $f"
  PYTHONIOENCODING=utf-8 python -X utf8 "$S/bin/audit.py" \
    validate "$S/tests/fixtures/$f.extract.json" --json > "$S/tests/_run/$f.json"
  PYTHONIOENCODING=utf-8 python -X utf8 "$S/bin/_check.py" \
    "$S/tests/_run/$f.json" "$S/tests/expected/$f.json"
done
rm -rf "$S/tests/_run"
```

三份必须全 PASS：

| 夹具 | 期望 |
|---|---|
| F00-clean | 0 blocker / 0 high（全合规样本，测假阳性） |
| F01-hell | 15+ 缺陷全命中，3 个隐蔽跨章节缺陷必须中 |
| F02-legit-suspicious | 0 blocker / 0 high（合法但像有问题，测误报） |

## License

MIT
