# 医学英汉术语表 · medical-en-zh-glossary

翻译医学论文时，先查一个词在特定语境下怎么译，再检查整篇译文有没有用词不一致的地方。主表收录 **108 条术语**，涵盖胸部肿瘤、临床研究方法和生物统计。可安装为 [Agent Skill](https://agentskills.io/specification)，也可直接运行 Python 脚本。

An English–Chinese glossary for medical manuscripts. Look up terms in either language, expand abbreviations and flag possible translation inconsistencies. The command-line tool runs offline with Python 3.9+ and the standard library.

| 查询 | 主表结果 |
|---|---|
| `confounding by indication` | 适应证混杂（confounding by indication） |
| `RFS` | 无复发生存期（recurrence-free survival，RFS） |
| `肺腺癌` | lung adenocarcinoma |

## 安装

在项目目录用 [Skills CLI](https://skills.sh/docs/cli) 安装到 Codex 和 Claude Code。只用其中一个时，保留对应的名称即可。

```bash
npx skills add yimmy23/medical-en-zh-glossary -a codex claude-code
```

也可以从 [GitHub Releases](https://github.com/yimmy23/medical-en-zh-glossary/releases/latest) 下载 `medical-en-zh-glossary.zip`。支持上传 Skill ZIP 的客户端可直接导入。手动安装时，解压后保留 `medical-en-zh-glossary/` 目录和其中的 [SKILL.md](SKILL.md)。

安装后可以这样提问。

> 用 medical-en-zh-glossary 核对 en.md 和 zh.md 中的生存终点，列出需要复核的行号、原文和建议译法。

## 直接使用命令行

在解压后的目录或仓库根目录运行下列命令。脚本只读取本地文件，输入采用 UTF-8 纯文本或 Markdown。

```bash
python3 scripts/glossary.py lookup "confounding by indication"
python3 scripts/glossary.py lookup "肺腺癌"
python3 scripts/glossary.py lookup RFS --all
```

查询不区分英文大小写。默认每张表最多显示 10 条，精确命中主表后停止。用 `--all` 显示全部命中。

### 检查译文

```bash
# 中英文在同一个文件中
python3 scripts/glossary.py check bilingual.md

# 中英文分开存放
python3 scripts/glossary.py check zh.md --source en.md
```

如果把 `confounding by indication` 译成“指示混杂”，且全文没有出现“适应证混杂”，检查器会同时给出两条提示。

| 提示 | 行号指向 | 复核方法 |
|---|---|---|
| 禁用 | 译文中出现“指示混杂”的行 | 对照原文，判断是否应改为“适应证混杂” |
| 译文未见 | 英文术语首次出现的行 | 检查中文是否采用了其他译法或已定义的缩写 |

脚本按全文匹配，无法逐句对齐。某个译法只要在全文出现一次，其他位置的漏译就可能未被发现。检查结果需结合上下文判断。

退出码 `0` 表示执行成功，`1` 表示未查到词条或检查有发现，`2` 表示参数错误或补录被拒绝。

## 维护词表

[主表](references/glossary.tsv) 中的 `source` 是英文术语，`target` 是建议的首次出现形式，`notes` 记录出处、适用语境或编写偏好。部分词条缺少规范来源，使用前请结合目标期刊和专业规范复核。

先查重，再将英文、中文和备注按顺序传给 `add`。它会改写本地主表并按英文字母排序。已有词条直接编辑原行。中文括号用全角，需提示的误译写成 `NOT 指征混杂/指示混杂`。

```bash
python3 scripts/glossary.py add --help
python3 scripts/glossary.py lint
# 在源码仓库运行测试
python3 -m unittest discover -s tests
```

如有可用的本地补充词表，可按相同的三列格式和表头保存到 `references/external-medical-translator.tsv`。它只参与查询，结果标为“外部表·未核”，不参与译文检查。

## 来源与许可

- 维护者根据翻译实践整理主表。各条目的来源和用法见备注。检查误译的思路参考 [sci-translation-skill](https://github.com/mylc2010/sci-translation-skill)，脚本由本项目编写。
- 本项目的原创脚本、说明和主表以 [CC0 1.0](LICENSE) 发布。旧版曾引用 [medical-translator](https://github.com/nian1147/medical-translator/tree/5aa12f22e305c813068ab2b85b24da7bf1a507be) 的词表。该版本未列明再分发许可，v1.1.0 起不再随包提供，本项目的 CC0 声明不涵盖第三方材料。
