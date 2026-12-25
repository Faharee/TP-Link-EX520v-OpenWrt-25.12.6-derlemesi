# TP-Link EX520v için OpenWrt 25.12.6 Derlemesi

TP-Link **EX520v** (Türk Telekom AX3000) router için hazırlanmış, test edilmiş **OpenWrt 25.12.6** imajlarını ve kurulum rehberini içerir.

> Kaynak depo: [Faharee/TP-Link-EX520v-OpenWrt-25.12.6-derlemesi](https://github.com/Faharee/TP-Link-EX520v-OpenWrt-25.12.6-derlemesi)

---

## Depodaki Dosyalar

| Dosya | Boyut | Açıklama |
| --- | --- | --- |
| `openwrt-25.12.6-mediatek-filogic-tplink_ex520v-initramfs-kernel.bin` | 9,0 MiB | RAM'den açılan geçici (initramfs) imaj. Kurulumun ilk aşamasında kullanılır. |
| `openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin` | 9,34 MiB | NAND'a kalıcı olarak yazılan asıl OpenWrt imajı. |
| `openwrt-25.12.6-mediatek-filogic-tplink_ex520v.manifest` | 5,7 KiB | İmajdaki paketlerin listesi. |
| `sha256sums` | 1,3 KiB | Dosyaların SHA-256 doğrulama değerleri. |

### SHA-256 Doğrulama

İndirdiğiniz imajların bozulmadığından emin olmak için `sha256sums` dosyasındaki değerlerle karşılaştırın:

```text
9b36613092bbf7de1e52c8c083c1f0a6603fd7604b34280fcb4da102453135c7 *openwrt-25.12.6-mediatek-filogic-tplink_ex520v-initramfs-kernel.bin
7f6b259d266202c12c99f4a5875a01bb12cc89878248ffb1dc01f6876ea685dd *openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin
```

**Linux / macOS:**

```bash
sha256sum -c sha256sums
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\openwrt-25.12.6-mediatek-filogic-tplink_ex520v-initramfs-kernel.bin -Algorithm SHA256
Get-FileHash .\openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin -Algorithm SHA256
```

---

## Donanım Özellikleri

| Bileşen | Özellik |
| --- | --- |
| **SoC** | MediaTek MT7981B (Filogic 820) – 2× ARM Cortex-A53 @ 1.3 GHz |
| **RAM** | 512 MiB DDR3 |
| **Flash** | 512 MiB SPI-NAND (Micron, NMBM) |
| **Wi-Fi** | MT7981 + MT7976 (2.4 GHz & 5 GHz, 802.11ax / Wi-Fi 6) |
| **Ethernet** | 3× GbE LAN + 1× GbE WAN |
| **USB** | 1× USB 3.0 |
| **Kalibrasyon** | `misc_ro` bölümünde 4 KiB MT7981 EEPROM |

## Bu Derlemenin Öne Çıkanları

- **Taban:** OpenWrt 25.12.6, Linux kernel 6.12.112
- **Wi-Fi:** 5 GHz'de 160 MHz (`HE160`) ve DFS desteği
- **LuCI arayüzü:** Türkçe dil paketleri dahil (`luci-i18n-base-tr`, `luci-i18n-firewall-tr`, `luci-i18n-package-manager-tr`)
- **Paket yöneticisi:** `apk` (OpenWrt 25.12 tabanlı)
- **Donanım hızlandırma:** PPE / WED (Flow Offloading) desteği
- **Ek sürücüler:** USB depolama (ext4, exFAT, NTFS3), PPPoE, BBR, TUN
- **Bootloader güvenliği:** Stok BL2 / FIP / birincil U-Boot yapılarına dokunulmaz

---

## ⚠️ Uyarılar

- Bu imajlar **yalnızca TP-Link EX520v** içindir. Farklı bir modelde veya revizyonda çalıştırmayın.
- Kurulum **UART (seri konsol) erişimi** gerektirir. Cihazın kasasını açmanız ve kart üzerindeki UART pinlerine erişmeniz gerekir.
- İşlemler sırasında **VCC/3.3V hattını karta bağlamayın**; yalnızca RX, TX ve GND kullanın.
- Kurulum öncesi mümkünse tüm MTD bölümlerinin yedeğini alın (Wi-Fi kalibrasyonu ve MAC adresleri bu bölümlerde bulunur).
- Üçüncü taraf yazılım yükleme tamamen sizin sorumluluğunuzdadır; garanti kapsamınız etkilenebilir.

---

## Gereksinimler

- TP-Link EX520v router
- USB-TTL (3.3V) seri adaptör (FTDI, CP2102, CH340 vb.)
- 3× jumper kablo (RX, TX, GND)
- Kasayı açmak için tornavida (Torx/Phillips)
- Bilgisayarda `tftp`, `ssh` ve `scp` araçları
  - Linux/macOS: hazır gelir
  - Windows: [Tftpd64](https://pjo2.github.io/tftpd64/) + PuTTY / WinSCP veya WSL2
- İnternet bağlantısı (imajları indirmek için)
- Ethernet kablosu (router'ı bilgisayara bağlamak için)

---

## Kurulum

Kurulumun özeti: **initramfs imajı TFTP ile RAM'e yüklenip açılır, ardından sysupgrade imajı SSH üzerinden NAND'a yazılır.** Stok bootloader'a hiçbir şekilde dokunulmaz.

### 1. İmajları İndirin

Depodaki iki imaj dosyasını bilgisayarınıza indirin:

- `openwrt-25.12.6-mediatek-filogic-tplink_ex520v-initramfs-kernel.bin`
- `openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin`

İndirdikten sonra SHA-256 değerlerini yukarıdaki bölümdeki değerlerle doğrulayın.

### 2. UART Bağlantısını Yapın

![TP-Link EX520v UART pinout](images/uart-pinout.jpg)

*Şekil: EX520v kartı üzerindeki UART pinleri (TX, RX, GND, 3.3V). Fotoğrafta sarı işaretli iki pad'in köprülenmesi gerekir; RX/TX sinyalleri ancak bu şekilde pinlere ulaşır.*

1. Router'ın kasasını açın ve kart üzerindeki UART pinlerini bulun.
2. USB-TTL adaptörünü şu şekilde bağlayın:
   - Adaptör **RX** → Kart **TX**
   - Adaptör **TX** → Kart **RX**
   - Adaptör **GND** → Kart **GND**
   - **VCC/3.3V bağlamayın.**
3. Seri terminal programını (PuTTY, minicom, screen vb.) şu ayarlarla açın:

```text
Baud rate:    115200
Data bits:    8
Parity:       None
Stop bits:    1
Flow control: None
```

> Not: Bağlantı kararsızsa veya birden fazla deneme yapacaksanız pinleri lehimlemeniz önerilir.

### 3. Bilgisayarı TFTP İçin Hazırlayın

1. Bilgisayarınızın Ethernet arayüzüne sabit IP verin: **192.168.1.2** (alt ağ maskesi `255.255.255.0`).
2. Bilgisayarınızda bir TFTP sunucusu başlatın ve kök dizinini imajların bulunduğu klasör yapın.
   - **Linux:** `tftpd-hpa` veya `dnsmasq --enable-tftp --tftp-root=/imaj/klasoru`
   - **Windows:** Tftpd64 → *Browse* ile imaj klasörünü seçin, *Server interfaces* olarak `192.168.1.2` seçili olsun.
3. Güvenlik duvarının **UDP 69** portunu engellemediğinden emin olun.

### 4. Router'ı TFTP ile RAM'den Açın

1. Seri terminali açık bırakarak router'ı açın.
2. U-Boot menüsüne girmek için açılış sırasında terminalden tuşa basın (genellikle `Enter` veya `0`).
3. U-Boot komut satırında aşağıdaki komutları çalıştırın:

```bash
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.2
tftpboot 0x46000000 openwrt-25.12.6-mediatek-filogic-tplink_ex520v-initramfs-kernel.bin
bootm 0x46000000
```

Bu aşamada NAND'a hiçbir şey yazılmaz; cihaz yalnızca RAM üzerinden geçici olarak OpenWrt ile açılır. Router kapatılıp açılırsa stok firmware'e döner.

### 5. Sysupgrade İmajını NAND'a Yazın

Router initramfs ile açıldıktan sonra LAN üzerinden `192.168.1.1` adresinden erişilebilir olur.

1. Sysupgrade imajını SCP ile router'ın `/tmp/` dizinine kopyalayın:

```bash
scp openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
```

2. SSH ile bağlanın:

```bash
ssh root@192.168.1.1
```

3. İmajı NAND'a yazın:

```bash
sysupgrade -n /tmp/openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin
```

`-n` bayrağı, mevcut ayarları korumaya çalışmadan temiz bir kurulum yapar (ilk kurulum için önerilir). İşlem tamamlandığında router yeniden başlar ve artık NAND üzerinden OpenWrt ile açılır.

---

## Kurulum Sonrası

1. Tarayıcıdan **http://192.168.1.1** adresine gidin (LuCI arayüzü).
2. İlk girişte `root` kullanıcısı için bir parola belirleyin.
3. Wi-Fi ağlarını **Network → Wireless** menüsünden yapılandırın (2.4 GHz ve 5 GHz).
4. Donanım hızlandırmayı **Network → Firewall → General Settings** altından etkinleştirin.

### Doğrulama

SSH üzerinden bağlanıp aşağıdaki komutla model ve imaj bilgisini kontrol edebilirsiniz:

```bash
ubus call system board
```

Beklenen çıktıda model olarak `TP-Link EX520v` ve sürüm olarak `25.12.6` görünmelidir.

---

## Güncelleme (wmemcmp/ex520v Portu Kuruluysa)

> **Önemli:** Bu güncelleme yöntemi **yalnızca router'ınızda [wmemcmp/ex520v](https://github.com/wmemcmp/ex520v) portu (SNAPSHOT tabanlı sürüm) kuruluysa** çalışır. Stok (fabrika) firmware'de veya farklı bir OpenWrt yapısında bu adımları kullanmayın; bu durumda yukarıdaki **UART + TFTP** kurulumunu izleyin.

wmemcmp/ex520v portu kuruluysa bu 25.12.6 derlemesine **sysupgrade** ile geçebilirsiniz. UART, TFTP veya yeniden kurulum gerekmez:

1. Ayarlarınızı yedekleyin: **System → Backup / Flash Firmware → Generate archive**.
2. **LuCI:** System → Backup / Flash Firmware → *Flash new firmware image* → `openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin` dosyasını seçin.
3. **"Keep settings" seçeneğini işaretlemeyin** (farklı sürüm tabanı olduğu için temiz kurulum önerilir).
4. *Flash image* → *Verify* adımını onaylayın; router yeniden başladıktan sonra 25.12.6 kurulu olur.

**CLI ile:**

```bash
scp openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
sysupgrade -n /tmp/openwrt-25.12.6-mediatek-filogic-tplink_ex520v-squashfs-sysupgrade.bin
```

> Not: `-n` bayrağı ayarları korumaz. Güncelleme sonrası Wi-Fi ve ağ ayarlarını yeniden yapmanız gerekir.

---

## Sorun Giderme

| Sorun | Çözüm |
| --- | --- |
| **TFTP zaman aşımına uğruyor** | Bilgisayarın IP'sinin `192.168.1.2` olduğundan, TFTP sunucusunun çalıştığından ve UDP 69 portunun engellenmediğinden emin olun. |
| **Seri konsolda çıktı yok** | Baud hızının `115200` olduğunu, RX/TX hatlarının çapraz bağlandığını ve GND'nin ortak olduğunu kontrol edin. |
| **`sysupgrade` sonrası cihaza erişilemiyor** | Birkaç dakika bekleyin; ilk açılışta UBI/overlay hazırlığı zaman alabilir. Sorun sürerse UART üzerinden açılış loglarına bakın. |
| **Wi-Fi görünmüyor** | `misc_ro` kalibrasyon bölümünün silinmediğinden emin olun; fabrika yedeğiniz varsa geri yükleyin. |
| **İmaj doğrulama hatası** | Dosyayı yeniden indirin ve SHA-256 değerini `sha256sums` ile karşılaştırın. |

---

## Kaynaklar ve Teşekkürler

- [Faharee/TP-Link-EX520v-OpenWrt-25.12.6-derlemesi](https://github.com/Faharee/TP-Link-EX520v-OpenWrt-25.12.6-derlemesi) – Bu derlemenin kaynağı
- [wmemcmp/ex520v](https://github.com/wmemcmp/ex520v) – EX520v OpenWrt port projesi ve UART + TFTP kurulum rehberi
- [Techolay – TP-Link EX520v için OpenWrt 25.12.6 derlemesi](https://techolay.net/sosyal/konu/tp-link-ex520v-icin-openwrt-25-12-6-derlemesi.227278/)
- [Techolay – TP-Link EX520v OpenWrt kurulumu](https://techolay.net/sosyal/konu/tp-link-ex520v-openwrt-kurulumu.214971/)
- [OpenWrt Projesi](https://openwrt.org/)

## Sorumluluk Reddi

Bu depodaki imajlar ve rehber "olduğu gibi" sunulmaktadır. Cihazınıza üçüncü taraf yazılım yüklemek kendi sorumluluğunuzdadır. İşlemlere başlamadan önce mevcut bölümlerin yedeğini alın; oluşabilecek hasarlardan depo sahipleri sorumlu tutulamaz.

<p align="center" style="color:#d00000; font-size:1.6em; font-weight:800; line-height:1.5;">
  Operatöre ait ürünlere kurmanız önerilmez.<br>
  <span style="font-size:1.5em; font-weight:900;">TÜM SORUMLULUK KULLANICIYA AİTTİR</span>
</p>
