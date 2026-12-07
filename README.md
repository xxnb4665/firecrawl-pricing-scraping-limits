# Firecrawl 评测：免费 1,000 credits 够用吗？Hobby 到 Scale 每千页实际多少钱？哪些站点根本抓不到？（附 6 档套餐表）

Firecrawl 的免费档每月给 1,000 credits，不用绑信用卡；认真用的话，Hobby 月付 $19，年付折算 $16/月，给 5,000 credits。它最擅长的活是把公开网页变成干净 Markdown，直接塞进 RAG 或 Agent 的上下文，开箱就能用。

它抓不动的东西同样明确：Instagram、LinkedIn、Reddit 在 API 层就被按平台政策拒掉，返回 UNSUPPORTED_SITE；Google 搜索结果页在所有档位都是 0%，reCAPTCHA 加 429 直接拦住。

下面把账算清楚：credits 到底怎么扣、每 1,000 页的真实成本、哪些站点是配置问题哪些不是、自托管能不能省钱，最后给按场景的选档规则。所有价格核对到 2026 年 12 月初，Firecrawl 官方价格页标注 2026 年 9 月 4 日生效。

## 选购速览：三种人，三种买法

> **个人或小团队，每月几千页**：Hobby 年付，$16/月拿 5,000 credits、5 个并发浏览器、100 次抓取/分钟。按第三方实测的 1.225 credits/页折算，5,000 credits 实际约 4,080 页。
>
> **每月稳定几万页，要跑批量任务**：Standard 年付，$83/月拿 100,000 credits、25 并发、500 次/分钟。Hobby 的年付单页成本是它的 3.9 倍，量上来就该换档。
>
> **目标是社交平台数据或 Google 结果页**：任何档位都做不到，省下这笔钱。
>
> 👉 [从 Free 档开始跑自己的目标站点，或直接看 Hobby 年付价格](https://firecrawl.link/frvps)

## 全部 6 档套餐与当前价格

| 套餐 | credits/月 · 并发浏览器 | 月付价 | 年付折算月价 | 适合谁 | 开通 |
| --- | --- | --- | --- | --- | --- |
| Free | 1,000 · 2（10 次/分钟） | $0，无需信用卡 | — | 验证目标站点能不能抓 | [免卡开通 Free](https://firecrawl.link/frvps) |
| Hobby | 5,000 · 5（100 次/分钟） | $19 | $16 | 个人 RAG、Agent 工具、每月几千页 | [开通 Hobby](https://firecrawl.link/frvps) |
| Standard | 100,000 · 25（500 次/分钟） | $99 | $83 | 小团队生产环境、批量采集 | [开通 Standard](https://firecrawl.link/frvps) |
| Growth | 500,000 · 50 | $399 | $333 | 多客户代理商、周期性大规模刷新 | [开通 Growth](https://firecrawl.link/frvps) |
| Scale | 1,000,000 · 100 | $749 | $599 | 持续爬取、Agent 重度使用 | [开通 Scale](https://firecrawl.link/frvps) |
| Enterprise | 定制 | 定制 | 定制 | 要 SSO、零数据留存、SLA | [咨询 Enterprise](https://firecrawl.link/frvps) |

几个容易漏的细节：Free 档每月刷新 1,000 credits，官方没有提供付费试用，想试就是这一档；Standard 在价格页上标着 recommended；Scale 的年付含 1 个月 credits 顺延，Scale 以下的档位 credits 不清零就作废；Enterprise 才是 SSO、零数据留存和 SLA 的入口。

## credits 怎么扣：search、JSON 提取、interact 各有各的价

基础 scrape 和 crawl 都是 1 credit 一页，map 1 credit 一次。真正让预算失控的是这几项：

- **search**：每 10 条结果 2 credits，向上取整；结果页里被实际抓取的每一条再按抓取单独计费。跑一次 10 条结果的搜索并抓 3 页，成本是 2 + 3 = 5 credits。
- **结构化提取**：JSON schema、prompt、question、highlights 这几种格式都是 **+4 credits/页**。也就是说一次 JSON 抓取实际扣 5 credits，不是 1。
- **interact**：不带 prompt 2 credits/浏览器分钟，带 prompt 7 credits/分钟，最低按 1 分钟算。让 Agent 在页面里点几下再读，成本比直接抓高一截。
- **agent**：每天 5 次免费，之后动态计费。
- **加购**：$5 一包，Hobby 给 1,000 credits、Standard 2,000、Growth 2,500、Scale 5,000，可以设月度上限防止超支。

第三方实测给出的平均值是 **1.225 credits/页**，含重试和提取开销。按这个系数，Hobby 的 5,000 credits 实际能做约 4,080 页，比名义值少两成。

G2 上有一条评论提到，1,000 credits 在正常研究强度下大约 15 天用完，用尽后接口直接返回 HTTP 402，没有降级模式也没有缓冲期。免费档适合验证可行性，不适合当日常主力。

## 每 1,000 页的真实成本：从 $3.80 到 $0.60

把 credits 单价换算成页数，各档差距比价格标签看起来大得多。

| 套餐 | 月付 | 年付折算月 | 每 1,000 页（月付） | 每 1,000 页（年付） |
| --- | --- | --- | --- | --- |
| Hobby | $19 | $16 | $3.80 | $3.20 |
| Standard | $99 | $83 | $0.99 | $0.83 |
| Growth | $399 | $333 | $0.80 | $0.67 |
| Scale | $749 | $599 | $0.75 | 约 $0.60 |

Hobby 年付的单页成本约是 Standard 年付的 **3.9 倍**。

这里有个反直觉的地方值得算一遍：Hobby 用完之后加购 credits，$5 买 1,000 个，折合每千页 $5；而升级到 Standard 年付，每千页 $0.83。差 6 倍。如果你每月稳定抓 3,000 页以上、开始频繁加购，升档比加购便宜得多。

月付改年付在 Hobby 上省 16%，在 Scale 上从 $0.75 降到约 $0.60/千页。用量稳定的话，年付没有理由不选。

👉 [按自己的月抓取量对照这张表，选对应的套餐档位](https://firecrawl.link/frvps)

## 这些站点它抓不到，改配置也没用

ScrapingTest 在 2026 年 5 月用 20 个域名跑了一组基准，测试环境是 Hobby 年付、`/v1/scrape` 端点、Markdown 输出、每域名 30 次调用、最多 5 个并发。结果里有四类失败，性质完全不同。

**政策拒绝，任何档位都一样。** Instagram、LinkedIn、Reddit 在 API 层就被拦，返回 UNSUPPORTED_SITE 或 403。这不是反爬对抗失败，是 Firecrawl 主动不做。LinkedIn 的个人页和公司页它走第三方数据商供给，5–40 credits/页。

**Google 结果页 0%。** 每一档都被 reCAPTCHA 和 429 拦住。同一组测试里另外 15 家参评 API 有 9 家能做到 100%。要抓搜索结果页，Firecrawl 不是可选项。

**x.com 看着成功，其实没抓。** 5 次调用全部返回“成功”，内容却是 Grok 生成的约 1.9 KB 个人简介摘要，不是原页面，每次扣 30 credits。如果你要把推文原文入库，这个结果不能直接用。

**引擎侧失败。** bestbuy.com 33.3%，30 次里 20 次报 SCRAPE_SITE_ERROR，走的是 stealth 引擎；zillow.com 33.3%，19 次报 SCRAPE_ALL_ENGINES_FAILED；g2.com 83.3%。这几个属于多引擎都没跑通，换套餐不会有改善。

能被普通 GET 拿到的公开页面，Firecrawl 表现正常：GitHub、YouTube、Bing、Capterra、Booking.com 都在 90% 到 100% 之间。

## 66.5% 的平均成功率，一半要算在套餐头上

同一组基准里 Firecrawl 平均成功率 66.5%，15 家参评 API 排第 14。这个数字单看很容易劝退，拆开看结构不一样。

20 个域名里 9 个是 100%，9 个低于 90%，4 个完全没有返回页面。

**Amazon 的 53.3% 里有一半是限流。** 30 次调用中 14 次被 Hobby 的 100 次/分钟打回，真正到达 Amazon 的 16 次全部拿到正确商品页。Indeed 的 40.0% 同理，17/30 是被限流挡下的。把这两项归到“套餐吞吐不足”更准确，升到 Standard 的 500 次/分钟、25 并发，这类失败会消失。做批量任务时先看自己的峰值速率，个人档位跑几十并发的队列，失败率数字会很难看。

**速度有两个口径，都要看。** 平均响应 4.0 秒，是 15 家里最快的。但其中 6 行亚秒级数据来自 40 次复跑里命中缓存的记录，tripadvisor 的 40 次调用有 39 次是缓存命中。Firecrawl 默认缓存 2 天，追求新鲜度的场景要显式处理刷新。剔掉缓存行，平均 6.1 秒，排第三。只看 4.0 秒会高估它的实际速度，只看 6.1 秒会低估缓存带来的收益。

**成本 $16.70/千次请求，15 家里最贵。** 这个口径用的是当年的 credits 单价，和现在价格页上的换算不完全可比，但结论方向没变：Firecrawl 不是便宜的选择，它的价值在输出质量和分发渠道。

## Token 账：对 HTML 省 94%，对 trafilatura 反而多花 2.91 倍

Actual Intelligence Labs 在 2026 年 10 月 26 日发布的研究跑了 252 个页面、84 个站点、12 条抓取管线。这组数据的价值在于它把“省 token”这句话拆成了两个方向。

**对原始 HTML，省得非常多。** Firecrawl 的 Markdown 比原始 HTML 少 94% 的 token。原始 HTML 的 26,798 token 里 82% 是标签和链接，Firecrawl 压到 1,624 token，链接和 Markdown 包裹还占其中 37%。自己动手把链接目标剥掉，能再省 43%。

**对免费抽取器，反而更费。** 同样是这批页面，trafilatura 只要 487 token，BeautifulSoup 的 `get_text` 686 token，Firecrawl 是它们的 2.91 倍和 1.42 倍。内容探针命中率上 Firecrawl 是 90%，全场第一，Jina Reader 和原始 HTML 各 83%，trafilatura 66%。多出来的 token 换的是召回率和结构规整度。

**`onlyMainContent` 默认开着，有副作用。** 它把模板噪声泄漏从 92% 压到 39%，但可能连带把页脚的联系邮箱一起删掉。做线索采集这类活，建议关掉试一次。

**在 Claude Code 里挂 MCP，贵在固定开销。** 20 个查证任务，Firecrawl MCP 答对 19 个，内置 WebFetch 答对 12 个。代价是 token 4.06 倍、Claude 花费 3.13 倍（每任务 $0.0274 对 $0.0096），另外消耗约 104 credits，合每任务 5 credits 左右。

原因有两个。MCP 的 28 个工具定义每次调用固定加约 25,000 token，跟你抓什么页面无关。另外 MCP 把整页交给模型，中位 1,518 token，WebFetch 只递一份 93 token 的摘要。

判断规则可以很直接：

- 目标页能被普通 GET 拿到 → 直接 GET，配 trafilatura 或 `get_text`，token 最省。
- 目标页要 JS 渲染、或有反爬 → 用 Firecrawl，省下来的调试时间远超 credits 成本。
- Claude Code 里 WebFetch 已经能读通你的站点 → 不要挂 MCP，那 25,000 token 是每调一次付一次。
- WebFetch 在你的站点上读不到内容 → MCP 值得，19/20 对 12/20 的差距不是噪声，虽然作者自己标注了对 Jina 的领先在多重检验校正后不显著（p 0.61），样本量有限。

补充一个研究场景的数据：245 个在线 URL 里，纯 GET 加 `get_text` 能读到 228 个（93%），剩下 17 个失败中 Firecrawl 补回 16 个，Jina 补回 8 个。失败的 11 个来自 Forbes、Reuters、Bloomberg 这类直接返 401/403 的站点。也就是说，绝大多数公开页面根本不需要付费抓取器，Firecrawl 的价值集中在最后那 5%–7% 的硬骨头上。

## 自托管：4 GB 的机器跑不起来

核心引擎以 AGPL-3.0 开源，GitHub 上约 196k stars（2026 年 10 月口径），SDK 是 MIT。想省钱自己搭一套，实际门槛比想象中高。

Geekflare 在 2026 年 10 月 18 日发布的实机记录（版本 v2.11.538）值得完整看一遍。技术栈是 TypeScript/Node.js/Playwright 加 PostgreSQL、Redis、RabbitMQ。在 2 CPU 的机器上从源码构建花了 11 分钟，起来后 API 直接拒绝启动，因为 Compose 文件把 API 的 CPU 上限写死成 4 核，机器只有 2 核。

改掉配置之后，默认的 5 个队列 worker 加浏览器池把 4 GB 内存吃干，内核杀掉进程，SSH 失联约 20 分钟。改成 1 个 worker、降低并发，34 秒启动并抓下第一个页面。空闲状态下 API 单独占 1.7 GB，整栈 2.4 GB。官方没有公布最低配置要求。

功能缺口同样要算进去。自托管版本**不含**截图、页面动作、Fire-engine 反爬服务、Agent、Browser 和 dashboard；没有 SSO、角色权限、审计日志；代理只能通过环境变量配一个，轮换只有云端有；quickstart 默认关闭鉴权，暴露到公网前必须自己加一层。

好消息是端点兼容：scrape、crawl、map、search 与云端一致，云上跑通的代码改个指向就能用；LLM 抽取接自己的 OpenAI 兼容模型或 Ollama 即可。

想靠自托管省钱，在中小用量下通常不成立。你省掉的是 credits 账单，付出的是机器、构建维护、以及一整批云端独占的功能。

## 和 Jina、trafilatura、Exa、Parallel 的位置对比

只列有已核验数字的维度，同一批 252 页、84 站点的测试口径：

| 方案 | 价格 | 内容探针命中 | 每页 token（几何均值） |
| --- | --- | --- | --- |
| Firecrawl Markdown | 按 credits 计费 | 90% | 1,624 |
| 原始 HTML | 免费 | 83% | 26,798 |
| Jina Reader | 免费、无需 key | 83% | 1,949 |
| trafilatura | 免费 | 66% | 487 |

搜索侧的数据来自不同榜单，口径不能相加：

- 法律检索：581 条请求、按官方页面 URL 精确匹配，Firecrawl Government & Legal Index 76.2%，Claude Code 内置搜索 71.4%，Exa 59.6%，Parallel 54.2%。
- 开发者索引：Firecrawl 63.1%，Parallel 57.7%，Mintlify 54.6%，Exa 53.7%，原生搜索 45.4%。
- 多跳发现：Openbenchmarks 2026 年 9 月 1 日的 45 道多约束问题上，Firecrawl 排第 12/16，明显落后 Parallel。
- 搜索 token 效率：Openbenchmarks 同月榜单第 1/14；搜索加抓取的综合榜第 3，落后 TinyFish 和 Nimble。

前两项由 Firecrawl 自办并且自己出现在榜单里，官方页面也写明“Firecrawl runs these benchmarks and appears in them”，只能当作厂商视角看，不能当独立结论。后两项是第三方。

选型上，纯静态页面批量抽取，trafilatura 的 token 效率没有对手；要一个免费、不用 key 的阅读器接口做兜底，Jina Reader 更省事；要的是搜索加抓取一体、带 MCP 和官方 SDK 的分发面，才是 Firecrawl 的场子。

## 下单前：按场景选档，再确认两件事

- **一次性脚本、验证几十个页面** → Free，1,000 credits 不用绑卡，够你把自己关心的站点跑一遍。
- **每月几千页的产品或研究用途** → Hobby 年付，$16/月，5,000 credits 约合 4,080 实页。
- **批量任务、多人共用、需要 500 次/分钟** → Standard 年付，$83/月，单页成本降到 Hobby 的 1/3.9。
- **要 SSO、零数据留存、SLA** → Enterprise，起订价需要谈。
- **目标是 IG、LinkedIn、Reddit、Google 结果页** → 别买，换方案。

下单前确认两件事：

1. 价格以结算页为准。本文数字核对到 2026 年 12 月初，官方价格页标注 2026 年 9 月 4 日生效，之后是否有活动或调价，只有结算页能确认。
2. 先拿自己的目标站点在 Free 的 1,000 credits 里跑一遍。第三方基准的 66.5% 是 20 个域名的平均，你关心的那几个站点的实际成功率，只有自己跑出来才算数。

👉 [从 Free 档验证目标站点，再决定升 Hobby 还是 Standard](https://firecrawl.link/frvps)
