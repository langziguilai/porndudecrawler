# porndudecrawler

定时抓取 [theporndude.com](https://theporndude.com/) 的分类列表，解析并清洗跳转链接，将所有网站聚合为一个原站直链 JSON。

## 自动化（GitHub Actions）

工作流：[.github/workflows/crawl-theporndude.yml](.github/workflows/crawl-theporndude.yml)

- 定时：每日 UTC 03:23（北京时间 11:23），cron `23 3 * * *`
- 手动：Actions → **Crawl ThePornDude Directory** → **Run workflow**
- 运行流程：
  1. 从首页提取 12 个主分类；
  2. 从 other-porn-categories 的 JSON-LD 提取 67 个其他分类；
  3. 抓取 79 个分类列表页，解析每页 `.review-card[data-site-id]` 网站；
  4. 清洗 OnlyFans 联盟尾码、联盟路径及跟踪参数；对 pdude.link 与其他追踪/联盟跳转链接请求 301 Location 并归一化为原站直链；
  5. 写入 [data/theporndude.json](data/theporndude.json) 并上传 Actions artifact。
- 需要仓库权限：**Settings → Actions → General → Workflow permissions → Read and write permissions**（或在分支保护中允许 Actions 推送）。
- 仅当目录内容变化时才由 github-actions[bot] 自动提交并推送；若只有时间戳变化会复用旧 `generated_at`，不产生空提交。
- 可选仓库变量：`TPD_CONNECT_IP`（当 runner 访问 Cloudflare/DNS 异常时，通过 curl --resolve 固定 IP）；也可设置 `TPD_CONCURRENCY`、`TPD_RESOLVE_CONCURRENCY`。

## 本地运行

要求：Node.js ≥ 20，且 curl 在 PATH 中。

```bash
node scripts/crawl-theporndude.mjs --output data/theporndude.json
```

可选环境变量：

| 变量 | 默认 | 说明 |
|---|---:|---|
| `TPD_CONNECT_IP` | 空 | 固定 theporndude.com 的 Cloudflare IP |
| `TPD_CONCURRENCY` | 6 | 分类列表页并发数 |
| `TPD_RESOLVE_CONCURRENCY` | 10 | 跳转 HEAD 解析并发数 |
| `TPD_RESOLVE_CACHE` | 空 | 可选本地跳转解析缓存 JSON，仅用于调试/离线加速 |
| `TPD_SAVE_RESOLVE_CACHE` | 空 | 可选保存本次解析的跳转映射 |

## JSON 结构

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-25T01:21:10.017Z",
  "source": "https://theporndude.com/",
  "sources": {},
  "stats": {
    "categories": 79,
    "main_categories": 12,
    "other_categories": 67,
    "total_site_entries": 4485,
    "unique_site_urls": 4179,
    "direct_original_entries": 2153,
    "resolved_redirect_entries": 2332,
    "unresolved_redirects_skipped": 0
  },
  "warnings": [],
  "categories": [
    {
      "name": "Big Ass Porn Sites",
      "slug": "big-ass-porn-sites-reviews",
      "list_url": "https://theporndude.com/big-ass-porn-sites-reviews",
      "group": "other",
      "sites": [
        {
          "site_id": "26565",
          "name": "PornHub Big Ass",
          "url": "https://www.pornhub.com/video?c=4",
          "description": "...",
          "tier": "free"
        }
      ]
    }
  ]
}
```

## 说明

- 最终 `sites[].url` 全部为清洗后的原站 http(s) 地址，不包含 pdude.link、theporndude.com 评测页或跟踪跳转域。
- 少数纯追踪短链无法解析到独立产品页时，回退到品牌官方主域；条目名称/描述保留源站值。
- 该仓库只负责抓取和保存 JSON，不包含 T-Browser 应用代码。
