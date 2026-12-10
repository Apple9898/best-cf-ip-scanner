# best-cf-ip-scanner

Cloudflare 优选 IP 扫描器（[LancelotRar/self-hosted-best-cf-ip-scanner](https://github.com/LancelotRar/self-hosted-best-cf-ip-scanner)）
在软路由上的产物归档，方便直接查看。

## 文件说明

| 文件 | 说明 |
|---|---|
| `addressesapi.txt` | 按国家分组的优选 IP，格式 `IP:端口#国家 旗帜`；这是订阅生成器实际取用的那份 |
| `GLOBAL20.txt` | 全球综合排名前 20 |
| `GLOBAL50.txt` | 全球综合排名前 50 |
| `GLOBAL100.txt` | 全球综合排名前 100 |
| `GLOBAL200.txt` | 全球综合排名前 200 |
| `GLOBAL400.txt` | 全球综合排名前 400 |

## 采集方式

- 运行位置：iStoreOS 软路由，Docker 容器 `best-cf-ip-scanner`
- 每轮流程：候选地址库 → TCP 握手筛选 → Cloudflare 边缘端点校验（`/cdn-cgi/trace` 的 colo）
- 采样：`SAMPLE_STRIDE=128`（每 128 个地址抽 1 个），单轮约 1.5 小时
- 当前覆盖：HK / TW / JP / US / KR（不含 SG —— SG 走自有新加坡 VPS）

## 注意

`detail.csv`（每轮约 850KB）不在此仓库，避免仓库体积逐日膨胀；需要时从软路由
`/root/best-cf-ip-scanner/output/detail.csv` 取。
