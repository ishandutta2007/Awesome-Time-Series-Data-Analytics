# Awesome-Time-Series-Data-Analytics

# Top Time-Series Data Analytics Tools Ecosystem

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

## SaaS/Hosted Platforms

- **[Palantir Foundry (Time-Series Analysis & Quiver)](https://palantir.com)**  
  Enterprise operational analytics platform integrating high-frequency sensor and event time series directly with semantic Ontology objects for root-cause and fleet analysis.

- **[Timescale Cloud (TigerData)](https://tigerdata.com)**  
  Managed PostgreSQL time-series and real-time analytics cloud offering continuous aggregates, hyperfunctions, statistical windowing, and tiered storage.

- **[InfluxDB Cloud (InfluxData)](https://influxdata.com)**  
  Serverless and dedicated cloud time-series analytics platform powered by Apache Arrow and DataFusion for real-time SQL querying of metrics and events.

- **[QuestDB Cloud](https://questdb.com)**  
  Managed high-throughput time-series database and analytics service featuring `ASOF JOIN`, `SAMPLE BY` downsampling, and sub-millisecond SQL queries for tick data.

- **[ClickHouse Cloud](https://clickhouse.com)**  
  Serverless columnar OLAP and time-series analytics platform delivering real-time aggregations, funnel/window analysis, and high compression at petabyte scale.

- **[Anodot](https://anodot.com)**  
  AI-powered autonomous business monitoring and time-series anomaly detection platform for real-time revenue, cost, and telemetry alerting.

- **[Nixtla (TimeGPT & Nixtla Cloud)](https://nixtla.io)**  
  Time-series AI platform offering TimeGPT foundation forecasting models and cloud-scale anomaly detection APIs alongside its open-source ecosystem.

- **[Datadog](https://datadoghq.com)**  
  Cloud observability and real-time time-series analytics platform featuring anomaly/outlier detection, forecasting monitors, and correlated metrics/traces/logs.

- **[Splunk Observability & Analytics](https://splunk.com)**  
  Enterprise operational intelligence and time-series analytics platform supporting streaming metric correlation, predictive alerting, and SPL queries.

- **[Amazon Lookout for Metrics / AWS Timestream](https://amazon.com)**  
  Managed AWS time-series analytics and ML anomaly detection services for diagnosing operational and IoT metric deviations at scale.


## Open-Source GitHub Projects

- **[Darts](https://github.com)**  
  User-friendly Python library for forecasting and anomaly detection on time series, unifying ARIMA, Prophet, LightGBM, and deep learning models under a scikit-learn-style API.

- **[sktime](https://github.com)**  
  Unified open-source Python framework for machine learning with time series, covering forecasting, classification, clustering, anomaly detection, and transformations.

- **[tsfresh](https://github.com)**  
  Automated time-series feature extraction library in Python that calculates hundreds of statistical, spectral, and temporal characteristics for ML pipelines.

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

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
