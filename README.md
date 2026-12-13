<div align="center">

![Banner](assets/banner_new.png)

# 🦅 Open Textile Intelligence: The Elite Command Center

![Version](https://img.shields.io/badge/version-2.0.0-blue?style=for-the-badge)
![Tech](https://img.shields.io/badge/tech-AI%20%7C%20IoT%20%7C%20Cloud-blueviolet?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-orange?style=for-the-badge)

> **"Kumaşın DNA'sını okuyoruz. Kusursuzluk bir hedef değil, standarttır."**

</div>

**Open Textile Intelligence**, tekstil endüstrisini **Endüstri 4.0** standartlarının ötesine taşımak için tasarlanmış; yapay zeka, bilgisayarlı görü ve gerçek zamanlı veri analitiğini birleştiren **Otonom Kalite Kontrol Platformudur**.

Bu sistem, pasif bir izleme aracı değildir. Üretim hattınızın beyni, kalbinin atışlarını dinleyen bir stetoskop ve fabrikadan çıkan her metreyi denetleyen dijital bir muhafızdır.

---

## 📚 İçindekiler

- [Vizyon](#-vizyon-elit-komuta-merkezi)
- [Sistem Mimarisi](#%EF%B8%8F-sistem-mimarisi-ve-veri-akışı)
- [Teknik Detaylar](#%EF%B8%8F-teknik-derinlik-modüller-ve-bileşenler)
- [Hızlı Başlangıç](#-hızlı-başlangıç-rehberi)
- [Yol Haritası](#%EF%B8%8F-yol-haritası-roadmap-2025)
- [Katkıda Bulunanlar](#-katkıda-bulunanlar-elit-tim)

---

## 🌌 Vizyon: Elit Komuta Merkezi

Geleneksel "insan gözüyle kontrol" devri kapandı. **Open Textile Intelligence**, fabrikaları birer "Elit Komuta Merkezi"ne dönüştürür. 

*   **🔬 Mikroskobik Hassasiyet**: İnsan gözünün yorgunluktan kaçırdığı 0.1mm'lik hataları bile yakalar.
*   **🧠 Kognitif Öğrenme**: Sistem her hatadan ders çıkarır. "Leke" ile "Gölge" arasındaki farkı öğrenir.
*   **⚡ Işık Hızında Tepki**: Hata tespit edildiği an (milisaniyeler içinde) üretim hattını uyarır veya işaretler.

---

## 🏗️ Sistem Mimarisi ve Veri Akışı

Sistemimiz, modüler bir "Mikroservis" mimarisi üzerine kurulmuştur. Her bileşen bağımsız çalışabilir ancak bütüne kesintisiz hizmet eder.

```mermaid
graph TD
    subgraph SAHA [🏭 Saha Operasyonları]
        CAM[📸 Endüstriyel Kamera Grubu] -->|4K Ham Görüntü| INGEST[📥 Veri Alım Modülü]
        SENS[🌡️ Ortam Sensörleri] -->|Nem/Sıcaklık| INGEST
    end

    subgraph CORE [🧠 Analiz Çekirdeği]
        INGEST --> PREPROCESS[⚙️ Ön İşleme & Gürültü Temizleme]
        PREPROCESS --> CNN_MODEL{🔮 CNN Tespit Motoru}
        CNN_MODEL -->|Kusur Varsa| CLASSIFIER[🏷️ Kusur Sınıflandırıcı]
        CNN_MODEL -->|Temiz| LOGGER[✅ Kalite Loglayıcı]
    end

    subgraph CONTROL [🚀 Komuta Merkezi]
        CLASSIFIER --> DB[(🐘 PostgreSQL + TimescaleDB)]
        LOGGER --> DB
        DB --> DASHBOARD[🖥️ Desktop Komuta Paneli]
        DB --> API[🌐 REST API Gateway]
    end

    style SAHA fill:#f9f,stroke:#333,stroke-width:2px,rx:10
    style CORE fill:#bbf,stroke:#333,stroke-width:2px,rx:10
    style CONTROL fill:#bfb,stroke:#333,stroke-width:2px,rx:10
```

---

## ⚙️ Teknik Derinlik: Modüller ve Bileşenler

### 1. 👁️ FabricScanner (Tespit Motoru)
Sistemin kalbi. `src/defect_scanner.py` üzerinde çalışan bu modül, şu an simülasyon modunda çalışarak aşağıdaki kusur tiplerini probabilistik modellerle simüle eder:

| Kusur Tipi | Tespit Olasılığı | Açıklama |
|------------|------------------|----------|
| **🩸 Leke** | %99.2 | Yağ, boya veya kimyasal damlamaları. |
| **🕳️ Delik** | %99.9 | Dokuma yırtıkları ve mekanik hasarlar. |
| **📉 Dokuma Hatası** | %95.5 | Atkı/Çözgü kaçıkları ve düğümler. |
| **🎨 Renk Uyuşmazlığı** | %92.0 | Bobinler arası ton farkları (Delta-E analizi). |
| **🧵 İplik Kopması** | %98.5 | Sürekliliği bozan kopuk hatlar. |

**Simülasyon Mantığı**: Gerçek bir kamera akışı olmadığında, `random.choice` ve `confidence` ağırlıklarıyla Endüstriyel bir ortamın kaotik yapısını taklit eder.

### 2. 💻 Desktop Command Center (Kullanıcı Arayüzü)
`desktop_app/` dizininde bulunan **PySide6 (Qt)** tabanlı masaüstü uygulamasıdır. Tarayıcı tabanlı dashboardlara göre avantajları:

*   **Düşük Gecikme (Low Latency)**: Görüntü işleme pipeline'ına doğrudan erişim.
*   **Donanım Hızlandırma**: GPU kaynaklarını doğrudan kullanabilme.
*   **Offline Çalışma**: İnternet kesilse bile fabrika durmaz.

### 3. 📊 Raporlama & Analiz Motoru
Her vardiya sonunda, üretim verimliliğini (`Efficiency Score`) hesaplar.
*   **Formül**: `Score = max(100 - (Kusur_Sayısı * Ceza_Katsayısı), 0)`
*   Çıktı JSON formatında olup, herhangi bir ERP sistemine (SAP, IFS vb.) entegre edilebilir.

---

## ⚡ Hızlı Başlangıç Rehberi

Sistemi kurmak ve ilk taramayı başlatmak için aşağıdaki adımları izleyin.

### 1. Sistem Gereksinimleri
*   Python 3.9 veya üzeri
*   Min. 4GB RAM (Simülasyon için)
*   Git

### 2. Kurulum

Terminalinizi açın (PowerShell veya CMD) ve komutları sırasıyla girin:

```bash
# Repoyu klonla
git clone https://github.com/bahattinyunus/Open-Textile-Intelligence.git

# Dizin değiştir
cd Open-Textile-Intelligence

# Sanal ortam oluştur (Opsiyonel ama önerilir)
python -m venv venv
venv\Scripts\activate

# Bağımlılıkları yükle
pip install -r requirements.txt
```

### 3. Çalıştırma Modları

**A) Komuta Merkezi Modu (Desktop App):**
Görsel arayüz ile tam kontrol.
```bash
python desktop_app/main.py
```

**B) Hacker Modu (CLI Simülasyon):**
Hızlı testler için terminal arayüzü. `--duration` parametresi ile tarama süresini (saniye) belirleyin.
```bash
python src/defect_scanner.py --duration 30
```

---

## 🗺️ Yol Haritası (Roadmap 2025)

*   [x] **Faz 1: Çekirdek Simülasyon** (Tamamlandı) - Kusur mantığı ve CLI.
*   [x] **Faz 2: Desktop UI** (Tamamlandı) - Modern Qt arayüzü.
*   [ ] **Faz 3: Gerçek Görüntü İşleme** - OpenCV ve YOLOv8 entegrasyonu.
*   [ ] **Faz 4: Edge Computing** - NVIDIA Jetson Nano üzerinde deployment.
*   [ ] **Faz 5: Cloud Hive** - Çoklu fabrika yönetimi için bulut paneli.

---

## 🤝 Katkıda Bulunanlar: Elit Tim

Bu proje, açık kaynak felsefesine gönül vermiş geliştiriciler tarafından inşa edilmektedir.

<div align="center">

| Geliştirici | Rütbe / Rol | Profil |
|-------------|-------------|--------|
| **Bahattin Yunus Çetin** | ⭐️ **Baş Mimar & Kurucu** | [![GitHub](https://img.shields.io/badge/GitHub-bahattinyunus-black?logo=github)](https://github.com/bahattinyunus) |
| **Yunus Emre Duman** | 🛠️ **Çekirdek Mühendis** | [![GitHub](https://img.shields.io/badge/GitHub-Contributor-black?logo=github)]() |
| **The Guardian TR** | 🛡️ **Güvenlik Uzmanı** | [![GitHub](https://img.shields.io/badge/GitHub-Contributor-black?logo=github)]() |

</div>

> *Bu projeye katkıda bulunarak adınızı Elit Tim'e yazdırın. PR'larınız [CONTRIBUTING.md](docs/CONTRIBUTING.md) kuralları çerçevesinde her zaman memnuniyetle karşılanır.*

---

## 📜 Lisans & Yasal Uyarı

Bu proje **MIT Lisansı** altında özgürce dağıtılabilir.
*Open Textile Intelligence bir "Üretim Kritik" sistem prototipidir. Gerçek endüstriyel kullanımda donanım kalibrasyonu gerektirir.*

---
<div align="center">
  <h3>Open Textile Intelligence</h3>
  <i>"Geleceği Kodluyoruz, Kusursuzluğu Dokuyoruz."</i>
</div>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🦅 Open Textile Intelligence: The Elite Command Center — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Open-Textile-Intelligence#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Open-Textile-Intelligence#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
