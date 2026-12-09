# kuaiying-image

用 GitHub Actions 把 [kaixin88/kuaiying](https://github.com/kaixin88/kuaiying)（快影自动追剧，MIT）构建成 Docker 镜像，发布到 `ghcr.io/yangjarod117/kuaiying`。

- 每 6 小时检查一次上游最新提交，有新提交就构建，标签 `latest` 和 `sha-<上游短提交>`。
- 也可以在 Actions 里手动运行，勾选 force 强制重新构建。
- 只构建 linux/amd64。
