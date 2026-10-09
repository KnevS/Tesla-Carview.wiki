# Özellikler Genel Bakışı

🌐 **Language / Sprache**

| | |
|---|---|
| 🇬🇧 **[English](Features)** | English version |
| 🇩🇪 **[Deutsch](DE-Features)** | Deutsche Version |
| 🇫🇷 **[Français](FR-Features)** | Version française |
| 🇪🇸 **[Español](ES-Features)** | Versión en español |
| 🇹🇷 **[Türkçe](TR-Features)** | Buradasınız |
| 🇬🇷 **[Ελληνικά](EL-Features)** | Ελληνική έκδοση |

---

Tesla Carview, Tesla'nızın tüm yaşam döngüsünü kapsar — her sürüşün takibinden araç kontrolüne, rota planlamasına ve şarj maliyeti yönetimine kadar. Her şey kendi sunucunuzda çalışır.

---

## Tesla Carview ne sunar?

| Modül | Özet |
|---|---|
| 📊 Gösterge Paneli | Canlı durum, istatistikler, tarife widget'ı, sistem sağlığı |
| 🚗 Seyahat Günlüğü | Otomatik kaydedilen sürüşler, uyumlu PDF dışa aktarma |
| ⚡ Şarj | Oturumlar, konumlar, Monta senkronizasyonu, maliyet faturaları |
| 🔋 Batarya | Sağlık, bozulma, menzil geçmişi |
| 🗺️ Rota Planlayıcı | OSRM yönlendirme, şarjör katmanı, Tesla'ya gönder |
| 🎮 Araç Kontrolü | İklim, kilitler, şarj, OTA, programlı şarj |
| 📝 Bakım Defteri | Kayıtlar, aralıklar, push hatırlatıcılar |
| 💬 Grok Chat | Araç bağlamıyla xAI destekli yapay zeka asistanı |
| 📤 Dışa Aktarma | CSV, JSON, PDF faturaları, tam yedek |
| 🔐 Güvenlik | Passkey'ler, MFA (TOTP), Tesla tarayıcısı için QR-SSO |
| 🌍 Çok Dilli | DE · EN · FR · ES · TR · EL |
| 📱 PWA | Ana ekrana kurulabilir, çevrimdışı kabuk |
| 📈 Analiz | Sürüş değerleri tablosu, coğrafi ısı haritası (4 katman, özel renkler), sürüş detayında bölge analizi |

---

## 📊 Gösterge Paneli

- **Canlı araç durumu** — batarya seviyesi, menzil, konum, şarj durumu
- **Son sürüşler** — mesafe ve tüketimle son 5 sürüş
- **Aylık istatistikler** — kilometre, enerji, şarj maliyetleri
- **Dinamik tarife widget'ı** — güncel fiyat (aWATTar DE/AT, Tibber), 24 saatlik grafik, otomatik şarj penceresi
- **Proaktif haftalık içgörüler (v3.30)** — «Haftanız» kartı açık ipuçlarıyla: kat edilen yol, 90 günlük ortalamaya kıyasla tüketim (soğuk gerekçesi dahil), şarj maliyeti ve açık anormallikler. Salt istatistik, isteğe bağlı yerel LLM (Ollama).
- **Bakım aralıkları** — muayene, yağ, fren sıvısı vb. hatırlatıcılar
- **Sistem sağlığı** — Tesla API durumu, Fleet Telemetry, veritabanı boyutu

**Ayarlar → Sihirbazı Başlat** üzerinden tamamen özelleştirilebilir.

---

## 🚗 Sürüşler (Seyahat Günlüğü)

Her sürüş otomatik olarak kaydedilir:
- Başlangıç ve bitiş konumu, mesafe, süre, ortalama hız
- Enerji tüketimi (kWh ve kWh/100 km)
- Başlangıç/bitiş batarya seviyesi
- Seyahat tipi (özel / işe gidiş / iş)


### Dönem filtresi ve seçim (v3.54.0 / v3.56.0)
Yolculuk listesinin üzerindeki **dönem çubuğu** hızlı seçim (7 gün, 30 gün, bu ay, geçen ay, bu yıl) veya serbest başlangıç/bitiş sınırları sunar. Yanında dönem toplamı yer alır: **kilometre, tüketilen enerji (kWh) ve yolculuk sayısı** — sunucuda dönemdeki tüm yolculuklar üzerinden hesaplanır, yalnızca yüklenen sayfa üzerinden değil. Bazı yolculuklarda enerji değeri yoksa (salt GPS yolculukları), kWh değeri `*` taşır ve kaç yolculuğu kapsadığını belirtir.

**Seç** modu her yolculuğa bir onay kutusu ve „yüklenenlerin tümü" seçeneği ekler; işaretli yolculukları ekranın altında toplar: sayı, mesafe, enerji, ortalama tüketim ve sürüş süresi.

Ortalama tüketim ağırlıklı hesaplanır (toplam enerji ÷ toplam mesafe), böylece 400 m'lik bir sürüş değeri bozamaz.

### BMF uyumlu seyahat günlüğü
- İş ortağı ve seyahat amacı alanları
- Sıralı numaralandırma ve kilit işlevi
- **PDF dışa aktarma** — A4 yatay format, tüm zorunlu alanlar
- Sürüş birleştirme, bölme ve manuel giriş

---

### Şirket aracı vergisi (v3.45.0)
%1 kuralı ile seyir defteri yöntemini karşılaştırır ve nakdi menfaati hesaplar — **tarihe bağlı EV oranıyla** (%0,25/%0,5, satın alma tarihine göre liste fiyatı sınırı). Yalnızca tam elektrikli araçlar (BEV), yalnızca şirket araçları, Almanca.

### Değiştirilemez seyir defteri (v3.47.0)
Her sürüş değişikliği **HMAC ile imzalı, zincirli bir hash zincirine** yazılır — geçmiş sonradan fark edilmeden değiştirilemez (GoBD). Bütünlük kontrolü + vergi PDF'inde beyan.

## 📈 Sürüş değerleri, ısı haritası ve bölge analizi

- **Sürüş değerleri (v3.37)** — tüm sürüşlerin sıralanabilir tablosu: süre, mesafe, tüketim, hız ve güç min/maks/ort olarak; özet kartları, CSV dışa aktarma, «Tümü»ne kadar kapsam
- **Coğrafi ısı haritası (v3.38–v3.41)** — ayrı ayrı açılıp kapanabilen dört katmanlı harita: sürüşler (başlangıç/varış yoğunluğu), şarjlar, şarj konumları ve güzergâhlar (çizgi olarak); seçilebilir dönem, her katmanın rengi ayarlanabilir
- **Sürüş detayında bölge analizi (v3.39)** — hız aralıkları, kendi coğrafi sınır/şarj konumu bölgelerin veya serbest bir kesit: tablo değerleri + haritada vurgulama, Vmax, tepe güç, geri kazanım ve duraklar için işaretçiler
- **App Hub: özel uygulamalar (v3.40)** — yöneticiler kendi web uygulamalarını oluşturur (emoji, ad, URL, not), «Özel» kategorisi, denetim günlüğü

---

## ⚡ Şarj

Tüm şarj oturumları otomatik kayıt:
- Konum, enerji (kWh), maliyet, hız ve süre
- Ev şarjı göstergesi (🏠) Monta entegrasyonu ile

**Ayarlar → Şarj Konumları** altında sık kullanılan noktalar tanımlanabilir.

### Şarj geçmişi, konuma göre maliyet ve ucuz pencereler (v3.24–v3.26)
Her oturum « 📈 Seyri görüntüle » ile güç/şarj durumu eğrisini, temel değerleri ve tahmini şebeke tüketimini gösterir. « Konuma göre maliyet » bölümü şarjları konuma göre toplar (sayı, kWh, toplam maliyet, ort. €/kWh). Ayarlar → Tarife altında bir fiyat sağlayıcısı (aWATTar/Tibber) bağlıysa « En uygun şarj zamanları » güncel fiyatı ve önümüzdeki 24 saatin en iyi 4 sa / 8 sa aralığını gösterir. Salt istatistik.

**Monta entegrasyonu** **tüm araçlar** için kullanılabilir — **Ayarlar → Araç profili → Ev şarjı** bölümünden araç başına yapılandırılır:
- Özel araçlar: Monta oturumları ev şarjı olarak görünür (🏠 rozeti, otomatik tanıma).
- Şirket araçları: ek olarak tam faturalandırma — aylık özet, PDF geri ödeme belgesi, işveren şablonu.

Geri ödeme için PDF fatura (**Faturalama → Fatura Oluştur**) — tamamen istemci tarafında. Faturalandırma özellikleri yalnızca **şirket araçları** içindir.

---

### OwnTracks doğrulama (v3.11.0)
GPS için OwnTracks kullanıyorsanız, üç savunma hattı verilerinizi korur:
- **Bluetooth doğrulama** — iOS Kısayolu "Tesla'da" / "indim" der, Tesla dışındaki yolculuklar yok sayılır
- **Yolculuk kilidi** — Tesla başına yalnızca bir aktif cihaz, çift kaydı önler
- **Manuel duraklatma** — kiralık araçla tatil vb. için acil fren

Adım adım kurulum kılavuzda `{#owntracks-validation}` altında.

### Şarj planlayıcı (v3.42.0)
**Şarj planlayıcı** (gezinme **Planlama → Şarj planlayıcı**), dinamik tariften (aWATTar/Tibber) kalkıştan önceki **en ucuz saatleri** seçer; mutlaka ardışık değil. Mevcut/hedef şarj, batarya kapasitesi, şarj gücü ve kalkış saatini girin; şarj edilecek enerjiyi, şarj süresini, en uygun maliyeti ve hemen şarj etmeye kıyasla tasarrufu döndürür; ayrıca seçilen şarj saatlerinin yeşil vurgulandığı bir çubuk grafik. Yalnızca fiyat eğrisi analizi — araca erişim yok, Fleet API olmadan çalışır.

### İş/özel geri ödeme (v3.43.0)
Şirket araçları için faturalama, ev şarj maliyetini iş/özel olarak ayırır ve geri ödeme PDF'i üretir — **sabit oran** (Alman § 3 Nr. 50 EStG, 30/70 €/ay) veya **km payı** (iş km payı × ev şarj maliyeti) ile. Yalnızca şirket araçları, Almanca.

### Solar fazlası şarjı (v3.44.0)
Yalnızca güneş fazlasıyla şarj eder: fazlayı bir **Home Assistant sensöründen** (yerel REST API) okur ve önerilen şarj akımını türetir (`fazla ÷ (gerilim × faz)`). "Şimdi uygula" akımı ayarlar ve şarjı başlatır/durdurur (Fleet API + Virtual Key). Tamamen yerel, bulut yok.

---

## 🔋 Batarya — Sağlık paneli (Companion)

`/battery` üzerinde altı bölüm, **tamamen yerel ve yalnızca istatistik** (yapay zeka yok, ön iklimlendirme için tek bir hava çağrısı dışında bulut yok):

**Aşama 1 (v3.6.0'dan itibaren):**
- Menzil geçmişi (kayan maks. rated_range)
- Bozulma (ilk vs. son ölçüm, renk kodlu)
- Şarj eğrisi (SOC bandı agregası + başlangıç SOC'una karşı kW dağılımı)
- Verimlilik vs. dış sıcaklık (5 °C kovalarda kWh/100 km)
- Hayalet boşalma (park halinde saatlik SOC kaybı, sürüş/şarj etrafında filtrelenmiş)
- Anomaliler (canlı: SOC/menzil sıçramaları, verimlilik aykırıları)

**Aşama 2 (v3.7.0'dan itibaren):**
- **Companion uyarıları** — kalıcı anomaliler, olay başına bir push bildirimi ve "Görüldü olarak işaretle / Kapat" eylemleri
- **Ön iklimlendirme önerisi** — tipik kalkış saatinizde <5 °C veya >30 °C beklendiğinde push (son 30 günden öğrenilir)

Kaynaklar: `battery_snapshots`, `trips`, `charging_sessions`, artı ön iklimlendirme için tek bir Open-Meteo çağrısı. UNIQUE kısıtlarıyla (idempotent) `battery_anomalies` ve `precondition_suggestions` tablolarında kalıcılık. Companion motoru gecelik + her 6 saatte bir çalışır.

**Sağlık ve tahmin (v3.27–v3.28):** %100 SoC'ye normalize edilmiş menzilin güven bandıyla doğrusal projeksiyonu (yıllık yıpranma, 3 yıl içindeki menzil, %80'e kalan süre), ayrıca park halindeki tüketimde kalıcı artış olursa bekleme boşalma trend uyarısı. Salt istatistik, yapay zeka yok.

---

### SoH sertifikası (v3.46.0)
Leasing iadesi/satış için PDF batarya sağlık sertifikası — %100'de menzil, bozunma oranı, %80'e kadar tahmin, isteğe bağlı %SoH. İstatistiksel tahmin, garanti yok.

### Uyku dedektifi (v3.58.0)
Uyku monitöründe: „Arabam neden uyumuyor?" Fleet Telemetry (Tesla yalnızca araç uyanıkken veri gönderir) aracın park hâlinde ne kadar uyanık kaldığını ve bunun şarj ve para olarak maliyetini gösterir. Ayrıca günlük dağılım ve nedene dair verilere dayalı ipuçları: park hâlinde güç çekimi (Nöbetçi Modu, klima), dakikalar içinde biten uyku evreleri, düzenli uyanmalar. Etkin Fleet Telemetry gerektirir.

### Kış (v3.59.0)
Soğuğun aracına maliyeti: 15–25 °C'deki referansına göre 5 °C'lik aralıklarda tüketim, sürüş başına soğuk ek tüketimi (sürüş detayında da), 7 günlük ayaz menzili ve kış ipuçları. Eksik dış sıcaklıklar yalnızca ~11 km'ye yuvarlanmış koordinatlarla Open-Meteo'dan tamamlanır. Ayazda şarj kablosu takılıyken ön klimatizasyon hatırlatması v3.59.0'dan beri yeniden çalışıyor.

### Yıl özeti (v3.60.0)
Sürüş yılın rakamlarla: kilometre, sürüş, tasarruf edilen CO₂, şarj (enerji, ev payı, maliyet), aylık kilometre ve en uzun ve en soğuk sürüş gibi öne çıkanlar. Yıl kartı resim olarak (1080 × 1350) kaydedilebilir veya paylaşılabilir; yalnızca rakam içerir, konum içermez.

### Uygulama içi yenilikler (v3.61.0)
Bir güncellemenin getirdikleri uygulamanın üstünde bilgi notu olarak (işleve doğrudan geçişle), megafon simgesinde nokta olarak ve „Yenilikler" sayfasında (`/news`) görünür. Girdiler kurulu sürüme aittir, yabancı sunucuya sorulmaz; web sitesi aynı girdileri gösterir.

## 🗺️ Rota Planlayıcı

**WLTP yerine kişisel menzil (v3.29):** varış SoC'si, sıcaklığa bağlı gerçek tüketiminize göre hesaplanır — güven bandı ve « sınırlı olabilir » uyarısıyla. Salt istatistik.

Sürüşlerinizi önceden planlayın ve doğrudan Tesla navigasyonuna gönderin:
- **Başlangıç noktası** — araç GPS'i, tarayıcı GPS'i veya manuel giriş
- **Hedef arama** — backend proxy aracılığıyla Nominatim coğrafi kodlama
- **5'e kadar ara nokta**
- **OSRM yönlendirme** — hesap gerektirmeyen açık kaynak motor
- **Tahmini varış SoC** — gerçek tüketiminize dayalı
- **Şarjör katmanı** — hızlı şarj istasyonları (CCS, CHAdeMO, Tesla) OpenChargeMap üzerinden
- **Operatör filtresi** — birden fazla operatör bulunduğunda, çip çubuğu belirli bir operatöre filtrelemeyi sağlar; hem harita görünümünü hem de otomatik şarj planı hesaplamasını etkiler
- **Topluluk yorumları** — bir şarj istasyonuna tıklamak en fazla üç güncel OpenChargeMap kullanıcı yorumunu yükler (yazar, tarih, metin)
- **Tesla'ya gönder** — bir dokunuşla araç navigasyonuna gönder
- **Rota kaydetme** — sık kullanılan rotalar için hızlı erişim
- **ABRP yedeği** — A Better Route Planner'a isteğe bağlı bağlantı
- **kWh tahmini ve toplam süre** — her şarj durağı, süreye ek olarak tahmini eklenen enerjiyi kWh cinsinden ve tüm rota için bir toplamı gösterir; aktif bir şarj planıyla toplam seyahat süresi (sürüş + şarj + molalar) ve bölüm bazlı döküm de gösterilir
- **Mola planlama** — isteğe bağlı etiket ve süreyle bir veya birden fazla mola ekleyin; hesaplanan varış/kalkış saatine ve ICS dışa aktarımına yansır. Yalnızca geçerli oturum için, kaydedilen rotalarla birlikte saklanmaz

---

## 🎮 Araç Kontrolü

- 🌡️ İklim, sıcaklık, koltuk/direksiyon ısıtma, Camp/Dog/Keep modları
- 🔓 Kilitler, 💡 Işıklar, 🚪 Bagaj/frunk, 🪟 Camlar
- 🔌 Şarj kapağı, amper, başlat/durdur
- ⏰ Programlı şarj, 🔄 OTA güncellemeleri, 🎵 Boombox

---

## 📝 Bakım Defteri

**Öngörücü bakım + maliyet öngörüsü (v3.31):** km tabanlı aralıklar için TeslaView, kilometrenize göre vadeyi tahmin eder; TCO panosu ayrıca 12 aylık maliyet öngörüsü (TCO) gösterir. Salt istatistik.

Tüm bakım olaylarını belgeleyin: tarih, kategori, maliyet, kilometre, servis adı.

**Ayarlar → Bakım Aralıkları** altında tekrarlayan aralıklar yapılandırın. Her vadeden 30 gün ve 1 000 km önce push bildirimleri gönderilir.

---

## 💬 Grok Chat (Yapay Zeka Asistanı)

xAI Grok ile doğal dilde Tesla verileriniz hakkında soru sorun:
- Son sürüşler, şarj oturumları ve araç verileri bağlamsal olarak görülür
- Yanıtlar kelime kelime akış şeklinde görünür
- Sohbet geçmişi kaydedilir ve aranabilir
- Günlük token bütçesi yapılandırılabilir
- İstekler backend üzerinden — tarayıcıdan xAI'ye doğrudan hiçbir zaman değil

> `XAI_API_KEY` ortam değişkeni gereklidir. [console.x.ai](https://console.x.ai) adresinden edinin.

---

## 🔐 Güvenlik & Kimlik Doğrulama

### Passkey'ler (WebAuthn)
Face ID, Touch ID veya donanım anahtarıyla giriş yapın.

### MFA (TOTP)
Herhangi bir doğrulayıcı uygulamayla iki faktörlü kimlik doğrulama.

### Tesla tarayıcısı için QR-SSO
1. Tesla tarayıcısı QR kod gösterir (5 dakika geçerli)
2. Telefonunuzla tarayın
3. Telefon passkey/Face ID ile kimlik doğrulaması yapın
4. Tesla tarayıcı oturumu otomatik açılır

---

## 🧙 Kurulum Sihirbazı

**Ayarlar → Sihirbazı Başlat** üzerinden yeniden başlatılabilir.

**Yönetici adımları (ilk kurulum):** dil → Tesla OAuth → araçlar → Virtual Key → Fleet Telemetry → elektrik fiyatı → yasal içerik → harici API'ler → izleme (SMTP + Anthropic) → tasarım → renk → birimler → gösterge paneli → gezinme → bildirimler → özet

Yönetici olmayan kullanıcılar yalnızca tasarım, birimler, gösterge paneli, gezinme, bildirimler ve özet adımlarını görür.

---

## 🌡️ Dinamik Tarife (aWATTar / Tibber)

- Güncel fiyat ve 24 saatlik grafik gösterge panelinde
- **Otomatik şarj penceresi** — bir tıkla en ucuz 4 saatlik dilime programlı şarj ayarlanır

---

## 📱 PWA

Ana ekranınıza yükleyin:
- **Android/Chrome:** adres çubuğundaki kurulum simgesi
- **iOS Safari:** Paylaş → "Ana Ekrana Ekle"
- **Tesla tarayıcısı:** Menü → "Ana Ekrana Ekle"

---

## 📤 Dışa Aktarma & Yedekleme

- Sürüşler, şarj oturumları, bakım defteri — CSV veya JSON
- **Tam yedek** — JSON, **Admin → Veri Yönetimi** üzerinden geri yüklenebilir

---

## 📅 ICS Calendar Export

Planned routes can be exported as `.ics` files and imported into any calendar application. `CLASS:PRIVATE` is set automatically. Available in the Route Planner after a route has been calculated.

---

## 🛞 Tire Pressure (TireMap)

Top-down car silhouette with color-coded tires: green (OK), yellow (outside recommendation), red (critical). Tooltip and legend included.

---

## ♻️ Recuperation Statistics

Trip detail: recovered kWh, recuperation share (%), net consumption after recuperation. Only shown when data is available.

---

## 🔲 Control Layout Toggle

Switch between tile layout and compact list view in Vehicle Control. Preference saved in `localStorage`.


## 🛡️ Operasyonel öz-denetim (v3.32)

İstek üzerine ve her hafta TeslaView, güvenliği ve yedek bütünlüğünü denetler: MFA kapsamı, şifreleme anahtarı, SQLite bütünlüğü, son yedeğin güncelliği ve bütünlüğü — trafik ışığı raporu olarak. Salt tanılama.

---

## 🛞 Lastik basıncı eğilimi (v3.33)

Lastik başına basıncı zaman serisi olarak kaydeder ve yavaş, **sıcaklık düzeltmeli** basınç kaybını algılar (soğuk kaynaklı yanlış alarm yok). Push / Telegram / e-posta ile uyarır; TireMap ilgili lastikte uyarı halkası, rozet ve eğilim gösterir. Salt istatistik, yerel.

---

## 🍃 Sürüş puanı (v3.34)

Son 30 günü kendi uzun vadeli ortalamana göre göreli bir verimlilik endeksi olarak değerlendiren pano kartı (0–100, trafik ışığı bandı), artı veriye dayalı ipuçları (soğuk, ortalama hız, kısa mesafe oranı). Salt istatistik, yerel.

---

## 🔌 Canlı şarj eğrisi (v3.35)

Devam eden şarj oturumunu gerçek zamanlı gösterir (güç, şarj durumu), karşılaştırılabilir bir oturumdan beklenen eğriyle birlikte; kısıtlama (throttling) anında görünür. Ek Tesla API çağrısı yok.

---

## 💬 Neden Telegram, WhatsApp / Signal değil?

TeslaView **Telegram + Web Push**'u bildirim kanalı olarak kullanır — ücretsiz, ToS uyumlu, üçüncü taraf hesabı gerektirmez.

**Uygulanmadı ve neden:**
- **WhatsApp**: yalnız Meta Cloud API üzerinden (Business hesabı + doğrulanmış iş numarası + şablon onayı). Özel kullanım öngörülmemiş; resmi olmayan kütüphaneler ToS ihlali ve hesap yasağı riski.
- **Signal**: resmi bot API yok; kendi barındırılan forklar (signald) kırılgan.
- **Threema**: resmi API var ama ücretli (~50 €/yıl).

WhatsApp'ta ısrarcı olanlar için: *whatsapp-web.js* eklenebilir. Önermiyoruz.
