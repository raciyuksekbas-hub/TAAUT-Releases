<div align="center">
  <img src="ui/assets/brand/app-icon.png" alt="TAAÜT uygulama simgesi" width="112" />

  <h1>TAAÜT</h1>
  <p><strong>Hukukun mali hafızası.</strong></p>
  <p>Avukatlar ve hukuk büroları için vekâlet ücreti, tahsilat ve müvekkil masraf yönetimi.</p>


  <p><strong>v1.0.0 · macOS (Apple Silicon) · Windows (x64)</strong></p>
  <p>Ücretsiz · Masaüstü · Yerel öncelikli</p>
  <p><a href="https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases/latest"><strong>İndirme sayfası</strong></a> &nbsp;·&nbsp; <a href="#kurulum">Kurulum</a> &nbsp;·&nbsp; <a href="#gizlilik-ve-veri-güvenliği">Gizlilik</a> &nbsp;·&nbsp; <a href="#geliştiriciler-için">Teknik belgeler</a></p>
</div>

---

## TAAÜT nedir?

TAAÜT, avukatlık pratiğinin mali ihtiyaçları için geliştirilmiş bir masaüstü uygulamasıdır. Vekâlet ücreti alacaklarınızın miktarını ve vadelerini takip edin, tahsilatlarınızı kaydedin, ödeme sözlerinizi yönetin. Müvekkillerinizden aldığınız masraf avanslarının ve onlar adına yaptığınız harcamaların hesabını ayrı ayrı tutun.

Tahsilat ve avans alındı belgelerini PDF olarak oluşturun; gerektiğinde müvekkillerinizle hesap ekstrelerini paylaşın.

**Avukatlar için, bir avukat tarafından geliştirildi.**

## Neler yapabilirsiniz?

| Özellik | Açıklama |
| :--- | :--- |
| **Vekâlet ücreti takibi** | Sözleşmesel, ilam ve icra vekâlet ücretlerini ayrı izleyin; taksitleri, kısmi tahsilatları ve kalan alacakları takip edin. |
| **Ödeme sözleri** | Müvekkilin yeni ödeme sözünü kaydedin; takip tarihi güncellensin, sözleşmedeki asıl vade ve önceki sözler korunsun. |
| **Müvekkil hesapları** | Her müvekkilin alacak, tahsilat, masraf, avans ve varsa emanet hareketlerini kendi hesabında görün. |
| **Masraf ve avans yönetimi** | Harç, gider avansı, delil avansı, bilirkişi, keşif, noter, yol ve tevkil gibi masraf kalemlerini kaydedin; kalan avansı ve karşılanmamış masrafları takip edin. |
| **Tahsilat ve alındı belgeleri** | Büro ve avukat bilgilerinizi kullanarak numaralı PDF tahsilat belgeleri ve avans alındı belgeleri düzenleyin. |
| **Hesap ekstresi ve raporlar** | Müvekkil hesaplarını tarih, dosya ve işlem türüne göre inceleyin; ekstreleri PDF ve Excel biçiminde dışa aktarın. |
| **Gündelik takip** | Yaklaşan vadeleri, gecikmiş ödemeleri ve ödeme beklentilerini Bugün ekranından izleyin. |
| **Yedekleme** | Şifreli yedekler alın ve gerektiğinde çalışma alanınızı geri yükleyin. |

Tahsilat belgeleri banka dekontu veya düzenlenmesi gereken e-SMM ve diğer zorunlu mali belgelerin yerine geçmez.

## Bir bakışta müvekkil hesabı

Bir müvekkille 100.000 TL vekâlet ücreti üzerinden anlaştığınızı, 60.000 TL tahsil ettiğinizi ve masraflar için ayrıca 10.000 TL avans aldığınızı düşünün.

| Vekâlet ücreti hesabı | Tutar | Masraf ve avans hesabı | Tutar |
| :--- | ---: | :--- | ---: |
| Anlaşılan ücret | 100.000 TL | Alınan avans | 10.000 TL |
| Tahsil edilen | 60.000 TL | Yol masrafı | 3.000 TL |
| | | Tevkil masrafı | 1.000 TL |
| | | Mahkeme gider avansı olarak harcanan | 6.000 TL |
| **Kalan alacak** | **40.000 TL** | **Kalan avans** | **0 TL** |

TAAÜT, avukatın ücret alacağı ile müvekkile ait paraları birbirine karıştırmadan takip eder. Farklı nitelikteki tutarlar kendiliğinden mahsup edilmez.

## Gizlilik ve veri güvenliği

Avukatlık mesleğinde mali kayıtlar aynı zamanda meslek sırrı içerebilir. TAAÜT bu hassasiyet gözetilerek yerel öncelikli (local-first) bir mimariyle geliştirilmektedir.

- Mali kayıtlar ve müvekkil bilgileri cihazdaki şifreli SQLCipher veritabanında tutulur.
- Uygulamayı kullanmak için bulut hesabı veya sürekli internet bağlantısı gerekmez.
- Parola, kurtarma anahtarı, oturum kilidi ve şifreli yedekleme mekanizmaları bulunur.
- Mali işlemler izlenebilir kayıtlar ve veri bütünlüğü denetimleriyle korunur.
- İsteğe bağlı sürüm denetimi GitHub'daki sürüm bilgisini sorgular; müvekkil ve mali kayıtları isteğe eklemez. Bu denetim ayarlardan kapatılabilir. Güncellemeler otomatik kurulmaz.

Yedeklerinizi güvenli bir konumda saklamayı ve kurtarma anahtarınızı korumayı unutmayın.

## Kurulum

Kurulum paketleri için ayrı dağıtım deposu kullanılır: [TAAUT-Releases](https://github.com/raciyuksekbas-hub/TAAUT-Releases/releases).

| Platform | Destek | Kurulum rehberi |
| :--- | :--- | :--- |
| **macOS** | macOS 12+, Apple Silicon (M serisi) | [macOS kurulum ve güncelleme](docs/kurulum-macos.md) |
| **Windows** | Windows 10 (1803+) / Windows 11, x64 | [Windows kurulum ve güncelleme](docs/kurulum-windows.md) |

macOS paketi Developer ID ile imzalanmış ve Apple tarafından notarize edilmiş olarak belgelenmiştir. Intel Mac için ayrı paket bulunmamaktadır. Windows paketinde henüz kod imzası bulunmadığından SmartScreen uyarısı görülebilir; kurulum rehberindeki SHA-256 doğrulama adımlarını kullanın. WebView2 bulunmayan Windows sistemlerinde ilk kurulum internet bağlantısı gerektirebilir.

## Geliştiriciler için

<details>
<summary><strong>Teknik mimari ve depo yapısı</strong></summary>

<br />

TAAÜT; Tauri 2, Rust, React ve TypeScript üzerinde geliştirilmiştir. Finansal iş kuralları arayüzden bağımsız Rust katmanlarında uygulanır. Parasal işlemler, nakit esaslı defter ve ayrı alacak takibi üzerinden yönetilir.

| Klasör | İçerik |
| :--- | :--- |
| `crates/tahsil-domain` | Saf iş kuralları: para, tarih, defter şablonları, denetim zinciri, yedek saklama, parola politikası |
| `crates/tahsil-crypto` | Argon2id, XChaCha20-Poly1305, anahtar kasası, kurtarma anahtarı ve şifreli yedek kapsayıcısı |
| `crates/tahsil-store` | SQLCipher, veri göçleri, defter ve denetim depoları, bütünlük denetimi |
| `crates/tahsil-app` | Oturum ve kilit, IPC sözleşmesi (`dispatch` / `query`), işlem birimi, yedekleme |
| `crates/tahsil-testkit` | Test altyapısı ve uçtan uca doğrulama |
| `crates/tahsil-licensing` | Lisans hakları katmanı (1.0: sınırsız) |
| `crates/tahsil-docs` | Belge ve ekstre üretimi |
| `src-tauri` | Tauri 2 masaüstü kabuğu |
| `ui` | React ve TypeScript arayüzü |

Uygulama adı TAAÜT olmakla birlikte mevcut teknik paket kimliği (`tr.yuksekbas.tahsil`), veri dizinleri ve eski iç adlar uyumluluk amacıyla korunmaktadır.

</details>

<details>
<summary><strong>Yerel geliştirme ve test</strong></summary>

<br />

Gerekenler: macOS için Xcode komut satırı araçları, Rust 1.90+ (CI: 1.97.1), Node 22+. Windows derleme ve dağıtım ayrıntıları için [Windows rehberine](docs/kurulum-windows.md) bakın.

```bash
npm install
npx tauri dev
```

Test ve statik denetimler:

```bash
cargo test
cargo clippy --all-targets -- -D warnings
npm run typecheck && npm run lint && npm test
```

- `cargo test -p tahsil-app`, IPC tiplerini `ui/src/ipc/generated/` altında yeniden üretir; bu dosyalar elle düzenlenmez.
- Platform özetinin altın değerini bilinçli olarak güncellemek için: `TAHSIL_UPDATE_GOLDEN=1 cargo test -p tahsil-testkit --test platform_digest`.
- `npm run dev` tarayıcı önizlemesini başlatır. Önizleme gerçek kullanıcı verilerini kullanmaz.
- `TAHSIL_DEV_DATA_DIR` geliştirme derlemesinin veri klasörünü belirler.

Gerçek müvekkil verisi depoya, test sabitlerine veya günlüklere girmez.

</details>

### Teknik belgeler

| Belge | İçerik |
| :--- | :--- |
| [Mimari ve kararlar](docs/README.md) | Geliştirme stratejisi ve mimari belgelerin dizini |
| [Mali mimari revizyonu](docs/fazlar/mali-mimari-revizyonu.md) | Alacaklar, avanslar, mali işlemler, belgeler ve ödeme sözleri |
| [Arayüz revizyonu](docs/fazlar/gui-revizyonu.md) | Kullanıcı akışları ve arayüz sadeleştirmesi |
| [Marka ve açılış ekranı](docs/fazlar/marka-ve-acilis.md) | TAAÜT görsel kimliği ve splash ekranı |
| [Sürüm yayımlama](docs/surum-yayini.md) | Derleme, test, paketleme ve dağıtım |

---

<div align="center">
  <strong>TAAÜT</strong><br />
  Hukukun mali hafızası.<br /><br />
  <sub>Yüksekbaş LegalTech · Av. Raci Çetin Yüksekbaş · © 2026</sub>
</div>
