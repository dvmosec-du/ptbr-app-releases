# 两端共用的云端词库

Android 2.7.0、Harmony 0.5.0 开始读取同一份 `catalog.json`。内置一份可离线启动的快照；“下载 / 更新词库”下载新版至本机，**下次完整重新启动应用生效**，不触碰复习、收藏和个人播放列表。下载功能是手动触发，不暗中上传数据。

发布源：`https://raw.githubusercontent.com/dvmosec-du/ptbr-app-releases/content-feed/catalog.json`。
这是公共学习内容，不含密钥、用户信息或学习记录。schemaVersion 是协议版本，version 是独立于应用版本的内容版本，只能递增。

## 内容维护

1. 修改 `content/words_*.txt`、`content/phrases*.txt` 后运行 `python tools/build_content.py`。保留原有 ID 对应含义；新增含义使用新 ID，不让旧学习记录指向另一词。
2. `content/catalog-review.json` 是按稳定 ID 的人工整理层，记录分类/释义/学习优先级修改及原因。低频词保留点查与旧记录，不加入默认听读。不能在此覆盖葡语原文或例句。
3. 提升 `catalog/version.json` 的 version，修改 label。
4. 执行 `python tools/build_cloud_catalog.py`，生成 Android 资源、Harmony 资源和独立发布文件。两个客户端使用相同字节内容。
5. 执行 `node --test harmony/tests/*.test.mjs`。构建器按“词语/句子 + 分类 + 日常/工作”分组；先放词语再放句子，忽略大小写和标点（保留重音）去掉重复葡语，句子中与已收录词语相同、或与另一句同一中文释义且大部分词相同的变体也不进列表（仍保留在词库中），再顺序切为最多 80 条。只有同类最后一册可以不足 80，绝不跨类或重复凑数。
6. 发布到公共仓库 `content-feed` 分支：先发布新的 `audio/` 文件，最后发布 `catalog.json`。新版客户端下载只更新内容，无需再次打包应用。

本次调整 1,463 条记录的分类或学习属性，重点拆分“日常生活”、把“沟通求助/会议办公”内的工厂对话放回工作范围。保留全部词句 ID 和葡语朗读文本；**这不是对全部一万余条内容完成逐句人工语言审校的声明**。

## 新增/修改葡语与发音

- 现有录音按精确文本匹配，绝不将旧录音绑定到新文本。
- 新朗读文本使用经过验证的巴西葡语 AAC/M4A；在 `catalog/voices.json` 列出 `[{"text":"葡语原文","sha256":"文件SHA256","bytes":12345}]`，文件放 `catalog/audio/<sha256>.m4a`。哈希按文件完整字节计算。
- 每个新学习词的原文/例句、短句原文/例句都必须有原有录音或新文件。客户端下载先检查覆盖，再下载并校验字节数和 SHA-256，全部成功才替换词库。失败时旧版继续可用。
- 单音频最大 10 MB，新增音频合计最大 256 MB，catalog JSON 最大 8 MB，最多 30,000 条内容/2,000 个列表。
- 普通改分类、中文释义或列表拆分不改语音文本，因此本次不用重下原有语音。
- 本协议不包含新的词形规则或通用 AI 模型；新增词仍可显示、播放和学习，但未附词形规则的变位查询不能假定已有支持。

## 鸿蒙语音包

- `voice/pack.json` 描述鸿蒙版可下载的语音包：版本、录音索引、`voice.bank` 的总大小与 SHA-256，以及各分段地址。
- 分段放在 `voice-pack` 分支（`v3/voice.bank.000…`，每段约 28 MB，因为 git 托管单个文件不能超过 100 MB）。
- App 在“我的 → 内容更新”里下载：逐段校验后拼接，整体再校验一次，通过后才启用；失败或取消时继续用原来的录音。
- 发布新语音包：用 `harmony/tools/prepare_assets.py` 生成，切成分段放到 `voice-pack` 分支新目录（如 `v4/`），再把 `voice/pack.json` 的版本号、索引和分段信息改成新的。

## 与翻译项目的关系

`meeting-captions-harmony/tools/glossary/README.md` 确认已有从本仓库导入术语的流程，目前使用固定快照。新生成的 `glossary.json` 提供 field=true 且 learn=true 的术语以及来源 ID，可作为该翻译项目下一次更新的输入。该项目自身的审校译法、用户自定义词优先，日常短句不作为强制术语。**本轮没有改动或发布会议字幕应用，不声称它已经自动同步云端。**

- `catalog-version.json` 是几百字节的版本说明（version、label、lists、downloadBytes），应用启动时先查它，有新版才提醒下载整个词库。发布新词库时和 `catalog.json` 一起更新，最后发布。
