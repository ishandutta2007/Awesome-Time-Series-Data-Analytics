# 📈 Awesome-Time-Series-Data-Analytics

![Awesome Time-Series Data Analytics](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🚀 Top Time-Series Data Analytics Tools Ecosystem



**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  

*Focused on Time-Series Forecasting, Anomaly Detection, Streaming Analytics, Signal Processing, Operational Intelligence & Visualization*  

**Last updated: December 2026**



This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Time-Series Data Analytics**. These tools analyze temporal patterns, detect real-time anomalies, forecast demand and metrics, correlate sensor/operational streams, and visualize high-frequency time-series data across IoT, finance, DevOps, and enterprise operations.



**Examples** include Palantir Time-Series Analysis, TimescaleDB, InfluxDB Cloud, QuestDB, ClickHouse, Prometheus, Anodot, Nixtla, Datadog, and Splunk (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for time-series forecasting, foundation time-series models, anomaly detection frameworks, statistical & signal-processing libraries, real-time streaming analytics engines, and time-series dashboards — ideal for data scientists, quantitative analysts, SREs, and IoT engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global Time-Series Database (TSDB) market is valued at approximately **$1.5 billion to $2.1 billion** in 2025–2026 (growing at 15%–28% CAGR), while the broader real-time and time-series analytics market spans **$12 billion to $13.7 billion**. The sector is **moderately fragmented** at the application and database layer—driven by specialized open-source and independent vendors—though it faces growing consolidation pressure from cloud hyperscalers and full-stack observability platforms bundling time-series capabilities.

## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[Palantir Foundry (Time-Series Analysis & Quiver)](https://palantir.com)** | Enterprise operational analytics platform integrating high-frequency sensor and event time series directly with semantic Ontology objects for root-cause and fleet analysis. | **$250,000–$500,000/year** for narrow commercial single-use-case deployments (multi-year enterprise subscriptions). | **Free Developer Tier (Palantir for Builders):** Forever-free learning/prototyping tier with hard compute and storage capacity caps; no production SLAs. | **~$370B–$440B** market cap (~$7.3B TTM revenue) |
| **[Datadog](https://datadoghq.com)** | Cloud observability and real-time time-series analytics platform featuring anomaly/outlier detection, forecasting monitors, and correlated metrics/traces/logs. | **$15/host/month** (Infrastructure Pro, billed annually); APM Pro starts at **$31–$40+/host/month**; Logs start at **$0.10/GB** ingested. | **Free Infrastructure Tier:** Forever-free for up to **5 hosts** and **1-day** metric retention. **Free Trial:** **14-day** full-platform trial. | **~$55B–$64B** market cap (~$4.28B TTM revenue) |
| **[Splunk Observability & Analytics](https://splunk.com)** | Enterprise operational intelligence and time-series analytics platform supporting streaming metric correlation, predictive alerting, and SPL queries. | **$15/host/month** (Infrastructure Bundle, billed annually); App & Infra Bundle **$60/host/month**; End-to-End **$75/host/month**. | **Free Edition:** Forever-free for up to **15 hosts** with basic agent observability, latency/error tracing, and infrastructure monitoring. | **$28B** acquisition valuation by Cisco (~$4.0B–$4.2B pre-acquisition revenue) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless columnar OLAP and time-series analytics platform delivering real-time aggregations, funnel/window analysis, and high compression at petabyte scale. | **Basic Plan:** Starts at **$0.218/compute unit/hour** + **$25.30/TB/month** storage (entry workloads typically **$185+/month**). | **Free Trial Only:** **$300 in free credits** valid for **30 days** across tiers (no permanent free SaaS tier). | **$15B** valuation (~$350M+ ARR) |
| **[InfluxDB Cloud (InfluxData)](https://influxdata.com)** | Serverless and dedicated cloud time-series analytics platform powered by Apache Arrow and DataFusion for real-time SQL querying of metrics and events. | **$0/month** base fee; usage-based at **~$0.0025/MB** written, **~$0.012/100** queries, and **~$0.002/GB-hour** storage. | **Free Plan:** Forever-free up to **5 MB/5 min** writes, **300 MB/5 min** queries, **30-day** retention, **10,000** series, and **2** alert checks. | **~$1B** valuation (~$30M–$75M est. annual revenue) |
| **[Timescale Cloud (TigerData)](https://tigerdata.com)** | Managed PostgreSQL time-series and real-time analytics cloud offering continuous aggregates, hyperfunctions, statistical windowing, and tiered storage. | **Performance Plan:** Starts at **$30/month** per compute (up to 4 services, 8 CPU, 32 GB RAM, 16 TB storage); Scale starts at **$36/month**. | **Free Trial Only:** **30-day** free trial (with up to **$1,000 in trial credits** via marketplace/promos; no permanent free SaaS tier). | **~$750M–$1B** valuation (private revenue) |
| **[Nixtla (TimeGPT & Nixtla Cloud)](https://nixtla.io)** | Time-series AI platform offering TimeGPT foundation forecasting models and cloud-scale anomaly detection APIs alongside its open-source ecosystem. | **Enterprise Entry:** Starts around **$12,000/month** ($144,000/year) for commercial TimeGPT deployments. | **Free Trial / Academic Tier:** **30-day** sales-assisted trial with API call caps; Academic tier grants up to **10,000 free API calls/month** for 6 months. | **~$50M–$100M** est. valuation (~$22M–$28M funding, <$1M est. revenue) |
| **[Anodot](https://anodot.com)** | AI-powered autonomous business monitoring and time-series anomaly detection platform for real-time revenue, cost, and telemetry alerting. | **Autonomous Monitoring:** Starts around **$2,000/month**; Cloud Cost/Umbrella starts at **$45,000/year** (+ $10k–$30k onboarding). | **Free Trial Only:** Sales-assisted **30–60 day** POC/pilot (or **$1 for 30 days** on AWS Marketplace; no permanent free tier). | **~$65M–$69M** funding (~$1.5M est. revenue; acquired by Glassbox) |
| **[QuestDB Cloud](https://questdb.com)** | Managed high-throughput time-series database and analytics service featuring `ASOF JOIN`, `SAMPLE BY` downsampling, and sub-millisecond SQL queries for tick data. | **Enterprise / BYOC:** Custom enterprise quotes (self-serve Cloud discontinued; third-party managed QuestDB starts at **$15/month**). | **Free Trial Only:** **30-day** Enterprise evaluation trial for non-production testing (no permanent free SaaS tier; OSS is Apache 2.0). | **~$15M+** funding (~$1.5M–$3M est. ARR) |



- **[Amazon Lookout for Metrics / AWS Timestream](https://amazon.com)**  

  Managed AWS time-series analytics and ML anomaly detection services for diagnosing operational and IoT metric deviations at scale.





## 🛠️ Open-Source GitHub Projects

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source observability and interactive time-series visualization platform supporting Prometheus, InfluxDB, TimescaleDB, ClickHouse, and alerting.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  Cloud-native systems monitoring and time-series database with a multi-dimensional data model, PromQL query language, and pull-based metrics collection.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Column-oriented OLAP database management system capable of real-time analytical queries, time-series aggregations, and petabyte-scale compression.

- **[TimesFM](https://github.com/google-research/timesfm)** [![GitHub_Stars](https://img.shields.io/github/stars/google-research/timesfm?style=social&color=white)](https://github.com/google-research/timesfm/stargazers)  
  Pretrained time-series foundation model developed by Google Research for zero-shot forecasting across diverse domains and horizons.

- **[InfluxDB](https://github.com/influxdata/influxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white)](https://github.com/influxdata/influxdb/stargazers)  
  Purpose-built open-source time-series database designed for high-write-throughput metrics, events, and real-time IoT/DevOps analytics.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Distributed stream-processing and batch-processing framework for stateful computations, event-time windowing, and real-time time-series analytics.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series SQL database built on PostgreSQL, featuring automatic time partitioning (hypertables), continuous aggregates, and compression.

- **[Prophet](https://github.com/facebook/prophet)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/prophet?style=social&color=white)](https://github.com/facebook/prophet/stargazers)  
  Forecasting procedure for Python and R that models nonlinear trends with yearly, weekly, and daily seasonality plus holiday effects.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective, and scalable open-source time-series database and monitoring solution compatible with Prometheus and InfluxDB protocols.

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-performance open-source time-series database with SQL extensions (`ASOF JOIN`, `SAMPLE BY`) optimized for financial tick data and IoT telemetry.

- **[sktime](https://github.com/sktime/sktime)** [![GitHub_Stars](https://img.shields.io/github/stars/sktime/sktime?style=social&color=white)](https://github.com/sktime/sktime/stargazers)  
  Unified open-source Python framework for machine learning with time series, covering forecasting, classification, clustering, anomaly detection, and transformations.

- **[Darts](https://github.com/unit8co/darts)** [![GitHub_Stars](https://img.shields.io/github/stars/unit8co/darts?style=social&color=white)](https://github.com/unit8co/darts/stargazers)  
  User-friendly Python library for forecasting and anomaly detection on time series, unifying ARIMA, Prophet, LightGBM, and deep learning models under a scikit-learn-style API.

- **[tsfresh](https://github.com/blue-yonder/tsfresh)** [![GitHub_Stars](https://img.shields.io/github/stars/blue-yonder/tsfresh?style=social&color=white)](https://github.com/blue-yonder/tsfresh/stargazers)  
  Automated time-series feature extraction library in Python that calculates hundreds of statistical, spectral, and temporal characteristics for ML pipelines.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)** [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Distributed SQL streaming database for real-time event processing, incremental materialized views, and time-windowed analytics.

- **[Apache IoTDB](https://github.com/apache/iotdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iotdb?style=social&color=white)](https://github.com/apache/iotdb/stargazers)  
  Integrated data management engine designed for Internet of Things (IoT) time-series data collection, storage, and edge-to-cloud analytics.

- **[Chronos](https://github.com/amazon-science/chronos-forecasting)** [![GitHub_Stars](https://img.shields.io/github/stars/amazon-science/chronos-forecasting?style=social&color=white)](https://github.com/amazon-science/chronos-forecasting/stargazers)  
  Pretrained probabilistic time-series forecasting models from Amazon Science based on language model architectures.

- **[StatsForecast](https://github.com/Nixtla/statsforecast)** [![GitHub_Stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=social&color=white)](https://github.com/Nixtla/statsforecast/stargazers)  
  Lightning-fast statistical and econometric forecasting library (AutoARIMA, AutoETS, AutoTheta) in Python compiled with Numba.

- **[NeuralForecast](https://github.com/Nixtla/neuralforecast)** [![GitHub_Stars](https://img.shields.io/github/stars/Nixtla/neuralforecast?style=social&color=white)](https://github.com/Nixtla/neuralforecast/stargazers)  
  Scalable and user-friendly neural forecasting library offering N-BEATS, N-HiTS, TFT, PatchTST, and TimeLLM implementations.



- **[StatsForecast (Nixtla)](https://github.com)**  

  Lightning-fast open-source statistical and econometric forecasting library (AutoARIMA, AutoETS, Theta, MSTL) written in Python with Numba acceleration.



- **[NeuralForecast (Nixtla)](https://github.com)**  

  Scalable, user-friendly deep learning forecasting suite featuring N-BEATS, N-HiTS, PatchTST, TFT, and Informer architectures built on PyTorch.



- **[Prophet](https://github.com)**  

  Established open-source forecasting tool from Meta designed for business time series with strong seasonal effects, holiday calendars, and trend changepoints.



- **[Chronos (Amazon Science)](https://github.com)**  

  Open-source family of pretrained time-series foundation models based on language model architectures for zero-shot probabilistic forecasting.



- **[TimesFM (Google Research)](https://github.com)**  

  Pretrained open-source Time-Series Foundation Model developed by Google Research for zero-shot univariate forecasting across diverse domains.



- **[Moirai (Salesforce Uni2TS)](https://github.com)**  

  Universal open-source time-series forecasting transformer supporting arbitrary variate counts, frequencies, and zero-shot cross-domain prediction.



- **[Lag-Llama](https://github.com)**  

  Open-source foundation model for univariate probabilistic time-series forecasting built on a decoder-only Llama architecture.



- **[STUMPY](https://github.com)**  

  Powerful, scalable open-source Python library computing Matrix Profiles for time-series motif discovery, discord/anomaly detection, and semantic segmentation.



- **[Merlion](https://github.com)**  

  Salesforce's end-to-end open-source machine learning library for time-series intelligence featuring unified anomaly detection, forecasting, and benchmarking.



- **[ADTK (Anomaly Detection Toolkit)](https://github.com)**  

  Open-source Python package for unsupervised and rule-based time-series anomaly detection using seasonal decomposition, level shifts, and persistence detectors.



- **[Kats](https://github.com)**  

  Lightweight, extensible open-source toolkit from Meta for time-series analysis including forecasting, changepoint/outlier detection, and feature extraction.



- **[aeon](https://github.com)**  

  Scikit-learn-compatible open-source Python toolkit specializing in time-series classification, clustering, regression, segmentation, and similarity search.



- **[TimescaleDB](https://github.com)**  

  Open-source PostgreSQL extension providing analytical hyperfunctions (LTTB downsampling, time-weighted averages, candlesticks) and continuous aggregates.



- **[ClickHouse](https://github.com)**  

  Ultra-fast open-source columnar analytical DBMS with native time-series functions (`asofJoin`, `windowFunnel`, `exponentialMovingAverage`) for real-time analytics.



- **[QuestDB](https://github.com)**  

  High-performance open-source time-series database engineered for financial and sensor analytics with native `ASOF JOIN`, `LATEST ON`, and `SAMPLE BY` SQL extensions.



- **[Prometheus](https://github.com)**  

  CNCF monitoring system and time-series engine featuring PromQL for real-time rate calculations, quantiles, linear regression (`predict_linear`), and alerting.



- **[Grafana](https://github.com)**  

  Leading open-source operational analytics and visualization platform for querying, correlating, and alerting on time-series metrics across 100+ data sources.



### Additional Strong Open-Source Options



- **[Apache Flink](https://github.com)** for stateful, low-latency event-time stream processing, sliding/tumbling windows, and Complex Event Processing (CEP).

- **[RisingWave](https://github.com)** for real-time SQL streaming analytics and incremental materialized views over continuous time-series streams.

- **[Perspective (FINOS)](https://github.com)** for WebAssembly-powered streaming data visualization and high-frequency financial time-series grids/charts.

- **[PyOD](https://github.com)** for comprehensive multivariate outlier and anomaly detection algorithms applicable to windowed time-series features.

- **[Apache Superset](https://github.com)** for self-hosted business intelligence with rich time-series resampling, rolling windows, and Prophet forecasting charts.



**Frameworks for building custom systems**: Combine **TimescaleDB** or **ClickHouse** (analytical time-series storage), **Apache Flink** or **RisingWave** (real-time windowing & stream correlation), **Nixtla StatsForecast / Chronos + STUMPY** (forecasting & anomaly detection), and **Grafana** or **Perspective** (interactive visualization) for a complete open-source Time-Series Data Analytics stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Time-Series-Data-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Time-Series-Data-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Time-Series-Data-Analytics**! If you find this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team or community
- ☕ **[Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**
