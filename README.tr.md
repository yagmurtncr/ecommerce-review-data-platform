# 🛒 E-Ticaret Yorum Zekâsı Platformu: binlerce ürün yorumunu temiz ve güvenilir içgörüye dönüştürün

<p>
  <img src="https://github.com/yagmurtncr/ecommerce-review-data-platform/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white" />
  <img src="https://img.shields.io/badge/DistilBERT-FFD21E?logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

> **E-ticaret yorumları için uçtan uca toplu + gerçek zamanlı veri platformu.**
> Kafka akışı, MinIO üzerinde Spark ile çalışan **Bronze → Silver → Gold** veri gölü,
> **veri kalitesi kapıları**, bir **PostgreSQL yıldız şeması** ve duygu / konu /
> anomali ML katmanı; hepsi FastAPI, Elasticsearch ve bir Streamlit panosu üzerinden sunulur.

Bu proje bir DistilBERT duygu API'si olarak başladı ve yalnızca model çıkarımını değil; veri alımı,
göl modelleme, orkestrasyon, veri kalitesi ve boyutsal ambarlamayı da göstermek için **eksiksiz bir veri
mühendisliği platformuna yeniden tasarlandı**.

[English](README.md) · **Türkçe**

## Bu nedir?

Bir çevrimiçi mağaza binlerce yorum alır. Bu yorumların içinde "müşteriler memnun mu?", "neden şikâyet ediyorlar?" ve "hangi yorumlar sahte?" sorularının cevabı vardır. Bu proje, bu cevapları güvenilir şekilde çıkaran sistemin tamamını kurar: yorumları dosya olarak ve canlı akış olarak toplar, adım adım temizler, kötü veriyi otomatik kontrollerle durdurur; ardından duyguyu ölçer, yorumları konulara göre gruplar ve şüpheli olanları işaretler. Sonuçlar bir veri ambarına, bir API'ye ve bir panoya ulaşır.

- **Toplu ve gerçek zamanlı:** Airflow ile gecelik yüklemeler, Kafka ve Spark ile yeni yorumların canlı puanlanması.
- **Güvenilir veri:** her çalıştırma, ambara bir şey ulaşmadan önce 6 kalite kontrolünden geçer.
- **Yalnızca saklama değil, içgörü:** verinin üzerinde duygu, konu ve sahte yorum tespiti.
- **Her yerde çalışır:** tek bir `docker compose up` tüm sistemi başlatır.

![Ham yorumlardan temiz ve güvenilir içgörüye](docs/images/how_it_works_tr.svg)

## 👀 Tekrarlanabilir sonuçlar

Bu sayılar, altyapı gerektirmeyen bölümlerin temiz bir kopyada çalıştırılmasından gelir (`make seed`, `make dq`, `make anomalies`). Üretici sabit bir seed kullanır; tamamen aynı veriyi elde edersiniz:

- **Veri kalitesi:** 5.150 yorumda 6 kontrolün 6'sı da geçti.
- **Sahte yorum dedektörü:** 366 yorum (%7,1) şüpheli olarak işaretlendi; kurallara göre dağılımı aşağıda.

![Sahte yorum dedektörü neleri işaretliyor?](docs/images/flags_tr.svg)

---

## 🏗️ Mimari

<details>
<summary>Ayrıntılı mimari</summary>

```mermaid
flowchart LR
    CSV["CSV"] --> BATCH["batch_ingest"] --> BRONZE["🥉 Bronze"]
    APISRC["Yorum API'si"] --> STREAM["stream_producer"] --> KAFKA(["Kafka"])
    KAFKA --> SS["Spark Streaming<br/>(duygu)"] --> ES[("Elasticsearch")]

    BRONZE --> B2S["Spark<br/>bronze'dan silver'a"] --> SILVER["🥈 Silver"]
    SILVER --> DQ{"Kalite kapısı"}
    DQ -->|geçti| S2G["Spark<br/>silver'dan gold'a"] --> GOLD["🥇 Gold"]
    SILVER --> ML["Duygu · Konular · Anomali"]
    GOLD --> STAR["⭐ PostgreSQL<br/>yıldız şeması"]
    ML --> STAR
    STAR --> APIA["FastAPI"] --> DASH["Streamlit"]
    ES --> APIA
```

</details>

Tam açıklama: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

---

## ✨ Neler gösteriliyor

**Veri Mühendisliği**
- **Toplu ve akış veri alımı** (CSV + Kafka'ya yazan sahte bir yorum API'si)
- MinIO/S3 üzerinde **Medallion veri gölü**: Bronze (ham) / Silver (temiz) / Gold (hazır tablolar)
- **Apache Spark** toplu işleri + gerçek zamanlı duygu için **Structured Streaming**
- **Veri kalitesi kapısı**: bildirimsel beklentiler; ihlalde akış durur
- **Boyutsal modelleme**: bir PostgreSQL **yıldız şeması** (`fact_reviews` + 4 boyut)
- Gecelik toplu akışı yöneten **Airflow** DAG'ı
- **Docker Compose** ile konteynerleştirilmiş; deney takibi **MLflow** ile

**Veri Bilimi**
- **Duygu** (ince ayarlı DistilBERT, 1–5 yıldız) ve sözlük tabanlı yedek
- **Konu analizi** (TF-IDF + KMeans): kalite / kargo / fiyat / … gibi konuları ortaya çıkarır
- **Sahte yorum ve anomali tespiti**: puan ile duygu uyumsuzluğu, neredeyse aynı spam
  ve IsolationForest aykırı değerleri
- Elasticsearch'te yorumlar üzerinde **vektör arama** (yoğun gömmeler)

---

## 📁 Repo yapısı

```text
config/       ortam değişkenine dayalı merkezi ayarlar + istemci fabrikaları
ingestion/    sentetik üretici, sahte yorum API'si, toplu + Kafka akışı
lake/         Bronze/Silver/Gold S3 yardımcıları
spark/        bronze->silver, silver->gold, structured-streaming duygu
dq/           bildirimsel veri kalitesi paketi + motoru
warehouse/    yıldız şeması DDL + yükleyici (PostgreSQL)
ml/           duygu, konu modeli, anomali tespiti, eğitim
serving/      Elasticsearch vektör indeksleme
dbt/          ambar üzerinde dbt modelleri + veri testleri
tests/        pytest paketi (çevrimdışı bileşenler)
airflow/dags/ toplu akış orkestrasyonu
api/          FastAPI analiz servisi
dashboard/    Streamlit panosu
docs/         mimari
```

---

## 🚀 Hızlı Başlangıç

```bash
# 1. klonla ve yapılandır
cp .env.example .env

# 2. sistemi başlat (Kafka, MinIO, Postgres, Spark, ES, Mongo, MLflow, API, pano)
docker compose up -d

# 3. toplu akışı uçtan uca çalıştır
make seed        # sentetik bir yorum CSV'si üret
make batch       # alım -> veri kalitesi kapısı -> ambar yükleme

# 4. keşfet
#   Pano          -> http://localhost:8501
#   Analiz API'si -> http://localhost:8000/docs
#   Kafka UI      -> http://localhost:8080
#   MinIO konsolu -> http://localhost:9001   (minioadmin / minioadmin)
#   MLflow        -> http://localhost:5000
```

Gerçek zamanlı yol:

```bash
make stream                                # yorumları Kafka'ya üret
spark-submit spark/streaming_sentiment.py  # geldikçe puanla
```

Tekil veri bilimi aşamaları (altyapı gerekmez):

```bash
make dq          # veri kalitesi paketi
make topics      # TF-IDF konu analizi
make anomalies   # sahte yorum / anomali tespiti
```

---

## ✅ Neler doğrulandı

**Altyapı gerektirmeyen bileşenler test edildi ve çalışıyor**: sentetik üretim, veri kalitesi motoru
(6/6 kontrol), sözlük tabanlı duygu, TF-IDF konu modelleme ve anomali tespiti temiz bir kopyadan
çalışır (yukarıdaki komutlara bakın). Spark / Kafka / ambar aşamaları paketlenmiş `docker-compose`
sistemine göre yazılmıştır ve `make up` + `make batch` ile çalışır.

> **Veri dürüstlüğü:** tüm yorumlar şeffaf kurallarla **sentetik olarak üretilmiştir**
> (`ingestion/synthetic_reviews.py`); kazınmış ya da özel veri yoktur. Sahte yorum dedektörünün
> bulacak bir şeyi olsun diye küçük, kontrollü bir oranda anomali bilerek eklenir.

---

## 🧪 Test ve kalite

```bash
ruff check .     # lint (CI'da zorunlu)
pytest -q        # 13 birim testi, temiz bir kopyada ~2 sn'de çalışır
```

- **CI**: GitHub Actions her push ve PR'da `ruff` + `pytest` çalıştırır
- **Birim testleri** sentetik üreticiyi, veri kalitesi motorunu (geçen **ve** kalan durumlar),
  duyguyu, anomali tespitini ve göl/yapılandırma yardımcılarını kapsar
- **dbt testleri** ambar bütünlüğünü zorunlu kılar (`not_null`, `unique`, `accepted_values`,
  `relationships`); bkz. [`dbt/`](dbt/)

---

## 🛠️ Teknolojiler

`Python` · `Apache Kafka` · `Apache Spark (batch + Structured Streaming)` ·
`Apache Airflow` · `PostgreSQL` · `MinIO (S3)` · `MongoDB` · `Elasticsearch` ·
`dbt` · `MLflow` · `FastAPI` · `Streamlit` · `Docker Compose` · `DistilBERT / scikit-learn` · `pytest` · `ruff`

---

## 🗺️ Yol Haritası

- **v1 (bu repo):** Kafka, MinIO gölü, Spark, PostgreSQL yıldız şeması, kalite kapısı,
  FastAPI, duygu modeli, Docker Compose
- **v2:** Great Expectations paketi, daha zengin Airflow SLA'ları, MLflow model kaydı,
  BERTopic, Grafana panoları, ambar üzerinde dbt modelleri

---

## 📄 Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.
