# Bağlantı Şeması (NodeMCU v0.9 Multi-Sensör Board)

## Genel Blok Şeması

```mermaid
flowchart LR
    PSU["5V Güç (USB / VIN)"] --> MCU["NodeMCU v0.9 (ESP8266)"]
    PSU --> LCD["16x2 I2C LCD (5V)"]
    PSU --> MQ["MQ-135 (5V Isıtıcı)"]

    MCU -- "3.3V" --> BMP["BMP180 (3.3V!)"]
    MCU -- "3.3V" --> DHT["DHT11 (3.3V)"]
    MCU -- "3.3V" --> DS["DS18B20 (3.3V)"]

    MCU <-- "D1 (SCL) / D2 (SDA)" --> LCD
    MCU <-- "D1 (SCL) / D2 (SDA)" --> BMP
    MCU <-- "D4 (GPIO2)" --> DHT
    MCU <-- "D5 (GPIO14) + 4.7kΩ Pull-Up" --> DS
    MQ -- "AO -> 10kΩ / 20kΩ Bölücü -> A0" --> MCU
```

---

## Pin-Pin Kablolama Rehberi

### 1. Ortak I2C Hattı (`D1` / `D2`)
| NodeMCU | 16x2 LCD (I2C) | BMP180 |
| :--- | :--- | :--- |
| **D1 (GPIO5)** | `SCL` | `SCL` |
| **D2 (GPIO4)** | `SDA` | `SDA` |
| **VU / VIN (5V)** | `VCC` | *(Bağlamayın!)* |
| **3V3 (3.3V)** | *(Bağlamayın!)* | `VIN` / `VCC` |
| **GND** | `GND` | `GND` |

> **Önemli:** BMP180 mutlaka **3.3V** hattından beslenmelidir. LCD'nin I2C adaptöründe 5V pull-up dirençleri varsa BMP180'i korumak için araya 3.3V ↔ 5V I2C lojik seviye çevirici koymanız önerilir.

### 2. DHT11 (İç Sıcaklık & Nem)
| NodeMCU | DHT11 |
| :--- | :--- |
| **3V3** | `VCC` (+) |
| **D4 (GPIO2)** | `DATA` (S / Out) |
| **GND** | `GND` (-) |

### 3. DS18B20 Su Geçirmez Prob (Dış Sıcaklık)
| NodeMCU | DS18B20 Kablo Rengi |
| :--- | :--- |
| **3V3** | Kırmızı (`VCC`) |
| **D5 (GPIO14)** | Sarı / Beyaz (`DATA`) |
| **GND** | Siyah (`GND`) |

- **Pull-Up Direnci:** Uzun su geçirmez kabloda kararlı okuma için `DATA` (Sarı) ile `3V3` (Kırmızı) arasına **4.7kΩ** direnç bağlayın:

```text
3.3V ────┬──────────────── Kırmızı (VCC)
         │
       [4.7kΩ]
         │
D5 ──────┴──────────────── Sarı (DATA)

GND ────────────────────── Siyah (GND)
```

### 4. MQ-135 (İç Mekan Hava Kalitesi) + Gerilim Bölücü
MQ-135 çıkışı 5V'a yaklaşabileceğinden NodeMCU `A0` (0–3.3V) girişini korumak için basit bir gerilim bölücü kullanın:

```text
MQ-135 VCC ──── 5V (VU / VIN)
MQ-135 GND ──── GND

MQ-135 AO ────[ 10kΩ ]────┬──── NodeMCU A0
                          │
                       [ 20kΩ ]
                          │
                         GND
```

*(Bu bölücü 5V girişi 3.33V seviyesine düşürür. Elinizde 20kΩ yoksa iki adet `10kΩ` dirençle 5V → 2.5V bölebilirsiniz.)*
