# 致谢与来源声明 / Attribution & Notices

## 逸尘（Yichen）· yichen-wechat-local-vault

- 作者：[逸尘（Yichen）](https://github.com/mcncarl)
- 原项目：[yichen-skills](https://github.com/mcncarl/yichen-skills)
- 具体项目：[yichen-wechat-local-vault](https://github.com/mcncarl/yichen-skills/tree/main/yichen-wechat-local-vault)

本项目最早是在逸尘的 yichen-wechat-local-vault 基础上使用和改进的，他的项目让我们第一次在新版本上完整跑通。`engine/vault.py` 中有一部分基础函数沿用或改写自他的 `vault_cli.py`：

| 本项目 `engine/vault.py` | 逸尘 `vault_cli.py` | 作用 |
|---|---|---|
| `connect` | [`connect`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L126) | 打开数据库连接 |
| `table_exists` | [`table_exists`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L139) | 判断数据表是否存在 |
| `table_columns` | [`table_columns`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L132) | 读取表字段 |
| `decode_value` | [`decode_value`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L193) | 消息内容解码与解压 |
| `split_msg_type` | [`split_msg_type`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L168) | 拆分消息主类型与子类型 |
| `type_label`、`TYPE_LABELS` | [`type_label`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L178)、`TYPE_LABELS` | 消息类型名称 |
| `message_table` | [`message_table`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L287) | 由会话 id 得到消息表名 |
| `message_dbs` | [`message_dbs`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L283) | 列出消息分片库 |
| `load_name2id` | [`load_name2id`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L291) | 读取发送人 id 映射 |
| `parse_sender_prefix` | [`parse_sender_prefix`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L396) | 解析群消息里的发送人前缀 |
| `format_content` | [`format_content`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L446)、[`media_hint`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L405) | 消息内容格式化（本项目有扩写） |
| `_row_to_message` | [`row_to_message`](https://github.com/mcncarl/yichen-skills/blob/c6e12bbe263471da14cbed6675b47e6b7b3254ae/wechat-local-vault/scripts/vault_cli.py#L471) | 数据库行转结构化消息、识别发送人（本项目有扩写） |

另外，`get_chat_history`、`_has_message_table` 的查询流程，以及 `engine/decrypt_db.py` 的逐页解密流程，参考了同一项目。

以上沿用和改写的部分，权利归逸尘所有，经作者同意在本仓库保留并公开分发，并受[原项目许可协议](https://github.com/mcncarl/yichen-skills/blob/main/LICENSE)约束。如需将这部分代码用于商业用途或再次分发，请直接联系逸尘取得授权。

> 更正（2026-12-29）：本文件此前把作者名误写，并称本仓库不包含上述项目的源码，表述不准确，特此更正并致歉。

## 本项目新增的部分

本地网页面板、引用回复与 @ 关系还原、群成员昵称反解、表情归一化、合并转发展开、图片与视频提取及图片色差修复。

## 其他参考

在密钥获取与数据库解密的技术方法上，还参考了以下公开项目：

- **[zhuyansen / wx-favorites-report](https://github.com/zhuyansen/wx-favorites-report)** — 公开描述了 macOS 微信通过 frida hook `CCKeyDerivationPBKDF` 拦截 PBKDF2 密钥派生、以及 SQLCipher 解密的技术路线。
- **chatlog、WeChatMsg、PyWxDump** — 同领域公开项目，用于技术交叉验证。

感谢以上作者。若有任何引用不当之处，请联系我们，我们会及时处理。

> 说明：本项目仅供在**你本人拥有、且有权访问**的本地数据上做个人分析使用。

---

## English summary

Parts of `engine/vault.py` (listed in the table above) are taken or adapted from `vault_cli.py` in [yichen-wechat-local-vault](https://github.com/mcncarl/yichen-skills/tree/main/yichen-wechat-local-vault), part of [yichen-skills](https://github.com/mcncarl/yichen-skills) by [Yichen (逸尘)](https://github.com/mcncarl). The query flow and the page-level decryption flow in `engine/decrypt_db.py` also reference that project. Yichen retains all rights to those parts; they are kept and distributed here with the author's consent and remain subject to the [original license](https://github.com/mcncarl/yichen-skills/blob/main/LICENSE). For commercial use or further redistribution of those parts, please contact Yichen directly.

Added by this project: the local web panel, quote-reply and @mention recovery, group nickname resolution, emoji normalization, merged-forward expansion, and image/video extraction with the color fix.
