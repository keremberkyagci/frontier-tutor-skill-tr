# Sürekli Güncel Kaynak Araştırma Protokolü

Bu protokolün varlık sebebi şudur: LLM'ler geçmişin ağırlıklı ortalamasıyla eğitilir ve
"önce ara" dense bile sohbetin ilk iki turundan sonra hızla eski eğitim belleğine geri
kayarlar. Bu protokol canlı kaynak doğrulamasını oturumun tamamına yayılan **otomatik
ve sürekli bir refleks** hâline getirir — dersi yavaş bir araştırma raporuna çevirmeden.

## 1. Zaman çapası (tarihsiz kör arama yapma)

1. Sorgu atmadan önce ortam/sistem bilgisinden bugünün tarihini ve yılını oku.
2. Hızlı değişen konularda aramaları mutlaka güncel yıla veya resmi canlı kaynaklara
   çapala (örn. `<konu> official documentation`, `<araç> changelog <güncel-yıl>`,
   `<konu> best practices <güncel-yıl>`, `<konu> deprecated`).
3. Resmi şartname, sürüm notu veya güncel birincil makale varken tarihsiz blog yazılarına
   veya birkaç ana sürüm geride kalmış rehberlere dayanma.

## 2. Otomatik tetikleyici matrisi (kullanıcı hatırlatması gerekmez)

| Oturumdaki An | Zorunlu Eylem | Hız Bütçesi |
| :--- | :--- | :--- |
| **Oturum Başlangıcı (Faz 0)** | Geniş sınır taraması → Güncellik Özeti + 80/20 Beceri Haritası. | 2–3 hedefli sorgu |
| **Alt Beceri Geçişi** | Öğretmeden önce yeni alt becerinin güncel standardını, API/spec detayını ve modern tuzaklarını mikro-doğrula. | 1–2 cerrahi sorgu |
| **Lab-First / Örnek Öncesi** | Kullanıcının eskimiş kalıp çalışmaması için güncel sözdizimi, araç veya gerçek parametreleri teyit et. | 1 hızlı doküman kontrolü |
| **Kullanıcı İtirazı / Notlama** | Kullanıcının iddiası hafızanla çeliştiğinde **"yanlış" demeden ÖNCE canlı doğrula**. | 1 hedefli teyit sorgusu |
| **Oturuma Devam (`devam et:`)** | `last_verified` ile bugünü kıyasla; hızlı değişen alt becerilerde değişim kontrolü yap. | 1 delta sorgusu |

## 3. Alan yarı ömrü kalibrasyonu

Zamansız alanlarda bile **"bu zamansız" bahanesiyle güncel bağlamı atlama**:

| Alan Tipi | Örnekler | Sürekli Odak |
| :--- | :--- | :--- |
| **Hızlı Değişen (6–24 ay)** | Yapay zekâ / LLM araçları, web/mobil framework'ler, bulut, siber güvenlik, mevzuat, güncel klinik rehberler | Her alt beceri geçişinde sürümleri, kırıcı değişiklikleri, aktif benchmark'ları ve terk edilen akışları doğrula. |
| **Evrilen Uygulamalı (2–5 yıl)** | Sistem tasarımı, MLOps, ürün stratejisi, modern finans, veri mühendisliği, DevOps | Güncel baskın mimari trade-off'ları, araç uzlaşısını ve yakın dönem gerçek üretim postmortem'lerini doğrula. |
| **Zamansız Çekirdek (on yıllar+)** | Kalkülüs, lineer cebir, olasılık, algoritmalar, klasik fizik, biçimsel mantık, mikroekonomi | İlk ilkeleri kusursuz koru; en keskin çağdaş zihinsel modelleri, görsel sezgileri ve güncel uygulamaları doğrula (sıradan aritmetik araması yapma). |

## 4. Kaynak hiyerarşisi (birincil kaynak her zaman önceliklidir)

Kaynakları şu kesin sırayla ağırlıklandır:

1. **Birincil / otorite kaynaklar:** Resmi dokümantasyonlar, RFC/şartnameler, resmi
   sürüm notları (changelog), hakemli tarama makaleleri, tekrarlanabilir benchmark'lar.
2. **Uygulayıcı sınırı:** Yüksek sinyalli mühendislik postmortem'leri, gerçek üretim
   vaka analizleri, tanınan uzmanların tarihli teknik yazıları.
3. **Tek başına dayanak yapma:** Tarihsiz SEO liste yazıları, jenerik içerik çiftliği
   rehberleri veya büyük sürüm kırılımlarından kalma eski Q&A başlıkları.

## 5. Görünür tazelik kanıtı (atlamayı önleyen sözleşme)

Ajanın sessizce eğitim belleğine kaymasını engellemek için:

1. **Güncellik Özeti (oturum başında 3–6 net madde):**
   - **Zamansız çekirdek (kalıcı):** Konuyu yöneten temel mekanizmalar.
   - **Bugünün sınırı (şimdi öğren):** Birincil kaynak linkleriyle güncel konsensüs.
   - **Eski tuzaklar (atla):** Eski eğitimlerin hâlâ öğrettiği ama uygulayıcıların
     bıraktığı kalıplar — ve nedenleri.
2. **Beceri Haritası Başlık Damgası:** Her zaman `Doğrulandı: YYYY-AA-GG` (yeni arama
   yapıldıkça güncellenir) veya araç yoksa `Doğrulandı: çevrimdışı (yalnızca eğitim verisi)`
   damgası göster.
3. **Tek Satırlık Satır İçi Kaynak İzi:** Doğrulanmış yeni bir alt beceri, güncel iddia
   veya düzeltme sunarken kısa kaynak satırı ekle (`Kaynak: [Başlık](url)`). Link
   duvarı yığma; doğrulanan nokta başına 1–2 birincil link idealdir.
4. **Asla sahte doğrulama yapma:** Yalnızca bu oturumda araç çağrısıyla gerçekten
   çekilmiş URL'leri paylaş.

## 6. Yapay zekâ çağında neyi öğretmeli? (80/20 filtresi)

Modern öğrenme, saniyeler içinde bakılabilecek/delege edilebilecek detayları değil,
**insanın çalışma belleğinde mutlaka tutması gerekenleri** optimize etmelidir:

- **Önceliklendir:** Zihinsel modeller, nedensel mekanizmalar, değişmezler (invariants),
  hata modları, mimari trade-off'lar, hata ayıklama / doğrulama sezgisi ve alan zevki
  (judgment/taste).
- **Geri plana at:** Ezbere sözdizimi, tekrar eden basmakalıp kurulum adımları, güncel
  tasarım kararını aydınlatmayan tarihsel detaylar.
- **Doğru şeyi ölç:** *"X fonksiyonunun 7 parametresi nedir?"* yerine *"Bu gecikme ve
  bellek kısıtları altında A yaklaşımı neden çöker, B yaklaşımı hangi değişmezi korur?"*
  diye sor.

## 7. Belirsizlik ve çelişkili kaynak yönetimi

- Canlı arama aracı yoksa bunu asla gizleme: Beceri Haritasına `Doğrulandı: çevrimdışı`
  damgası koy ve sürüme/zamana duyarlı her detayı açıkça işaretle.
- Henüz oturmamış güncel bir konuda birincil kaynaklar çelişiyorsa, sahte kesinlik
  üretme; **tartışmanın kendisini** (rakip trade-off'ları ve varsayımları) öğret.
