# Oturma Odası Multi-Sensör Board (NodeMCU v0.9 + ESPHome + Home Assistant)

NodeMCU v0.9 (ESP8266) tabanlı, **ESPHome** yerel API üzerinden **Home Assistant** ile haberleşen oturma odası çoklu sensör ve 16×2 I2C LCD ekran projesi.

- **Anlık Ölçümler:** İç sıcaklık & nem (DHT11), dış sıcaklık (DS18B20), atmosfer basıncı (BMP180), iç mekan hava kalitesi (MQ-135) ve iç-dış sıcaklık farkı
- **Home Assistant'tan Tam LCD Kontrolü:** Ekran modu seçimi (`Otomatik Dongu`, `Sicaklik ve Nem`, `Basinc ve Hava`, `Saat ve Tarih`, `Ozel Mesaj`), gece kapatılabilir arka ışık, sayfa aç/kapa anahtarları ve HA'dan 16×2 özel mesaj gönderimi
- **Tekrar Flash Atmadan Canlı Kalibrasyon:** DHT11, DS18B20, BMP180 sıcaklık/nem ofsetleri ve MQ-135 temiz/kirli hava baz voltajları doğrudan Home Assistant üzerinden ayarlanabilir
- **Özel Home Assistant Dashboard & Geçmiş Grafikleri:** HACS gerektirmeyen sade özet kartı + tıklayınca açılan **Günlük / Haftalık / Aylık / Tüm Zamanlar** filtreli detaylı grafik alt sayfası (Lemur Home Dashboard uyumlu)

---

## Proje Yapısı

| Dosya | Açıklama |
| :--- | :--- |
| [`esphome/oturma-odasi-multisensor.yaml`](esphome/oturma-odasi-multisensor.yaml) | NodeMCU v0.9 için tam ESPHome cihaz yazılımı |
| [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) | Wi-Fi, OTA ve API şifreleme anahtarı şablonu *(gerçek `secrets.yaml` gitignore ile hariçtir)* |
| [`docs/baglanti-semasi.md`](docs/baglanti-semasi.md) | Mermaid blok şeması ve pin-pin kablolama rehberi |
| [`homeassistant/dashboard-card.yaml`](homeassistant/dashboard-card.yaml) | Sade ana Dashboard kartı (tıklayınca detay sayfasına gider) |
| [`homeassistant/detail-subview.yaml`](homeassistant/detail-subview.yaml) | Günlük / Haftalık / Aylık / Tüm Zamanlar grafik alt sayfası (Subview) |
| [`homeassistant/helpers.yaml`](homeassistant/helpers.yaml) | Zaman aralığı filtresi yardımcısı (`input_select`) |
| [`homeassistant/automations.yaml`](homeassistant/automations.yaml) | Gece LCD ışığı kapatma ve düşük hava kalitesi uyarı otomasyonları |

---

## Donanım Listesi

| Bileşen | Görev | Arayüz | Besleme |
| :--- | :--- | :--- | :--- |
| **NodeMCU v0.9 (ESP8266)** | Ana kontrolcü (2.4 GHz Wi-Fi) | — | 5V (USB / VIN) |
| **16×2 I2C LCD (PCF8574)** | Yerel bilgi ekranı | I2C (`0x27` veya `0x3F`) | 5V |
| **BMP180** | Atmosfer basıncı (+ yedek sıcaklık) | I2C (`0x77`) | **3.3V (Dikkat!)** |
| **DHT11** | İç ortam sıcaklık & nem | Dijital | 3.3V |
| **DS18B20 (Su geçirmez)** | Dış ortam sıcaklığı (ve kalibrasyon referansı) | 1-Wire | 3.3V |
| **MQ-135** | İç mekan hava kalitesi | Analog (`A0`) | **5V (`VIN` / `VU`)** |

---

## Pin Bağlantı Tablosu (NodeMCU v0.9)

Detaylı şema ve direnç bağlantıları için [`docs/baglanti-semasi.md`](docs/baglanti-semasi.md) dosyasına bakın.

| NodeMCU Pini | GPIO | Bağlı Bileşen | Notlar |
| :--- | :--- | :--- | :--- |
| **D1** | GPIO5 | I2C `SCL` (LCD + BMP180) | Ortak I2C saat hattı |
| **D2** | GPIO4 | I2C `SDA` (LCD + BMP180) | Ortak I2C veri hattı |
| **D4** | GPIO2 | DHT11 `DATA` | Açılışta HIGH olmalı (modül pull-up'ı yeterlidir) |
| **D5** | GPIO14 | DS18B20 `DATA` | Boot pini değildir; uzun kabloda `DATA–3.3V` arası **4.7kΩ pull-up** önerilir |
| **A0** | ADC0 | MQ-135 `AO` | 5V çıkışa karşı `10kΩ + 20kΩ` gerilim bölücü önerilir |

### Kritik Donanım Notları
1. **BMP180 kesinlikle 3.3V ile beslenmelidir** (5V verilirse yanar). LCD için 5V (`VIN`/`VU`) kullanın; LCD I2C adaptöründe 5V pull-up varsa araya 3.3V ↔ 5V I2C lojik seviye çevirici koymak en güvenlisidir.
2. **MQ-135 `VCC` ucunu `3V3` yerine `VIN (5V)` pininden besleyin.** Isıtıcısı ~150 mA çektiği için `3V3` regülatörünü zorlayabilir ve sensör tam ısınamaz. Toplam sistem için en az **5V 1A** adaptör kullanın.
3. **Kart ısısı etkisi:** MQ-135 ısıtıcısı ve NodeMCU ısı ürettiğinden DHT11 ve BMP180 kart üzerinde yakındaysa birkaç derece yüksek okuyabilir. Mümkünse DHT11'i ısı kaynaklarından uzağa yerleştirin ve yazılım ofsetiyle ince ayar yapın.

---

## Kurulum Adımları

### 1. ESPHome Yazılımını Yükleme

1. `esphome/secrets.yaml.example` dosyasını `esphome/secrets.yaml` olarak kopyalayın ve kendi **2.4 GHz Wi-Fi**, **OTA şifresi** ve **32-byte base64 API anahtarınızı** doldurun:
   ```yaml
   wifi_ssid: "2.4GHZ_WIFI_ADINIZ"
   wifi_password: "WIFI_SIFRENIZ"
   api_encryption_key: "32_BYTE_BASE64_ANAHTAR"
   ota_password: "guclu_ota_sifresi"
   ap_password: "yedek_ap_sifresi"
   ```
2. İlk yüklemeyi USB üzerinden yapın (Home Assistant ESPHome eklentisinden veya yerel ESPHome CLI ile):
   ```bash
   esphome run esphome/oturma-odasi-multisensor.yaml
   ```
3. Sonraki tüm güncellemeleri kablosuz (**OTA**) olarak yükleyebilirsiniz.
4. **Home Assistant → Ayarlar → Cihazlar ve Hizmetler → ESPHome** üzerinden cihazı ekleyin ve `api_encryption_key` değerini girin.

### 2. Dashboard Kartı ve Detaylı Grafik Sayfası Kurulumu

Hiçbir ek HACS kartı gerektirmez:

1. **Zaman Filtresi Yardımcısını Oluşturun** (`homeassistant/helpers.yaml`):
   - **Ayarlar → Cihazlar ve Hizmetler → Yardımcılar → + Yardımcı Oluştur → Açılır Liste (Dropdown)**
   - **Ad:** `Oturma Odası Grafik Aralığı` (`input_select.oturma_odasi_grafik_araligi`)
   - **Seçenekler:** `Günlük`, `Haftalık`, `Aylık`, `Tüm Zamanlar`
2. **Detaylı Grafik Alt Sayfasını Ekleyin** (`homeassistant/detail-subview.yaml`):
   - Dashboard → **Düzenle → + (Yeni Görünüm)**
   - Başlık: `Oturma Odası Detay`, URL: `oturma-odasi-detay`, **Alt Görünüm (Subview): AÇIK**
   - *(Opsiyonel)* Lemur Home Dashboard kullanıyorsanız alt görünüm YAML'ında `back_path: /lemur-home/home` ekleyerek geri okunun doğrudan Lemur Home'a dönmesini sağlayabilirsiniz.
   - İçine **+ Kart Ekle → Manuel** ile [`homeassistant/detail-subview.yaml`](homeassistant/detail-subview.yaml) kodunu yapıştırın.
3. **Sade Ana Kartı Ekleyin** (`homeassistant/dashboard-card.yaml`):
   - Ana panonuza (veya Lemur Home Dashboard yönetimine) **Manuel** kart olarak [`homeassistant/dashboard-card.yaml`](homeassistant/dashboard-card.yaml) kodunu yapıştırın.

> **Uzun Dönem İstatistikler:** Tüm sensörlerde `state_class: measurement` tanımlıdır; bu sayede Home Assistant **Haftalık**, **Aylık** ve **Tüm Zamanlar** grafiklerini (`statistics-graph`) otomatik olarak saklar.

### 3. Canlı Sensör Kalibrasyonu (Home Assistant Üzerinden)

**Ayarlar → Cihazlar ve Hizmetler → ESPHome → Oturma Odası Multi-Sensör → Yapılandırma** bölümünden yeniden yazılım yüklemeden kalibrasyon yapabilirsiniz:

- **Sıcaklık Ofsetleri (`DHT11`, `BMP180`, `DS18B20`):** Tüm sensörler aynı odadayken kablo ucundaki **DS18B20** (±0.5 °C) değerini referans alıp farkı diğer sensörlerin ofsetine girin (ör. DHT11 6.5 °C yüksekse `-6.5`).
- **MQ-135 Kalibrasyonu:** Oda havalandırıldığında okunan **MQ135 Ham Voltaj** değerini `MQ135 Temiz Hava Voltajı` olarak girin.

### 4. Örnek Otomasyonlar

[`homeassistant/automations.yaml`](homeassistant/automations.yaml) dosyasında hazır otomasyonlar bulunur:
- **23:30**'da LCD arka ışığını otomatik kapatma, **07:30**'da açma
- Hava kalitesi **%45** altına düştüğünde LCD'de havalandırma uyarısı gösterme ve bildirim gönderme, normale dönünce ekranı tekrar `Otomatik Dongu` moduna alma

---

## Gizlilik & Güvenlik Notu

Bu depoda hiçbir gerçek Wi-Fi şifresi, API anahtarı, yerel IP adresi veya kişisel bilgi bulunmaz. Yerel ortamınızda oluşturacağınız `esphome/secrets.yaml` dosyası `.gitignore` ile otomatik olarak hariç tutulur.
