# 全体像（誰が何にデータを送って、誰が可視化するか）

```mermaid
flowchart LR
  subgraph App["アプリケーション"]
    OTelSDK["OpenTelemetry SDK\n(メトリクス/トレース)"]
  end

  App -->|OTLP| OTelCol["OpenTelemetry Collector\n(受信/変換/転送)"]

  OTelCol -->|メトリクス(OTLP→Prom形式/remote write)| Prom["Prometheus\n(メトリクスDB/スクレイプ)"]
  OTelCol -->|トレース(OTLP)| Jaeger["Jaeger\n(トレースストレージ/検索)"]

  %% Prometheusの別経路（スクレイプ）
  Prom --- Scrape["(オプション) Prometheusが\nアプリの/metricsをスクレイプ"]

  %% 可視化
  Grafana["Grafana\n(ダッシュボード)"]
  Grafana --- Prom
  Grafana --- Jaeger
```

* **OpenTelemetry SDK**: アプリに組み込んでメトリクス/トレースを生成（OTLPで送信）
* **OpenTelemetry Collector**: ベンダーニュートラルな集約・変換・転送ハブ
* **Prometheus**: 主にメトリクス保管（Collector経由のremote writeも、直接スクレイプも可）
* **Jaeger**: トレースの保存・検索・UI
* **Grafana**: Prometheus（メトリクス）やJaeger（トレース）をデータソースとして可視化

---

# メトリクスの流れ（Metrics）

```mermaid
flowchart LR
  A["アプリ\n(OTel SDK)"]
  C["OTel Collector\n(receivers: otlp)\n(processors/exporters)"]
  P["Prometheus\n(時系列DB)"]
  G["Grafana\n(ダッシュボード)"]

  A -->|OTLP Metrics| C
  C -->|Prometheus Remote Write/Exposition| P
  G --- P

  %% オプションの直接スクレイプ
  S["/metrics(アプリ or Collecorのexporter)"]
  P -.->|HTTP scrape| S
```

* 一般には**SDK→Collector→Prometheus**（remote write または Prometheus exposition → scrape）
* **Grafana**はPrometheusをデータソースにしてダッシュボード表示

---

# トレースの流れ（Traces）

```mermaid
flowchart LR
  A["アプリ\n(OTel SDK)"]
  C["OTel Collector\n(receivers: otlp)\n(processors/exporters)"]
  J["Jaeger\n(query/storage/UI)"]
  G["Grafana\n(Explore/Panel)"]

  A -->|OTLP Traces| C
  C -->|OTLP/Jaeger exporter| J
  G --- J
```

* **SDK→Collector→Jaeger**（OTLPやJaeger exporter）
* **Grafana**はJaegerをデータソースにしてトレースを閲覧可能（Exploreでのトレース検索など）

---

必要なら、ログ（Loki）やトレース用のTempoを含めた三位一体図（Metrics/Logs/Traces）も追記できます。どの構成で運用する予定か（例：Collectorをデーモンセットにする、Prometheusはマネージドを使う等）教えてくれれば、その前提で最適な配線図にカスタマイズします。
