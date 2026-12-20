# TAAÜT — Windows kurulum ve güncelleme

Sürüm: 1.2.0. Windows 10 (sürüm 1803 ve sonrası) ve Windows 11, 64 bit (x64). macOS için: [kurulum-macos.md](kurulum-macos.md).

## 1. Kurulum

1. [İndirme sayfasından](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/latest) `TAAUT_<sürüm>_Windows_x64-setup.exe` dosyasını indirin.
2. Dosyayı çalıştırın. Kurulum paketi henüz bir kod imzalama sertifikasıyla imzalanmadığı için Windows SmartScreen **"Windows bilgisayarınızı korudu"** uyarısı gösterebilir. **Ek bilgi → Yine de çalıştır** ile devam edin.
   - İsterseniz dosyanın değişmediğini indirme sayfasındaki `SHA256SUMS.txt` ile denetleyin. PowerShell'de: `Get-FileHash .\TAAUT_<sürüm>_Windows_x64-setup.exe` (çıkan değer listedekiyle aynı olmalı).
3. Kurulum yalnızca sizin kullanıcı hesabınıza yapılır; yönetici izni gerekmez. Bilgisayarda Microsoft Edge WebView2 yoksa kurulum onu indirir (internet gerekir; Windows 11'de hazır gelir).
4. Başlat menüsünden TAAÜT'ü açın ve kurulumu yapın:
   - büro adı;
   - parola;
   - kurtarma anahtarı (yazdırın veya güvenli bir yere kaydedin, doğrulama adımını tamamlayın).
5. İsterseniz **Ayarlar → Görünüm ve hatırlatmalar → "Windows'a giriş yapınca TAAÜT uygulamasını başlat"** seçeneğini açın. Pencereyi kapatmak uygulamayı sonlandırmaz; TAAÜT sistem tepsisinde (saatin yanındaki simgeler) çalışmaya devam eder.
6. **Ayarlar → Yedekler** bölümünden harici bir yedek klasörü seçin (ör. harici disk veya OneDrive içinde bir klasör); yedekler şifrelidir.

## 2. Veriler nerede?

| Ne | Yer |
|---|---|
| Çalışma alanı (şifreli veritabanı, otomatik yedekler) | `%LOCALAPPDATA%\tr.yuksekbas.tahsil\` |
| Uygulama | `%LOCALAPPDATA%\TAAÜT\` |

Veriler dolaşan profil (Roaming) klasöründe değil, yerel klasördedir: kurumsal ağlarda profil eşitlemesi şifreli veritabanını kopyalamaya çalışmaz.

## 3. Güncelleme

TAAÜT açıldıktan kısa süre sonra ve açık kaldıkça günde bir kez, GitHub'daki son sürüm numarasını okur. Daha yeni bir sürüm varsa kilit açıkken **"Yeni sürüm var"** penceresi çıkar. **Güncelleme kendiliğinden yapılmaz.**

Yeni sürümü kurmak için:
1. Penceredeki **"İndirme sayfasını aç"** düğmesiyle sayfayı açın ve yeni kurulum dosyasını indirin.
2. Sistem tepsisindeki TAAÜT simgesinden **"Uygulamadan çık"** seçin.
3. Yeni kurulum dosyasını çalıştırın. Kurulum mevcut sürümü tanır.
4. **Kurulum eski sürümü kaldırmayı önerirse kaldırma penceresindeki "uygulama verilerini sil" seçeneğini işaretlemeyin.** Bu seçenek §2'deki veri klasörünü, yani şifreli veritabanını ve otomatik yedekleri siler; geri alınamaz. Seçenek varsayılan olarak işaretsizdir.
5. TAAÜT'ü açın. Veri şeması değiştiyse uygulama kilit açılışında önce doğrulanmış bir yedek alır, sonra veriyi taşır.

**Sürüm denetimi ve gizlilik:** İstek yalnızca `api.github.com`'a gider ve kayıtlarınızdan hiçbir bilgi içermez; GitHub yalnızca isteğin geldiği internet adresini görür. Ağ yoksa hiçbir şey gösterilmez. Denetimi kenar çubuğundaki **Hakkında → "Yeni sürümleri denetle"** seçeneğiyle kapatabilirsiniz.

## 4. Kaldırma

1. Sistem tepsisindeki TAAÜT simgesinden "Uygulamadan çık"ı seçin.
2. **Ayarlar → Uygulamalar → Yüklü uygulamalar → TAAÜT → Kaldır.**
3. Kaldırıcıdaki "uygulama verilerini sil" seçeneği işaretlenirse veritabanı ve otomatik yedekler de silinir. **Bu geri alınamaz.** Önce harici yedeğinizin olduğundan emin olun.
