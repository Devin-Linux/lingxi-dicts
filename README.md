# 灵犀拼音词库（lingxi-dicts）

[灵犀拼音（lingxi）](https://github.com/Devin-Linux/lingxi) 配套的系统词库，Rime dict.yaml 格式。

## 文件说明

| 文件 | 说明 |
|---|---|
| core.dict.yaml | 系统核心词库 v3（2026-12-04 清洗版），约 186 万条；词频加权 |
| community.dict.yaml | 单字层（41448 字，37,516 条）；搜狗层已随 v3 清洗整层撤除 |
| en_words.tsv | 英文词表（8.2 万条，按常用度排序，供中英混输补全） |

> v3 清洗的删除清单（人名/破句/书影名/标题/歌词/机构/长句过滤记录）仅在各机本地留档，**不随本仓库发布**——内容含第三方词库/歌词等原文，不适合公开分发。

## 使用

克隆/下载后放到输入法的词典目录即可：

- Linux：`~/.local/share/lingxi/cn_dicts/`（或用环境变量 `LINGXI_DICT_DIR` 指向本目录）
- 安装细节、换装与回滚见主仓库 [docs/INSTALL.md](https://github.com/Devin-Linux/lingxi/blob/master/docs/INSTALL.md) 第 2 节

## 清洗与重放

词库清洗规则与重放方法：主仓库 `scripts/dict_tools/clean_dicts.py`（确定性脚本，双机各跑一次即一致）。
学习词（权重 ≥100000）恒保留；两文件合并加载、个人词库优先。

## 数据来源与许可

本仓库以 **GPL-3.0** 发布（见 [LICENSE](LICENSE)），因主体数据派生自 GPL-3.0 的上游；各文件来源与许可如下：

| 文件 | 来源 | 许可 |
|---|---|---|
| core.dict.yaml | 派生自 [rime-ice（雾凇拼音）](https://github.com/iDvel/rime-ice) `cn_dicts`（GPL-3.0）：`8105`/`base`/`ext` 三列原样复制，`41448`/`others` 补权重，`tencent` 按字表自动注音（转换脚本 `upgrade_from_rime_ice.py`），再经 v3 清洗 | GPL-3.0 |
| community.dict.yaml | 单字层 `41448`，同派生自 rime-ice | GPL-3.0 |
| en_words.tsv | 派生自 Debian 系统词典 `cracklib-small` 与 `american-english`，过滤+排序生成（`make_en_words.py`） | LGPL-2.1（cracklib 派生部分）+ SCOWL 条款 |

上游各层的原始数据来源（详见 rime-ice 各词典文件头）包括：《通用规范汉字表》8105 字表（Wiktionary 汉语拼音索引）、25 亿字语料汉字字频表、华宇野风系统词库、清华大学开源词库 THUOCL、现代汉语常用词表、腾讯词向量（[Tencent AILab](https://ai.tencent.com/ailab/nlp/zh/download.html)）等。

**搜狗细胞词库说明**：早期版本曾收录抓取自搜狗细胞词库的词层（scel 解析），已于 2026-12-04 v3 清洗**整层撤除**，本仓库及任何公开产物不再包含该来源数据。

### en_words.tsv 上游声明

SCOWL（Spell Checker Oriented Word Lists），Copyright 2000-2011 by Kevin Atkinson：

> Permission to use, copy, modify, distribute and sell these word lists, the associated scripts, the output created from the scripts, and its documentation for any purpose is hereby granted without fee, provided that the above copyright notice appears in all copies and that both that copyright notice and this permission notice appear in supporting documentation. Kevin Atkinson makes no representations about the suitability of this array for any purpose. It is provided "as is" without express or implied warranty.

cracklib 词表（Alec Muffett / Nathan Neulinger 等）以 LGPL-2.1 再分发，来源：<https://github.com/cracklib/cracklib>。
