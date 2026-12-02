# serviceErrorNotifier

服务报错通知小模块：业务代码捕获异常后调用 `notify()`，通过邮件（SMTP over SSL）把报错内容发给维护者。

## 使用说明

1. 复制配置模板并填入真实值（真实配置文件不要提交仓库）：

   ```bash
   cp sendEmailConfig.example.json sendEmailConfig.json
   ```

   字段说明（与 `serviceErrorNotifier.py` 读取点一致）：

   | 字段 | 说明 |
   | --- | --- |
   | `server` | SMTP 服务器地址（SSL），如 `smtp.example.com` |
   | `sender` | 发件邮箱账号 |
   | `pwd` | 发件邮箱密码 / 授权码 |
   | `senderName` | 发件人显示名 |
   | `receiver` | 收件人邮箱列表（数组） |

2. 代码里调用：

   ```python
   from serviceErrorNotifier import notify

   notify('出错啦：……')        # 默认走邮件
   notify('出错啦：……', type=1)  # 同样走邮件
   # type=2 原为 Server酱通道，代码中已注释弃用，调用为空操作
   ```

   也可以直接调用 `sendEmail(mail_content, mail_title)` 发一封邮件。

## 现状（2026-12-02）

- 代码在现代 Python（3.12）下 `import` 实测正常，纯标准库实现，无第三方依赖。
- 仓库里一直只有模板、没有真实 `sendEmailConfig.json`（含邮箱密码，本就不应进仓库；`.gitignore` 也忽略了 `*.json`，仅本模板为例外）。
- 填好真实配置后即可实际发信；Server酱通道已弃用，如需可自行换现代推送渠道。
