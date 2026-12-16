# 来源支持状态

**简体中文** | [English](source-status.en.md)

[返回来源列表](sources.md)

每行对应一项具体能力。**支持 · 适配通过**表示本次环境中的实际样例返回了内容；它不是持续可用或准确率保证。受限、无命中和待配置仍表示已支持，但本次未验证成功。搜索与阅读分别记录。

历史完整快照：2026-11-05 19:22，北京时间。公开记录不包含凭据和账号专属错误详情。[查看脱敏测试结果](../evaluations/reports/2026-11-05-source-status.json)。

最近公开巡检：2026-12-15T03:44:33+08:00 · 样例七天后标记过期。[公开状态数据](source-health.json)。

[查看持续巡检](https://github.com/wjason/xcoze-search/actions/workflows/source-check.yml) · [11 月 9 日本地巡检](../evaluations/reports/2026-11-09-public-source-check.json)。下表保留完整支持快照，包括浏览器与带 Key 的能力。

[11 月 16 日专项检查](../evaluations/reports/2026-11-16-native-search.md)补充历史快照，更新行单独标明检查日期。

[能源电力与招投标实测](../evaluations/reports/2026-11-16-energy-procurement.md)覆盖能源局档案、公共资源查询和南网列表，运行时禁用 Exa、Parallel。

## 搜索来源

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| Bing public RSS | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (结果不相关) |
| 360 public HTML search | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (访问受限, HTTP 302) |
| DuckDuckGo public HTML | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (出现验证, HTTP 202) |
| Exa hosted MCP (keyless) | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Parallel Search MCP (anonymous) | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Python / pandas / SQLAlchemy 文档索引 | 官方文档目录与索引 | 2026-12-15 | 支持 · 适配通过 |
| MDN 英文文档 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Kubernetes / Rust 官方文档索引 | 官方文档目录与索引 | 2026-12-15 | 支持 · 适配通过 |
| Go 标准库包与符号 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 巨潮资讯公告 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 国家统计局站内搜索 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 国家能源局公开文件与发布档案 | 有限档案/指定列表页 | 2026-12-15 | 支持 · 适配通过 |
| 公共资源公告检索 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 南网公开采购列表 | 有限档案/指定列表页 | 2026-12-15 | 支持 · 适配通过 |
| GitHub public repositories | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Hacker News / Algolia | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Wikipedia (English / 中文) | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Stack Exchange questions | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| arXiv preprints | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Crossref DOI metadata | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| npm public package registry | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| crates.io Rust packages | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| GitLab.com public projects | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Europe PMC literature | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Hugging Face public models | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Open Library books | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| DataCite research records | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Zenodo research records | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| Wikidata entities | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| NASA Image and Video Library | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| U.S. Federal Register | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| World Bank indicators | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (请求失败) |
| USGS recent earthquake feed | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 中国政府网最新政策栏目 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 国家发展改革委通知栏目 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 国家统计局数据发布栏目 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 国家能源局首页资讯 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 工业和信息化部政务公开 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 生态环境部新闻发布 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 应急管理部统计数据 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次无命中 |
| 中国人民银行金融统计 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 全国公共资源交易平台 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次无命中 |
| 商务部首页新闻 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 中国证监会首页信息 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 中国政府采购网首页公告 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (访问受限, HTTP 403) |
| 中国科学院首页科研动态 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 中国地质调查局首页要闻 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 新华网首页新闻 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 适配通过 |
| 南网官网关键词搜索 | 搜索结果与来源链接 | 2026-12-15 | 支持 · 本次受限 (请求失败) |

## 网页与社区阅读

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| Exa MCP 网页阅读 | 原文或单帖读取 | 2026-12-15 | 支持 · 适配通过 |
| GitHub README | 原文或单帖读取 | 2026-12-15 | 支持 · 本次受限 (访问受限, HTTP 403) |
| Hacker News 单条 | 原文或单帖读取 | 2026-12-15 | 支持 · 适配通过 |
| Jina Reader | 原文或单帖读取 | 2026-12-15 | 支持 · 本次受限 (访问受限, HTTP 401) |
| 官方站点原生读取 | 原文或单帖读取 | 2026-12-15 | 支持 · 适配通过 |
| Python 社区主帖 | 原文或单帖读取 | 2026-12-15 | 支持 · 适配通过 |
| Rust 社区主帖 | 原文或单帖读取 | 2026-12-15 | 支持 · 适配通过 |
| V2EX 社区主帖 | 原文或单帖读取 | 2026-12-15 | 支持 · 本次受限 (未取得正文) |

## 订阅与栏目

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| 中新网即时新闻 RSS | 当前订阅窗口 | 2026-12-15 | 支持 · 适配通过 |
| 中新网财经 RSS | 当前订阅窗口 | 2026-12-15 | 支持 · 适配通过 |
| 香港政府开放数据更新 RSS | 当前订阅窗口 | 2026-12-15 | 支持 · 适配通过 |
| BBC World RSS | 当前订阅窗口 | 2026-12-15 | 支持 · 适配通过 |
| 中国政府网最新政策栏目 | 当前订阅窗口 | 2026-12-15 | 支持 · 适配通过 |

## 社区热点

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| Bilibili public hotwords | 公开榜单快照 | 2026-12-15 | 支持 · 适配通过 |
| Zhihu public hot list | 公开榜单快照 | 2026-12-15 | 支持 · 适配通过 |
| V2EX public hot topics | 公开榜单快照 | 2026-12-15 | 支持 · 适配通过 |

## 网站定向搜索

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| 知乎 (`zhihu.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 小红书 (`xiaohongshu.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 微博 (`weibo.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| YouTube (`youtube.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| B 站 (`bilibili.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| Reddit (`reddit.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| X (`x.com`) | 网站公开索引 | 2026-12-15 | 支持 · 本次无命中 |
| V2EX (`v2ex.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 豆瓣 (`douban.com`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 国家数据 (`data.stats.gov.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 中国气象数据中心 (`data.cma.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 中国天气网 (`weather.com.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 上海证券交易所 (`sse.com.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 深圳证券交易所 (`szse.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 北京证券交易所 (`bse.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 国家标准公开系统 (`openstd.samr.gov.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 国家法律法规数据库 (`flk.npc.gov.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 国家航天局 (`cnsa.gov.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 科学数据银行 (`scidb.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 中国地震台网 (`ceic.ac.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 国家海洋预报台 (`nmefc.cn`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |
| 香港天文台 (`hko.gov.hk`) | 网站公开索引 | 2026-12-15 | 支持 · 适配通过 |

## 浏览器搜索

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| 360 | 本机可选浏览器 | 2026-11-05 | 支持 · 适配通过 |
| bing | 本机可选浏览器 | 2026-11-05 | 支持 · 本次受限 (未取得结果) |
| google | 本机可选浏览器 | 2026-11-05 | 支持 · 本次受限 (出现验证) |

## 使用自己 Key 的服务

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| DeepSeek | 需配置对应服务 Key | 2026-11-05 | 支持 · 本次受限 |
| 腾讯元宝搜索 | 需配置对应服务 Key | 2026-11-05 | 支持 · 待配置验证 |
| Tavily | 需配置对应服务 Key | 2026-11-05 | 支持 · 待配置验证 |
| Exa | 需配置对应服务 Key | 2026-11-05 | 支持 · 待配置验证 |
| Brave Search | 需配置对应服务 Key | 2026-11-05 | 支持 · 待配置验证 |
| 博查 | 需配置对应服务 Key | 2026-11-05 | 支持 · 待配置验证 |

## 使用 Key 的网页读取

| 来源或能力 | 适配范围 | 最近检查 | 状态 |
|---|---|---|---|
| DeepSeek · 网页读取 | 需配置 Key 的正文读取 | 2026-11-05 | 支持 · 待验证 |
| Tavily · 网页读取 | 需配置 Key 的正文读取 | 2026-11-05 | 支持 · 待配置验证 |
| Exa · 网页读取 | 需配置 Key 的正文读取 | 2026-11-05 | 支持 · 待配置验证 |

## 待支持的行业能力

| 能力 | 状态 |
|---|---|
| 政府采购网全站关键词搜索 | 待支持 · 实测出现访问频繁提示 |
| 南网全站关键词搜索 | 待支持 · 实测 HTTP 403 |
| 国家电网搜索 | 待支持 · 尚未验证 |

已支持的首页和公开列表能力在上方单独列出。

## 待支持的候选

以下为调研候选，后续会根据价值和可行性逐步评估。已有部分搜索能力的来源不在此重复列出；当前能力见上表。[完整调研](https://github.com/wjason/xcoze-search/blob/main/research/free-sources-2026-11.md)。

<details>
<summary>通用搜索 (6)</summary>

| 候选来源 | 状态 |
|---|---|
| [Parallel Search MCP](https://parallel.ai/mcp) | 待支持 |
| [DuckDuckGo Instant Answer](https://duckduckgo.com/api) | 待支持 |
| [Firecrawl](https://www.firecrawl.dev/pricing) | 待支持 |
| [Serper](https://serper.dev/) | 待支持 |
| [SerpApi](https://serpapi.com/pricing) | 待支持 |
| [Search1API](https://s1.dev/docs/essentials/credits-and-limits) | 待支持 |

</details>

<details>
<summary>技术文档 (7)</summary>

| 候选来源 | 状态 |
|---|---|
| [Microsoft Learn MCP](https://learn.microsoft.com/en-us/training/support/mcp) | 待支持 |
| [MDN MCP](https://developer.mozilla.org/en-US/mcp) | 待支持 |
| [Cloudflare Docs MCP](https://developers.cloudflare.com/workers/get-started/prompting/) | 待支持 |
| [OpenAI Docs MCP](https://developers.openai.com/resources/docs-mcp) | 待支持 |
| [Context7](https://github.com/upstash/context7) | 待支持 |
| [docs.rs crate documentation](https://docs.rs/) | 待支持 |
| [Read the Docs / llms.txt publisher docs](https://docs.readthedocs.com/platform/stable/reference/sitemaps.html) | 待支持 |

</details>

<details>
<summary>新闻 (12)</summary>

| 候选来源 | 状态 |
|---|---|
| [CCTV / CGTN RSS](https://english.cctv.cn/rss/) | 待支持 |
| [Xinhua RSS](https://www.xinhuanet.com/english/rss/index.htm) | 待支持 |
| [DW RSS](https://rss.dw.com/rdf/rss-en-all) | 待支持 |
| [UN News RSS](https://news.un.org/en/rss-feeds) | 待支持 |
| [NASA news feeds](https://www.nasa.gov/rss-feeds/) | 待支持 |
| [GDELT DOC / Context](https://blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/) | 待支持 |
| [Google News RSS](https://news.google.com/) | 待支持 |
| [Guardian Open Platform](https://open-platform.theguardian.com/access/) | 待支持 |
| [NewsAPI.org](https://newsapi.org/pricing) | 待支持 |
| [GNews](https://gnews.io/pricing) | 待支持 |
| [NewsData.io](https://newsdata.io/pricing) | 待支持 |
| [TheNewsAPI](https://www.thenewsapi.com/pricing) | 待支持 |

</details>

<details>
<summary>中国政务 (2)</summary>

| 候选来源 | 状态 |
|---|---|
| [Beijing / Shanghai / Shenzhen open-data portals](https://data.sh.gov.cn/) | 待支持 |
| [data.gov.tw](https://data.gov.tw/) | 待支持 |

</details>

<details>
<summary>国际政务 (6)</summary>

| 候选来源 | 状态 |
|---|---|
| [SEC EDGAR public data](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | 待支持 |
| [GOV.UK content/search](https://docs.publishing.service.gov.uk/apis.html) | 待支持 |
| [UK legislation](https://www.legislation.gov.uk/developer) | 待支持 |
| [Eurostat](https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access) | 待支持 |
| [OECD SDMX](https://www.oecd.org/en/data/insights/data-explainers/2024/09/api.html) | 待支持 |
| [api.data.gov / govinfo / Congress APIs](https://api.data.gov/) | 待支持 |

</details>

<details>
<summary>科研 (20)</summary>

| 候选来源 | 状态 |
|---|---|
| [dblp](https://dblp.org/faq/How+to+use+the+dblp+search+API.html) | 待支持 |
| [NCBI PubMed / PMC E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | 待支持 |
| [HAL](https://api.archives-ouvertes.fr/docs) | 待支持 |
| [OpenAIRE](https://graph.openaire.eu/develop/api.html) | 待支持 |
| [Figshare public articles](https://docs.figshare.com/) | 待支持 |
| [bioRxiv / medRxiv](https://api.biorxiv.org/) | 待支持 |
| [ClinicalTrials.gov](https://clinicaltrials.gov/data-api/api) | 待支持 |
| [OpenReview public notes](https://docs.openreview.net/) | 待支持 |
| [Internet Archive search](https://archive.org/developers/) | 待支持 |
| [Library of Congress](https://www.loc.gov/apis/) | 待支持 |
| [Wikisource](https://www.mediawiki.org/wiki/API:Main_page) | 待支持 |
| [OpenAlex](https://help.openalex.org/access/pricing/) | 待支持 |
| [Semantic Scholar](https://www.semanticscholar.org/product/api) | 待支持 |
| [CORE](https://core.ac.uk/services/api) | 待支持 |
| [Unpaywall](https://unpaywall.org/products/api) | 待支持 |
| [Google Books API](https://developers.google.com/books/docs/v1/using) | 待支持 |
| [Europeana](https://pro.europeana.eu/page/apis) | 待支持 |
| [DOAJ](https://doaj.org/api/docs) | 待支持 |
| [NASA ADS](https://ui.adsabs.harvard.edu/help/api/) | 待支持 |
| [BASE](https://www.base-search.net/about/en/about_develop.php) | 待支持 |

</details>

<details>
<summary>软件与代码 (12)</summary>

| 候选来源 | 状态 |
|---|---|
| [Codeberg / Forgejo](https://codeberg.org/api/swagger) | 待支持 |
| [Gitee API](https://gitee.com/api/v5/swagger) | 待支持 |
| [PyPI JSON / Simple](https://docs.pypi.org/api/) | 支持 · 精确包名查询 |
| [Maven Central](https://central.sonatype.org/search/rest-api-guide/) | 待支持 |
| [NuGet](https://learn.microsoft.com/en-us/nuget/api/search-query-service-resource) | 支持 · 适配通过 |
| [Packagist](https://packagist.org/apidoc) | 支持 · 适配通过 |
| [RubyGems](https://guides.rubygems.org/rubygems-org-api/) | 待支持 |
| [Go module proxy](https://go.dev/ref/mod#module-proxy) | 待支持 |
| [Docker Hub](https://docs.docker.com/reference/api/hub/latest/) | 待支持 |
| [searchcode MCP](https://searchcode.com/) | 待支持 |
| [grep.app MCP](https://vercel.com/blog/grep-a-million-github-repositories-via-mcp) | 待支持 |
| [Libraries.io](https://libraries.io/api) | 待支持 |

</details>

<details>
<summary>社区 (6)</summary>

| 候选来源 | 状态 |
|---|---|
| [DEV.to / Forem](https://developers.forem.com/api) | 待支持 |
| [Lobsters](https://lobste.rs/) | 待支持 |
| [Lemmy public instances](https://join-lemmy.org/api/) | 待支持 |
| [Mastodon](https://docs.joinmastodon.org/methods/search/) | 待支持 |
| [Bluesky public AppView](https://docs.bsky.app/docs/advanced-guides/api-directory) | 待支持 |
| [Cnblogs RSS](https://www.cnblogs.com/) | 待支持 |

</details>

<details>
<summary>知识与素材 (6)</summary>

| 候选来源 | 状态 |
|---|---|
| [Wikimedia Commons](https://commons.wikimedia.org/wiki/Commons:API) | 待支持 |
| [Openverse](https://docs.openverse.org/api/) | 待支持 |
| [GBIF](https://www.gbif.org/developer/summary) | 待支持 |
| [iNaturalist](https://api.inaturalist.org/v1/docs/) | 待支持 |
| [ROR](https://ror.readme.io/docs/rest-api) | 待支持 |
| [ORCID public API](https://info.orcid.org/documentation/integration-guide/orcid-api-2/) | 待支持 |

</details>

<details>
<summary>档案 (3)</summary>

| 候选来源 | 状态 |
|---|---|
| [Common Crawl URL Index](https://index.commoncrawl.org/) | 待支持 |
| [Wayback / CDX](https://archive.org/developers/wayback-cdx-server.html) | 待支持 |
| [Arquivo.pt](https://arquivo.pt/api) | 待支持 |

</details>

<details>
<summary>环境与能源 (8)</summary>

| 候选来源 | 状态 |
|---|---|
| [NOAA NCEI data service](https://www.ncei.noaa.gov/support/access-data-service-api-user-documentation) | 待支持 |
| [weather.gov API](https://www.weather.gov/documentation/services-web-api) | 待支持 |
| [EIA Open Data](https://www.eia.gov/opendata/) | 待支持 |
| [ENTSO-E Transparency](https://transparency.entsoe.eu/) | 待支持 |
| [Open-Meteo](https://open-meteo.com/en/pricing) | 待支持 |
| [OpenStreetMap Nominatim](https://operations.osmfoundation.org/policies/nominatim/) | 待支持 |
| [Overpass public API](https://wiki.openstreetmap.org/wiki/Overpass_API) | 待支持 |
| [GeoNames](https://www.geonames.org/export/web-services.html) | 待支持 |

</details>

<details>
<summary>平台接口 (4)</summary>

| 候选来源 | 状态 |
|---|---|
| [X API](https://docs.x.com/x-api/getting-started/pricing) | 待支持 |
| [Reddit Data API](https://redditinc.com/policies/data-api-terms) | 待支持 |
| [WeChat / Sogou WeChat](https://mp.weixin.qq.com/) | 待支持 |
| [Douyin / Kuaishou](https://developer.open-douyin.com/) | 待支持 |

</details>

<details>
<summary>专利 (4)</summary>

| 候选来源 | 状态 |
|---|---|
| [USPTO Open Data Portal](https://data.uspto.gov/apis/api-catalog) | 待支持 |
| [EPO Open Patent Services](https://www.epo.org/en/searching-for-patents/data/web-services/ops) | 待支持 |
| [Google Patents](https://patents.google.com/) | 待支持 |
| [CNIPA public services](https://www.cnipa.gov.cn/) | 待支持 |

</details>

<details>
<summary>金融 (8)</summary>

| 候选来源 | 状态 |
|---|---|
| [FRED](https://fred.stlouisfed.org/docs/api/fred/) | 待支持 |
| [US BLS public data](https://www.bls.gov/developers/) | 待支持 |
| [US Census data APIs](https://www.census.gov/data/developers/data-sets.html) | 待支持 |
| [Tushare](https://tushare.pro/document/1) | 待支持 |
| [BaoStock](https://www.baostock.com/) | 待支持 |
| [CoinGecko Demo API](https://docs.coingecko.com/reference/setting-up-your-api-key) | 待支持 |
| [Yahoo Finance public pages](https://finance.yahoo.com/) | 待支持 |
| [Stooq historical data](https://stooq.com/db/h/) | 待支持 |

</details>

<details>
<summary>音频 (3)</summary>

| 候选来源 | 状态 |
|---|---|
| [Apple iTunes Search API](https://performance-partners.apple.com/search-api) | 待支持 |
| [Podcast Index](https://podcastindex-org.github.io/docs-api/) | 待支持 |
| [Listen Notes](https://www.listennotes.com/api/pricing/) | 待支持 |

</details>
