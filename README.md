# 🏭 Tank Isıtıcı ve Mikser Otomasyonu (TIA Portal / S7-1200)

Bu proje, Siemens TIA Portal V14 ortamında S7-1200 PLC mantığı kullanılarak geliştirilmiş **analog sıcaklık ölçümü (Pt100)**, **tampon süreli tank dolumu**, **ısıtma/karıştırma** ve **kontrollü tahliye** süreçlerini içeren bir endüstriyel proses otomasyonu uygulamasıdır.

---

## ⚙️ Network Bazlı Sistem Çalışma Açıklamaları ve Ekran Görüntüleri

### Network 1: Sistemi Başlat
`Start But (%I0.0)` tetiklendiğinde `SR` flip-flop blokunun `Set` girişi aktif olur ve `Sistem Genel Start (%M10.0)` çıkışı mühürlenir. `Stop But (%I0.1)` aktif olduğunda `R1` girişi üzerinden sistem durdurulur.

![Network 1](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network1.png)

### Network 2: Tankı Doldurma-1
Sistem genel startı (`%M10.0`) aktifken ve `Boşaltma Vanası (%Q0.3)` kapalıyken `Doldurma Vanası (%Q0.2)` sürülür. `Üst Seviye Sensör (%I0.3)` (NC) ve `Timer1.Q` (NC) kontakları paralel bağlanarak üst seviye sensörü sıvı tamponu oluşturulması sağlanır.

![Network 2](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network2.png)

### Network 3: Tankı Doldurma-2
Sistem genel startı (`%M10.0`) varken `Üst Seviye Sensör (%I0.3)` algılama yaptığında `Timer1 (TON)` 5 saniyelik (`T#5S`) gecikme saymaya başlar. Karıştırma sırasında oluşabilecek sıvı dalgalanmalarında vananın sürekli aç-kapa yapmasını önlemek için üst seviye algılandıktan 5 saniye sonra dolum kapatılır.

![Network 3](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network3.png)

### Network 4: Sıcaklık Okuma-1
Sistem genel startı (`%M10.0`) aktifken `Pt 100 Giriş (%IW96)` adresindeki ham analog giriş değeri `MOVE` komutu ile `%MW20` (`Tag_1`) bellek alanına aktarılır.

![Network 4](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network4.png)

### Network 5: Sıcaklık Okuma-2
`%MW20` (`Tag_1`) içindeki tam sayı (`Int`) değer önce `CONV (Int to Real)` ile gerçel sayıya (`%MD22` / `Tag_4`) dönüştürülür, ardından `DIV` komutu ile `10.0`'a bölünerek gerçek santigrat (`°C`) sıcaklık değeri `%MD26` (`Sıcaklık Değeri`) değişkenine yazılır.

![Network 5](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network5.png)

### Network 6: Isıtıcı ve Mikseri Çalıştırma
Sistem genel startı (`%M10.0`) aktifken, `Alt Seviye Sensör (%I0.2)` ve `Üst Seviye Sensör (%I0.3)` şartları sağlandığında ve `Sıcaklık Değeri (%MD26)` `50.0°C` veya altında olduğunda `Isıtıcı (%Q0.0)` ile `Mikser (%Q0.1)` birlikte devreye girer.

![Network 6](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network6.png)

### Network 7: Tankı Boşaltma
Sistem genel startı (`%M10.0`) aktifken, `Üst Seviye Sensör (%I0.3)` görüldüğünde ve sıcaklık `45.0°C` ile `55.0°C` aralığında olduğunda `Boşaltma Vanası (%Q0.3)` açılır ve kendi kontağıyla mühürlenir. Seviye `Alt Seviye Sensör (%I0.2)` altına inene kadar boşaltma işlemi sürer.

![Network 7](https://github.com/FurkanCsk/Tank-Isitici-ve-Mikser-Otomasyonu/blob/main/Network7.png)

---

## 🔌 I/O ve Bellek Tablosu

| Sembolik İsim | Adres | Veri Tipi | Açıklama |
| :--- | :--- | :--- | :--- |
| **Start But** | `%I0.0` | `Bool` | Sistemi başlatma butonu |
| **Stop But** | `%I0.1` | `Bool` | Sistemi durdurma butonu |
| **Alt Seviye Sensör** | `%I0.2` | `Bool` | Tank alt seviye sensörü |
| **Üst Seviye Sensör** | `%I0.3` | `Bool` | Tank üst seviye sensörü |
| **Pt 100 Giriş** | `%IW96` | `Int` | Pt100 analog sıcaklık girişi |
| **Isıtıcı** | `%Q0.0` | `Bool` | Tank ısıtıcı çıkışı |
| **Mikser** | `%Q0.1` | `Bool` | Tank mikser çıkışı |
| **Doldurma Vanası** | `%Q0.2` | `Bool` | Tank doldurma vanası çıkışı |
| **Boşaltma Vanası** | `%Q0.3` | `Bool` | Tank boşaltma vanası çıkışı |
| **Sistem Genel Start** | `%M10.0` | `Bool` | Genel çalışma durumu biti |
| **Sıcaklık Değeri** | `%MD26` | `Real` | Ölçeklenmiş sıcaklık değeri (`°C`) |

---

## 🛠️ Kullanılan Teknolojiler ve Bloklar
* **Yazılım:** Siemens TIA Portal V14
* **Programlama Dili:** LAD (Ladder Logic)
* **Kullanılan Komutlar:** `SR` Flip-Flop, `TON` Timer, `MOVE`, `CONV` (`Int to Real`), `DIV`, Karşılaştırma Komutları (`<=`, `>=`)
