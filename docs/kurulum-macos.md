# TAAÜT — macOS kurulum ve güncelleme

Sürüm: 1.2.0. macOS 12 ve sonrası, Apple Silicon (M serisi). Windows için: [kurulum-windows.md](kurulum-windows.md).

## 1. Kurulum

1. [İndirme sayfasından](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/latest) `TAAUT_<sürüm>_macOS_arm64.dmg` dosyasını indirin.
2. DMG'yi açın. **TAAÜT** simgesini **Applications** (Uygulamalar) kısayolunun üzerine sürükleyin.
3. Uygulamalar'dan TAAÜT'ü açın ve kurulumu yapın:
   - büro adı;
   - parola;
   - kurtarma anahtarı (yazdırın veya güvenli bir yere kaydedin, doğrulama adımını tamamlayın).
4. İsterseniz **Ayarlar → Görünüm ve hatırlatmalar → "Mac'e giriş yapınca başlat"** seçeneğini açın.
   - Uygulama kapalıyken bildirim gönderilmez.
   - Bu seçenek açıkken TAAÜT her zaman menü çubuğunda çalışır ve hatırlatmaları kaçırmazsınız.
5. **Ayarlar → Yedekler** bölümünden harici bir yedek klasörü seçin. Örneğin harici disk ya da iCloud Drive içinde bir klasör kullanabilirsiniz; yedekler şifrelidir.

Paket Developer ID ile imzalanmış ve Apple tarafından notarize edilmiştir. İnternetten indirilen DMG ve uygulama Gatekeeper uyarısı olmadan açılır.

**Paket yalnızca Apple Silicon (M serisi) Mac'ler içindir.** Intel Mac için paket bulunmamaktadır.

## 2. Veriler nerede?

| Ne | Yer |
|---|---|
| Çalışma alanı (şifreli veritabanı, otomatik yedekler) | `~/Library/Application Support/tr.yuksekbas.tahsil/` |

## 3. Güncelleme

TAAÜT açıldıktan kısa süre sonra ve açık kaldıkça günde bir kez, GitHub'daki son sürüm numarasını okur. Daha yeni bir sürüm varsa kilit açıkken **"Yeni sürüm var"** penceresi çıkar. **Güncelleme kendiliğinden yapılmaz.**

Yeni sürümü kurmak için:
1. Penceredeki **"İndirme sayfasını aç"** düğmesiyle sayfayı açın ve yeni DMG'yi indirin.
2. Menü çubuğundaki TAAÜT simgesinden **"Uygulamadan çık"** seçin.
3. Yeni DMG'deki TAAÜT'ü Uygulamalar klasöründekinin üzerine sürükleyin ("Değiştir").
4. TAAÜT'ü açın.

Veriler uygulama paketinin içinde değil, §2'deki klasörde durur. Bu yüzden güncelleme verilere dokunmaz. Veri şeması değiştiyse uygulama kilit açılışında önce doğrulanmış bir yedek alır, sonra veriyi taşır.

**Sürüm denetimi ve gizlilik:** İstek yalnızca `api.github.com`'a gider ve kayıtlarınızdan hiçbir bilgi içermez; GitHub yalnızca isteğin geldiği internet adresini görür. Ağ yoksa hiçbir şey gösterilmez. Denetimi kenar çubuğundaki **Hakkında → "Yeni sürümleri denetle"** seçeneğiyle kapatabilirsiniz.

## 4. Kaldırma

1. Menü çubuğundaki TAAÜT simgesinden "Uygulamadan çık"ı seçin.
2. TAAÜT'ü Uygulamalar klasöründen çöpe atın.
3. "Mac'e giriş yapınca başlat" açıksa uygulamayı silmeden önce kapatın. Unutulduysa Sistem Ayarları → Genel → Giriş Öğeleri'nden kaldırın.
4. Verileri de silmek isterseniz §2'deki klasörü silin. **Bu geri alınamaz.** Önce harici yedeğinizin olduğundan emin olun.
