# shared-workflows

组织内各仓库共用的 GitHub Actions 可复用工作流。改这里一处，所有调用方下次触发时生效。

## lark-notify.yml：push 后发 Lark 通知

每次 push 到远程，向 Lark 群发一条消息，内容包括分支、推送者，以及最后一个 commit 的标题和链接。

### 接入

在业务仓库新建 `.github/workflows/lark-notify-on-push.yml`：

```yaml
name: Lark Notify on Push

on:
  push:
    branches:
      - '**'   # 所有分支

jobs:
  notify:
    uses: biconomy-all/shared-workflows/.github/workflows/lark-notify.yml@main
    secrets:
      LARK_WEBHOOK_COMMIT_URL: ${{ secrets.LARK_WEBHOOK_COMMIT_URL }}
```

然后配置 Secret `LARK_WEBHOOK_COMMIT_URL`（Lark 自定义机器人的 Webhook 地址），仓库级或组织级都可以。没配置时只会跳过通知，不会报错。

想发到别的群，就在调用方换一个 Secret 名传进来，比如：

```yaml
    secrets:
      LARK_WEBHOOK_COMMIT_URL: ${{ secrets.LARK_WEBHOOK_TEAM_B_URL }}
```

### 前提

本仓库是私有仓库时，需要在 Settings → Actions → General → Access 里允许组织内其他仓库访问，否则调用方会报找不到工作流。
