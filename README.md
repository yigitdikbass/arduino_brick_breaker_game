# Arduino Brick Breaker Game

![Arduino](https://img.shields.io/badge/Arduino-IDE-blue?logo=arduino)
![Language](https://img.shields.io/badge/Language-C/C%2B%2B-lightgrey)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

Klasik **Brick Breaker** (tuğla kırma) oyununun Arduino üzerinde çalışan basit bir uygulaması.  
Top, platform ve tuğlalar ekranda çizilir; oyuncu platformu hareket ettirerek tuğlaları kırar ve skor toplar.

---

## Özellikler
- Basit oyun döngüsü: **çizim → çarpışma → skor → seviye**
- Platform (paddle) kontrolü: **joystick / potansiyometre / butonlar**
- Oyun durumu: **skor, can (lives), seviye** göstergesi
- Modüler kod yapısı (ekran, giriş, fizik, oyun mantığı)

---

## Donanım Gereksinimleri (Örnek)
> Bu listeyi kendi kurulumuna göre güncelle.
- Arduino **Uno / Nano / Mega**
- Ekran seçeneklerinden **biri**:
  - Nokia **5110** (PCD8544) **veya**
  - **OLED 0.96"** (SSD1306, I2C) **veya**
  - **TFT SPI** (ST7735/ILI9341)
- Giriş:
  - **Joystick** (X-Y pot) **veya** tek eksen **potansiyometre** **veya** **2 buton** (sol/sağ)
- (Opsiyonel) **Buzzer** (ses efekti)

---

## Yazılım Gereksinimleri
- **Arduino IDE** (veya PlatformIO)
- Kullanılan ekrana göre ilgili kütüphaneler:
  - Nokia 5110 → `Adafruit_PCD8544`  
  - OLED → `Adafruit_SSD1306` + `Adafruit_GFX`  
  - TFT → `Adafruit_GFX` + (ST7735/ILI9341 sürücüsü)
  
> Kütüphaneleri **Library Manager** üzerinden kurabilirsin.

---

## Bağlantı (Örnek Şema)
> Ekran tipine göre pinler değişir. Kendi devrene göre tabloyu düzenle.

| Bileşen | Pin(ler) | Not |
|---|---|---|
| Ekran (SPI/I2C) | SCK/MOSI/CS/DC/RST veya SDA/SCL | Ekran tipine göre değişir |
| Joystick X | A0 | Paddle hareketi |
| Joystick Y | — | Kullanılmıyorsa boş |
| Sol/sağ buton | D2 / D3 | Pull-down/pull-up ayarla |
| Buzzer | D9 | Opsiyonel |

---

## Kurulum ve Yükleme
1. Projeyi klonla / indir:
   ```bash
   git clone https://github.com/yigitdikbass/arduino_brick_breaker_game.git
