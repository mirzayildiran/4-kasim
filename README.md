**Türkçe** · [English](README.en.md)

# 4 Kasım

**Çiftler, arkadaşlar ve gruplar için özel, paylaşılan bir alan; iPhone ve iPad için yerel olarak geliştirildi.**

**4 Kasım**, ücretsiz, Türkçe bir iOS ve iPadOS uygulamasıdır (18+). Baskısız günlük bağ, masa ve kart oyunları, birlikte ders çalışma ve grup araçları üzerine kurulu. İlişkileri ölçmek ya da etkinlik takip etmek yerine hafif sohbet başlatıcılarına, sunucuda korunan karşılıklı açılışlara ve dokunsal, yerel etkileşimlere odaklanır. Uygulamada yol gösteren, kodla çizilmiş ay maskotu **Gece**'dir.

<!-- [![App Store'dan indir](https://img.shields.io/badge/App_Store-Yak%C4%B1nda-000000?style=for-the-badge&logo=apple&logoColor=white)](#durum) -->

---

## Özellikler

Uygulama iki mod arasında kendini uyarlar: **çift modu** (**Bugün**, **Oyunlar**, **Sosyal** ve **Ayarlar**'ın yanında ayrı bir **Biz** sekmesi açılır) ve **arkadaş/grup modu**.

### Günlük ritüeller ve ortak alan (`Bugün` ve `Biz`)
- **Günün sorusu (cevapla, sonra gör):** İki partner arasında paylaşılan günlük, hafif bir soru. Sen cevabını gönderene kadar partnerinin cevabı sunucuda kilitli kalır; veritabanı ve API katmanında gizlice bakmak engellenir.
- **Onu ne kadar tanıyorsun?:** Çiftler ve arkadaş odaları için kendi cevabını verme ve tahmin etme setleri; setler sırayla açılır ve "cevapla, sonra gör" korumasıyla çalışır.
- **Günün fotoğrafı ve Fotoğraflarımız:** Uygulama içi 3:4 kamera (ön kameranın aynalı kadrajını korur), Polaroid tarzı kartlar, partnere, arkadaşlara ve gruplara aynı anda paylaşım ve zaman sıralı ortak galeri.
- **Şarkılarımız:** **iTunes Search** ve cihaz üzerinde **ShazamKit** mikrofon tanımasıyla çalışan ortak çalma listesi.
- **Birlikte izle:** Platform arama bağlantılı ortak izleme listesi ve **Live Activities** üzerinden eşzamanlı 10 saniyelik başlama geri sayımı.
- **Kalp atışı:** Dokunarak bir ritim ya da kamerayla nabız kaydet, animasyonlu atış boncukları olarak gönder.
- **Haritamız:** İsteğe bağlı, kaba konum paylaşımı (koordinatlar iki ondalık basamağa yuvarlanır, ~1 km hassasiyet; arka planda takip yok) ile partnerler arasındaki yaklaşık mesafe.
- **Seriler ve Dolap:** Günün sorusu, fotoğraf ve ders serileri; arkadaş ve grup serileri (*Birlikte gün*), seri dondurma ve kilometre taşları. Seriler tamamlandıkça **Gece** için kıyafet ve aksesuarlar açılır; hepsi özel vektör çizimle yerel olarak çizilir.

### Oyunlar (`Oyunlar`)
Üç ayrı mekânda toplanır:
- **Kahvehane (2–4 kişilik çevrim içi ve bot maçları):**
  - **Pişti** (klasik Türk kart oyunu)
  - **Eşli 101** (Gece ve arkadaş botlarıyla ya da gerçek oyuncularla 2'ye 2 eşli Okey 101)
  - **Tavla** (zarları sunucuda atılan, 3 seviyeli yapay zekâ botlu tavla)
  - **Boks** (iki tarafın aynı anda gizli hamle yaptığı sıra tabanlı boks)
- **Metro (çevrimdışı, tek kişilik):**
  - **Sudoku**, **Mayın**, **Solitaire** (Klondike), **Birleştir** (2048) ve **Blok** (blok bulmaca): hepsi çevrimdışı oynanır, ilerleme cihazda saklanır.
- **Ateş başı (yüz yüze grup oyunları):**
  - **Imposter** ve **Vampir Köylü**: roller, ipuçları ve oylama ortak odalarda oyuncu başına sunucuda süzülür; katı süre sınırı yoktur.

### Arkadaşlar, gruplar ve sosyal araçlar (`Sosyal`)
- **Arkadaş ve grup odaları:** QR ya da kodla davet, kalıcı gruplar ve seçilen arkadaşlar için anında açılan, gruba bağlı olmayan *halka* odaları.
- **Birlikte ders (*Ders*):** 25 dakikalık odak halkası ve kronometre; etkin arkadaşları ve grupları gösteren canlı ders halkaları, isteğe bağlı Ekran Süresi ile uygulama kilitleme, Kilit Ekranı ve Dynamic Island Live Activities.
- **Ne yapsak?:** Yemek fikirleri ve seçilmiş İstanbul/Ankara mekânları için Tinder tarzı kaydırmalı deste; eşleşmeler anonim açılır.
- **Grup kararı ve yardımcı araçlar:** Anketler (*Sandık*), en az transferle masraf paylaşımı (*Fiş*), masa üstü karar çarkı, zar, yazı tura ve takım bölücü, ortak testler, eğlencelik kahve falı ve isteğe bağlı, anonim **Yakındakiler**: kimlik ya da konum paylaşmadan yakındaki uygulama kullanıcılarını BLE ile sayar.

### Sistem entegrasyonları (`WidgetKit`, `ActivityKit`, `AppIntents`)
- **Ana Ekran ve Kilit Ekranı widget'ları:** Günün sorusu notu, seri yolu, fotoğraf bandı, takvim yaprağı ve ders sayacı.
- **Live Activities ve Dynamic Island:** Canlı ders sayacı, birlikte izle geri sayımı ve sıra/an güncellemeleri (oyun sırası, fotoğraf anı, kalp atışı).
- **iOS 18 Denetim Merkezi ve App Intents:** Hızlı eylemler ve Siri/Kestirmeler desteği.

---

## Ekran görüntüleri

| Bugün — iPhone | Oyunlar — iPhone | Pişti masası — iPhone | Eşli 101 masası — iPad (yatay) |
| :---: | :---: | :---: | :---: |
| <img src="gorseller/01-today-iphone.png" alt="iPhone'da Bugün ekranı" width="210" /> | <img src="gorseller/02-games-iphone.png" alt="iPhone'da Oyunlar mekânları ekranı" width="210" /> | <img src="gorseller/03-pisti-table-iphone.png" alt="iPhone'da Pişti masası" width="210" /> | <img src="gorseller/04-okey101-ipad-landscape.png" alt="iPad'de yatay Eşli 101 masası" width="320" /> |

| Sosyal — iPad | Biz — iPhone | Ders (Birlikte Halkası) — iPad (yatay) | Günün Sorusu — iPhone |
| :---: | :---: | :---: | :---: |
| <img src="gorseller/05-social-ipad.png" alt="iPad'de Sosyal ekranı" width="260" /> | <img src="gorseller/06-us-biz-iphone.png" alt="iPhone'da Biz ekranı" width="210" /> | <img src="gorseller/07-study-together-ipad-landscape.png" alt="iPad'de yatay birlikte ders ekranı" width="320" /> | <img src="gorseller/08-daily-question-iphone.png" alt="iPhone'da cevapla-sonra-gör günün sorusu ekranı" width="210" /> |

---

## Mimari

```mermaid
flowchart LR
    subgraph Apple["Apple istemcisi (iOS 17+ / iPadOS)"]
        App["SwiftUI uygulaması (iPhone ve iPad)"]
        Ext["WidgetKit, Live Activities ve Denetim Merkezi"]
        Outbox["Çevrimdışı giden kutusu ve yanıt önbelleği"]
        App <--> Ext
        App <--> Outbox
    end

    subgraph Vercel["Vercel üzerinde sunucu"]
        API["Next.js 15 Route Handlers (/api/v1)"]
        Cron["Vercel Cron (günlük, haftalık, temizlik)"]
    end

    subgraph Supabase["Supabase platformu"]
        Auth["Supabase Auth"]
        DB["Postgres + RLS + SECURITY DEFINER RPC'ler"]
        Storage["Supabase Storage (imzalı fotoğraf adresleri)"]
    end

    subgraph External["Dış servisler"]
        APNs["Apple Push Notification service (APNs)"]
        Brevo["Brevo işlem e-postası"]
        iTunes["Apple iTunes Search API"]
        Weather["Open-Meteo hava tahmini API"]
    end

    App -->|"HTTPS + Bearer JWT + Idempotency-Key"| API
    Outbox -->|"Aynı Idempotency-Key ile yeniden deneme"| API
    App -->|"İstemciden doğrudan müzik arama"| iTunes
    API --> Auth
    API --> DB
    API --> Storage
    API -->|"Uyarılar ve Live Activity güncellemeleri"| APNs
    API -->|"Tek kullanımlık kod ve yönetici özetleri"| Brevo
    Cron -->|"Zamanlanmış işler"| API
    Cron -->|"Şehir düzeyinde sabah hava durumu"| Weather
    APNs -->|"Uzaktan bildirim ve push-to-start"| Ext
```

---

## Mühendislik öne çıkanları

- **Çok katmanlı, kapsamlı test:**
  - `npx vitest run` ile doğrulanan **257 test dosyasında 2.545 sunucu ve oyun motoru testi**: API sözleşmeleri, kimlik ve hesap yaşam döngüsü, idempotency, gün sınırları, bildirimler, Pişti, Eşli 101, Boks ve Tavla (1.000 tohumlu bot-bot dayanıklılık oyunu dahil).
  - Satır düzeyi güvenlik (RLS) yalıtımını, RPC yetkilendirmesini ve depolama temizleme tetikleyicilerini doğrulayan **36 PostgreSQL SQL test paketi**.
  - iOS durum motorlarını, çevrimdışı kuyrukları, animasyonları ve çok cihazlı düzenleri kapsayan **72 XCTest birim testi dosyası** ve **79 XCUITest arayüz/duman/başarım testi dosyası**.
- **Veritabanı düzeyinde RLS yalıtımı:** Bütün çok kiracılı sınırlar (`couple_id`, `room_id`, `group_id`, `friendships`, `user_blocks`) PostgreSQL RLS politikaları ve `SECURITY DEFINER` RPC'lerle zorlanır. Başka bir çiftin, odanın ya da engellenen kullanıcının verisine yapılan sorgular boş ya da `not_found` döner.
- **Sunucuda zorlanan "cevapla, sonra gör":** Kullanıcı kendi girdisini göndermeden ne partnerin günlük cevabı ne de kilitli oda fotoğrafları ve tahminleri istemciye gönderilir. Postgres RLS politikaları (özyinelemesiz `SECURITY DEFINER` koşullarıyla) ve RPC'ler kilitli veriyi sorgu anında saklar.
- **Genel kilit sırası ve kilitlenme önleme (migration `075` tasarımı):** Özellikler arası kilitlenmeleri (eşzamanlı masraf düzenlemeleri, halka birleştirmeleri, gruptan ayrılmalar ve hesap silmeler gibi) ortadan kaldırmak için tasarım aşamasındaki migration `075` *(yalnız tasarım ve yerel doğrulama; üretime alınmadı)* tek ve belirli bir kilit hiyerarşisi tanımlar: advisory kilitler → gruplar → halka/çift/arkadaş odaları → parti oturumları → alt satırlar (birincil anahtara göre) → profiller → `auth.users` (en son, `NOWAIT` ile). Testlerde çalışma zamanı kilit seviyesi korumasıyla ve `40P01`/`40001` hatalarında sınırlı yeniden denemeyle doğrulanır.
- **Idempotency ve hesaba bağlı çevrimdışı giden kutusu:** Çevrimdışıyken sıraya alınan değişiklikler, sahip kimliği ve oturum kuşağıyla etiketlenmiş, kullanıcıya özel bir `Outbox`'ta diske yazılır (çıkış ya da hesap değişiminde hesaplar arası sızıntıyı önler). Her yazma, sunucuda `(user_id, route, request_hash)`'e bağlanan sabit bir `Idempotency-Key` taşır ve uyuşmazlıkta `422` döner. Kalıcı retler (`429`, içerik süzgeci) geçici `5xx` ve ağ hatalarından ayrılır; geçici hatalar üstel geri çekilmeyle yeniden denenir.
- **Katı `Europe/Istanbul` gün sınırları:** Bütün günlük sıfırlamalar, seriler, günün sorusu atamaları ve sabah hava durumu pencereleri hem sunucuda hem SQL katmanında tarihleri açıkça `Europe/Istanbul` saatine göre hesaplar. Eskimiş gün jetonları (`stale_day`) sessizce UTC gece yarısına kaydırılmaz, reddedilir.
- **Yerel iPad uyarlamalı tasarımı:** Geniş ekran (`regular` yatay boyut sınıfı) için özel düzenler, iOS 18 uyarlanabilir kenar çubuğu/sekme gezinmesi, okunabilir sütun sınırları, yan yana oyun ve ders görünümleri. Dikey, yatay ve iPad Split View genişliklerinde (`320 pt`, `507 pt`, `694 pt`) doğrulandı.
- **Önce erişilebilirlik (Dynamic Type AX5, VoiceOver, Hareketi Azalt):** Düzenler **AX5**'e kadar düzgün büyür (eğik kart yığınları, yatay şeritler ve çok sütunlu ızgaralar kesilmeden tek sütunlu dikey akışa döner). Anlamlı **VoiceOver** etiketleri, değerleri ve ipuçları sunulur; kilitli içerik ve süs simgeleri gizlenir. **Hareketi Azalt** açıkken yaylı ölçeklemeler, maskot zıplamaları ve konfeti patlamaları yerini yumuşak saydamlık geçişlerine bırakır.
- **OLED öncelikli koyu görünüm:** Uygulama kökünde saf siyah `#000000` zemine sabitlenmiştir; anlamsal özellik belirteçleri ve siyah yazılı, WCAG AA uyumlu beş neon yüzeyle eşleşir.

---

## Teknolojiler

- **iOS / iPadOS istemcisi:** Swift 5, SwiftUI, Observation, WidgetKit, ActivityKit (Live Activities), AppIntents, CoreHaptics, CoreLocation, CoreBluetooth, ShazamKit, AVFoundation, FamilyControls / ManagedSettings, MapKit, XCTest / XCUITest
- **Sunucu ve API:** Next.js 15 (App Router), TypeScript, Zod, Vercel Serverless Functions ve Vercel Cron
- **Veritabanı, kimlik ve depolama:** Supabase (PostgreSQL, satır düzeyi güvenlik, PL/pgSQL RPC'ler, Supabase Auth, Supabase Storage)
- **Bildirim ve dış API'ler:** Apple Push Notification service (APNs HTTP/2 JWT), Brevo işlem e-postası API'si, Apple iTunes Search API, Open-Meteo API
- **Test ve kalite:** Vitest, SQL RLS/RPC test paketleri, ESLint, Swift XCTest ve XCUITest

---

## Durum

**Geliştiriliyor — çok yakında App Store'da**
