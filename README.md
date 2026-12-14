# 中央汇金（国家队）核心宽基 ETF 每日净买入/净卖出报表

自包含 HTML 报表（`index.html`），追踪中央汇金重仓的 23 只核心宽基 ETF 的每日资金净买卖情况，并按跟踪指数归集。

## 页面内容
- **KPI**：最新交易日 / 近一周 / 近一月 合计净买卖
- **每日净买卖合计**（近 21 交易日柱状图）
- **累计持仓金额**（最长约 3 年折线，悬停查看当日）
- **中证全指 K 线 × 每日净买卖联动**（上 K 线下净买卖柱，悬停联动查看）
- **同类指数归集汇总**（按指数加总，含最新份额与持仓市值）
- **逐日净买卖明细**（最近 10 交易日矩阵）

## 计算方法
净买入/净卖出 = (当日基金份额 − 上一交易日基金份额) × 当日单位净值（亿元）
- 份额增加 → 净买入（净申购）；份额减少 → 净卖出（净赎回）；无变化 → 0
- 数据来源：上交所/深交所每日 ETF 份额 + 基金单位净值；中证全指 K 线来自行情接口

## 每日自动更新
- **GitHub Actions**：`.github/workflows/daily-refresh.yml` 每个工作日 20:00（北京时间）自动运行
  `refresh.py` 抓取数据、重算并提交最新 `index.html`。也可在 Actions 页手动 "Run workflow"。
- **本地**：`python refresh.py` 一键刷新（约需几分钟）。

## 发布为网页
1. 本仓库在 GitHub 开启 **Settings → Pages**，Sources 选 `Deploy from a branch` → 分支 `main` 根目录。
2. 访问 `https://<你的用户名>.github.io/<仓库名>/` 即得在线报表。

## 免责声明
本报表仅用于数据观察与学习，不构成任何投资建议。净买卖为份额口径的估算，非盘中实时流量。

## 操作步骤
你仓库现状：main 分支上有 refresh.py（国家队23只ETF）、refresh_broad.py（全市场宽基）、shot_flow.py（截图）、build_flow.py，Actions 工作流实际比 README 写得更勤——每天 07:45～09:30 每15分钟一趟 + 下午16:00 + 晚上23:00（北京时间），README 里写的"工作日20:00"已经过时了，以 yml 为准。另外注意现在一次刷新会同时产出 index.html（国家队）+ broad.html（全市场宽基）两个页面。

### 步骤一：每日自动更新（GitHub Actions）怎么操作
这个不用你每天点，配好一次就行，但你要会看它跑没跑、挂了怎么手动补跑。

#### 1. 确认开关是开的（一次性）

打开 https://github.com/agilersu/national-team-etf-flow/actions
左侧点"每日自动刷新国家队ETF报表"
如果顶部提示 workflows 被禁用，点 Enable workflows 打开
仓库如果设了 private 且超额度、或 60 天无提交被 GitHub 自动停掉 scheduled run，也是在这里看到，手动 Run 一次就激活

#### 2. 手动触发一次"Run workflow"（你现在就该做一次）

进上面 Actions 页 → 右侧点 Run workflow 按钮 → Branch 选 main → 再点绿色的 Run workflow
等 5～10 分钟，页面刷新会出现一条新的 run 记录
点进去看：全绿 ✅ = 成功；红色 ❌ = 点进去看 run: python refresh.py 那一步的报错
成功后回 Code 页，看 index.html / broad.html 的提交时间是不是刚更新的（commit 信息是 chore: 每日自动刷新...）
小提醒：GitHub 的 schedule 经常延迟 10～30 分钟，这是正常的。refresh.py 在数据没更新时会"输出不变、跳过提交"，所以没新提交不代表挂了，去 Actions 里看 run 是绿色就行。

#### 3. 以后每天它自己跑，你只看结果

正常：每天早盘 07:45～09:30 每15分钟跑一趟抓"次日发布"的数据，下午16:00收盘后再跑，晚上23:00兜底
挂了：GitHub 会给你发失败邮件，你就按第2步手动 Run 一次补跑


### 步骤二：本地 python refresh.py 怎么跑

这个是在你自己电脑上跑，适合调试、或 Actions 挂了你想本地生成。
1. 第一次准备（一次性）

bash
#### 1. 把仓库拉到本地（没装 git 就去网页点 Code → Download ZIP 解压）
git clone https://github.com/agilersu/national-team-etf-flow.git
cd national-team-etf-flow

##### 2. 装依赖
pip install akshare pandas requests
##### 想连截图一起跑才需要下面这两步，否则跳过
pip install playwright
python -m playwright install chromium

2. 正常刷新（每次就敲这两行）

bash
python refresh.py          # 国家队23只，约几分钟，生成"国家队ETF每日净买入卖出报表.html" + 更新 index.html
python refresh_broad.py    # 全市场宽基，生成"全市场宽基指数基金统计.html" + broad.html
断网/接口抽风报错就多等几分钟重跑，脚本里自带重试；缓存文件（_etf_shares_cache.json 等）别删，删了下次要全量重拉几年的数据，很慢
本地双击打开生成的 .html 就能看效果；满意了再 git add/commit/push 推上去


### 步骤三：发布为网页（GitHub Pages）

这个也是一次性配置：

进 https://github.com/agilersu/national-team-etf-flow/settings/pages
Build and deployment → Source 选 Deploy from a branch
Branch 选 main + / (root) → 点 Save
等 1～3 分钟，刷新这个页面顶部会出现绿字：Your site is live at https://agilersu.github.io/national-team-etf-flow/
以后每次 Actions 自动提交新的 index.html，网页几分钟后自动跟着变，不用你管


### 两个地址：
  - ** 国家队**：
https://agilersu.github.io/national-team-etf-flow/

- **全市场宽基 **：
https://agilersu.github.io/national-team-etf-flow/broad.html




