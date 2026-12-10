# best-cf-ip-scanner

Cloudflare 优选 IP 列表（软路由定时扫描产出）。

- **`addressesapi.txt`** —— 按国家分组的优选 IP，格式 `IP:端口#国家 旗帜`

采集：iStoreOS 软路由 Docker 容器 `best-cf-ip-scanner`，每轮先做 TCP 握手筛选，
再用 Cloudflare 边缘端点（`/cdn-cgi/trace` 的 colo）校验。采样 `SAMPLE_STRIDE=128`，
单轮约 1.5 小时。当前覆盖 HK / TW / JP / US / KR。
