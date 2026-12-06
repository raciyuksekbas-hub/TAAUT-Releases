# TAAÜT

**Avukatlar için ücretsiz, yerel-öncelikli vekâlet ücreti, tahsilat ve masraf takibi.**

TAAÜT; vekâlet ücreti alacaklarını, taksitleri, tahsilatları, ödeme sözlerini, masraf avanslarını ve dosya masraflarını tek yerden izlemenize yardım eden bir masaüstü uygulamasıdır. Tahsilat ve avans alındı belgelerini ve müvekkil hesap ekstresini (PDF ve Excel) üretir.

Kayıtlarınız yalnızca kendi bilgisayarınızda, şifreli olarak tutulur. Uygulama bir sunucuya kayıt göndermez; internete yalnızca yeni sürüm olup olmadığını öğrenmek için bağlanır.

> Bu depo TAAÜT'ün **macOS ve Windows dağıtım paketlerini** barındırır. Kaynak kod bu depoda yayımlanmamaktadır.

---

## Güncel sürüm: v1.0.0

| Platform | Paket | İndirme |
|---|---|---|
| **macOS 12+ — Apple Silicon (M serisi)** | DMG | [TAAUT_1.0.0_macOS_arm64.dmg](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/download/v1.0.0/TAAUT_1.0.0_macOS_arm64.dmg) |
| **Windows 10 / 11 — x64** | Kurulum | [TAAUT_1.0.0_Windows_x64-setup.exe](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/download/v1.0.0/TAAUT_1.0.0_Windows_x64-setup.exe) |

**Sürüm sayfası:** [TAAÜT v1.0.0](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/tag/v1.0.0)

### Platform notları

- macOS paketi yalnızca **Apple Silicon** işlemcili Mac'ler içindir. **Developer ID** ile imzalıdır, Hardened Runtime kullanır ve **Apple tarafından notarize edilmiştir**.
- Windows paketi **64 bit (x64)** sistemler içindir ve dijital olarak imzalanmamıştır. SmartScreen "Windows bilgisayarınızı korudu" uyarısı görülebilir: **Ek bilgi → Yine de çalıştır**.
- Windows kurulumu yalnızca sizin kullanıcı hesabınıza yapılır; yönetici izni gerekmez.

---

## Kurulum

- **macOS:** DMG'yi açın, **TAAÜT**'ü **Applications** klasörüne sürükleyin ve Uygulamalar'dan açın.
- **Windows:** Kurulum dosyasını çalıştırın, TAAÜT'ü Başlat menüsünden açın.

İlk açılışta büro adını, parolanızı ve kurtarma anahtarınızı belirlersiniz. Kurtarma anahtarını yazdırın veya güvenli bir yere kaydedin. Ardından **Ayarlar → Yedekler** bölümünden harici bir yedek klasörü seçin; yedekler şifrelidir.

## Güncellemeler

TAAÜT açıkken günde bir kez bu depodaki son sürümü denetler. Yeni sürüm varsa uygulama içinde **"Yeni sürüm var"** penceresi çıkar. Güncelleme kendiliğinden yapılmaz: yeni paketi bu sayfadan indirip kurarsınız.

1. Kurmadan önce uygulamadan çıkın: menü çubuğundaki (Windows'ta sistem tepsisindeki) TAAÜT simgesi → **Uygulamadan çık**.
2. Yeni sürümü kurun (macOS: Applications'taki TAAÜT'ün üzerine sürükleyin, "Değiştir").
3. Kayıtlarınız yerinde kalır. Veri yapısı değiştiyse uygulama ilk kilit açılışında önce doğrulanmış bir yedek alır, sonra veriyi taşır.

**Windows:** Kurulum eski sürümü kaldırmayı önerirse kaldırma penceresindeki **"uygulama verilerini sil"** seçeneğini **işaretlemeyin**. Bu seçenek şifreli veritabanınızı ve otomatik yedeklerinizi siler.

---

## Paket doğrulama

v1.0.0 dağıtım paketleri şu kaynak sürümünden üretilmiştir:

```text
Source build commit: 20bd2161fd5f6370baf2ad0ad4c4b8d43ecc3d81
```

SHA-256 değerleri:

```text
06a55a626b3d9a898dd98b5fbd3612832956da661d2937af4c9bc2137ece8a61  TAAUT_1.0.0_macOS_arm64.dmg
89335bfe5d1b490728d8f71ea50cf5c4e977d030c4223cf3fdbe7a71a38262c1  TAAUT_1.0.0_Windows_x64-setup.exe
```

Aynı değerler sürümdeki [`SHA256SUMS.txt`](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/download/v1.0.0/SHA256SUMS.txt) dosyasında da yer alır.

---

## Gizlilik

- Kayıtlar yalnızca bilgisayarınızda, şifreli veritabanında tutulur; yedekler de şifrelidir.
- Uygulama internete yalnızca sürüm denetimi için bağlanır: günde bir kez `api.github.com` üzerinden bu deponun son sürüm numarasını okur. Bu istekte kayıtlarınızdan hiçbir bilgi bulunmaz; GitHub yalnızca isteğin geldiği internet adresini görür. Denetim **Ayarlar → Hakkında** bölümünden kapatılabilir.
- Yapay zekâ servisi kullanılmaz.

## Yasal uyarı

TAAÜT'ün ürettiği tahsilat ve avans belgeleri resmî niteliği haiz değildir; serbest meslek makbuzu (e-SMM), fatura veya irsaliye yerine geçmez. Islak imza ile imzalandığı takdirde, özel hukuk hükümlerine göre basit makbuz hükmünde olabileceği değerlendirilebilir. İhtilaf hâlinde resmî kayıtlara itibar edilir.

---

Copyright © 2026 Raci Çetin Yüksekbaş. Tüm hakları saklıdır. Ücretsiz kullanılabilir; değiştirilemez, satılamaz ve izinsiz yeniden yayımlanamaz.
