# Oturma Odası Multi-Sensör Board (Home Assistant)

NodeMCU v0.9 (ESP8266) tabanlı, Home Assistant ile yerel API (**ESPHome**) üzerinden haberleşen oturma odası çoklu sensör ve 16x2 LCD ekran projesi.

## Proje Yapısı

- [`esphome/oturma-odasi-multisensor.yaml`](esphome/oturma-odasi-multisensor.yaml) — NodeMCU v0.9 için tam ESPHome cihaz yazılımı
- [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) — Wi-Fi, OTA ve API anahtarı şablonu
- [`docs/baglanti-semasi.md`](docs/baglanti-semasi.md) — Mermaid blok şeması ve pin-pin kablolama rehberi
- [`homeassistant/dashboard-card.yaml`](homeassistant/dashboard-card.yaml) — Sade ana Dashboard kartı (tıklayınca detay sayfasına gider)
- [`homeassistant/detail-subview.yaml`](homeassistant/detail-subview.yaml) — Günlük / Haftalık / Aylık / Tüm Zamanlar grafik alt sayfası (Subview)
- [`homeassistant/helpers.yaml`](homeassistant/helpers.yaml) — Zaman aralığı filtresi için Home Assistant yardımcısı (`input_select`)
- [`homeassistant/automations.yaml`](homeassistant/automations.yaml) — Gece LCD ışığı kapatma ve hava kalitesi uyarısı otomasyonları

## Donanım Listesi

| Bileşen | Görev | Arayüz | Besleme |
| :--- | :--- | :--- | :--- |
| **NodeMCU v0.9 (ESP8266)** | Ana kontrolcü (Wi-Fi) | — | 5V (USB / VIN) |
| **16x2 I2C LCD (PCF8574)** | Yerel bilgi ekranı | I2C (`0x27` veya `0x3F`) | 5V |
| **BMP180** | Atmosfer basıncı (+ yedek sıcaklık) | I2C (`0x77`) | **3.3V (Dikkat!)** |
| **DHT11** | İç ortam sıcaklık & nem | Tek tel (Dijital) | 3.3V |
| **DS18B20 (Su geçirmez)** | Dış ortam sıcaklığı | 1-Wire | 3.3V |
| **MQ-135** | İç mekan hava kalitesi | Analog (`A0`) | 5V |

---

## Pin Bağlantı Tablosu (NodeMCU v0.9)

| NodeMCU Pini | GPIO | Bağlı Bileşen | Notlar |
| :--- | :--- | :--- | :--- |
| **D1** | GPIO5 | I2C `SCL` (LCD + BMP180) | Ortak I2C saat hattı |
| **D2** | GPIO4 | I2C `SDA` (LCD + BMP180) | Ortak I2C veri hattı |
| **D4** | GPIO2 | DHT11 `DATA` (İç Sıcaklık/Nem) | Açılışta HIGH olmalı (modül üzerindeki pull-up yeterlidir) |
| **D5** | GPIO14 | DS18B20 `DATA` (Dış Sıcaklık) | Boot pini değildir; uzun kablo için 4.7kΩ pull-up önerilir |
| **A0** | ADC0 | MQ-135 `AO` (Hava Kalitesi) | **Gerilim bölücü önerilir** (aşağıya bakınız) |

---

## Home Assistant Özellikleri

Cihaz Home Assistant'a eklendiğinde aşağıdaki sensör ve kontroller otomatik oluşur:

### Sensörler
- **İç Sıcaklık** & **İç Nem** (DHT11)
- **Dış Sıcaklık** (DS18B20)
- **İç-Dış Sıcaklık Farkı** (havalandırma otomasyonları için)
- **Atmosfer Basıncı** & **BMP180 Sıcaklık** (BMP180)
- **Hava Kalitesi (MQ135 Ham Voltaj)**, **Hava Kalitesi İndeksi (%)**, **Hava Kalitesi Durumu** (`Iyi` / `Orta` / `Kotu`)

### Home Assistant'tan LCD Yönetimi
- **LCD Ekran Modu (`select`):** `Otomatik Dongu`, `Sicaklik ve Nem`, `Basinc ve Hava`, `Saat ve Tarih` (HA zamanından otomatik senkron) veya `Ozel Mesaj`.
- **LCD Arka Işık (`switch`):** Gece otomasyonlarıyla LCD ışığını kapatıp sabah açabilirsiniz.
- **Sayfa Aç/Kapa Anahtarları (`switch`):** `Otomatik Dongu` modunda hangi sayfaların gösterileceğini HA'dan tek tıkla seçebilirsiniz.
- **LCD Özel Satır 1 & 2 (`text`):** HA arayüzünden veya otomasyonlardan (ör. kapı açık uyarısı, çamaşır bitti bildirimi) 16 karaktere kadar metin yazdırabilirsiniz.

### Canlı Kalibrasyon & Tanılama
- **MQ135 Temiz / Kirli Hava Voltajı (`number`):** Yeniden yazılım yüklemeden HA üzerinden MQ-135 baz voltajlarını kalibre edebilirsiniz.
- **Tanılama:** Wi-Fi sinyal gücü, IP adresi, bağlı SSID, çalışma süresi, bağlantı durumu, **Yeniden Başlat** ve **Güvenli Mod** butonları.

---

## Kritik Donanım Uyarıları

### 1. BMP180 ve I2C Gerilim Seviyesi
- **BMP180 kesinlikle 3.3V ile beslenmelidir** (5V verilirse yanar).
- 16x2 LCD ekranın kontrast ve arka ışığı için **5V** gerekir (`VIN` / `VU` pininden alınabilir).
- Bazı LCD I2C adaptörlerinde SDA/SCL üzerinde 5V'a çekili pull-up dirençleri bulunur. BMP180'i korumak için en güvenli yöntem araya basit bir **I2C lojik seviye çevirici (3.3V ↔ 5V)** koymaktır.

### 2. DS18B20 (D5 / GPIO14) ve Pull-Up Direnci
- DS18B20'yi `D3` (GPIO0) yerine **`D5` (GPIO14)** pinine almak açılış (boot) riskini ortadan kaldırır.
- ESPHome bu pinde dahili pull-up (~30–50kΩ) kullanır; ancak 1-Wire protokolü gereği özellikle **uzun (1–3 m) su geçirmez kablolarda** dahili pull-up yetersiz kalıp okuma/CRC hatası verebilir.
- Elinizdeki DS18B20 adaptör modüllü değil de çıplak 3 kablolu prob ise, kararlı çalışma için `DATA` ile `3.3V` arasına **4.7kΩ** (veya elinizde varsa 2.2kΩ–10kΩ arası) bir direnç eklemeniz tavsiye edilir.

### 3. MQ-135 ve A0 Girişi
- MQ-135 sensörünün ısıtıcısı **5V** ister (~150 mA akım çeker) ve ilk çalışmada kararlı okumalar için ısınma süresi gerektirir.
- NodeMCU üzerindeki `A0` pini dahili bölücü ile **0–3.3V** aralığını okur. MQ-135 çıkışı 5V'a yaklaşabileceğinden, `AO` çıkışı ile `A0` arasına basit bir gerilim bölücü (ör. `10kΩ` seri + `20kΩ` GND'ye, veya iki adet `10kΩ`) bağlanması tavsiye edilir.

---

## Kurulum (Home Assistant ESPHome Eklentisi)

1. Home Assistant → **ESPHome** eklentisini açın ve **New Device** ile `oturma-odasi-multisensor` cihazını oluşturun (veya mevcut `secrets.yaml` dosyanızı kullanın).
2. `esphome/oturma-odasi-multisensor.yaml` içeriğini yapıştırın (kendi `api_encryption_key`, `ota_password` ve Wi-Fi `secrets` anahtarlarınızla eşleştirin).
3. İlk yüklemeyi USB üzerinden yapın; sonraki tüm güncellemeler Wi-Fi (OTA) üzerinden kablosuz yapılacaktır.
4. İlk açılış loglarında I2C tarama (`scan: true`) çıktısından LCD adresini (`0x27` veya `0x3F`) ve DS18B20 algılamasını doğrulayın.
5. Home Assistant → **Ayarlar → Cihazlar ve Hizmetler → ESPHome** altından cihazı ekleyin.
