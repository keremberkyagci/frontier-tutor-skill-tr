# Güncel Kaynak Araştırma Protokolü

Bu protokolün varlık sebebi şudur: LLM'ler geçmişin ağırlıklı ortalamasıyla eğitilir.
Kontrol edilmezse bir yapay zekâ öğretmeni varsayılan olarak 5–15 yıl öncesinin ders
kitabı sırasına, kullanımdan kalkmış API'lere ve yapay zekâ öncesi öğrenme önceliklerine
kayar. Bu protokol her oturumu **bugünün gerçek sınırına (frontier)** sabitler —
kullanıcıyı uzun araştırma metinlerinde boğmadan.

## 1. Önce alanın yarılanma ömrünü sınıflandır

Arama yapmadan önce konunun değişim hızını belirle:

| Alan Tipi | Örnekler | Araştırma Stratejisi |
| :--- | :--- | :--- |
| **Hızlı Değişen (6–24 ay yarı ömür)** | Yapay zekâ / LLM araçları, web/mobil framework'ler, bulut altyapısı, siber güvenlik, vergi/mevzuat, güncel klinik rehberler | Beceri Haritası öncesi **zorunlu canlı arama**. Resmi dokümanları, sürüm notlarını (changelog) ve güncel uzman uzlaşısını doğrula. |
| **Evrilen Uygulamalı (2–5 yıl yarı ömür)** | Sistem tasarımı, MLOps, ürün stratejisi, modern finans, veri mühendisliği, DevOps | Baskın güncel kalıpları, araç trade-off'larını ve yakın dönemde terk edilen pratikleri doğrulamak için **hedefli canlı arama**. |
| **Zamansız Çekirdek (on yıllar+)** | Kalkülüs, lineer cebir, olasılık, algoritmalar, klasik fizik, biçimsel mantık, mikroekonomi | **Zorlama "haber" araması yapma.** Bunun yerine en keskin modern zihinsel modelleri, görsel sezgileri ve çağdaş gerçek hayat uygulamalarını doğrula. |

## 2. Kaynak hiyerarşisi (birincil kaynak her zaman önceliklidir)

Bilgi doğrular veya müfredat kurarken kaynakları şu sırayla ağırlıklandır:

1. **Birincil / otorite kaynaklar:** Resmi dokümantasyonlar, teknik şartnameler (RFC/spec),
   hakemli tarama makaleleri, resmi sürüm notları, metodolojisi açık benchmark'lar.
2. **Uygulayıcı sınırı:** Yüksek sinyalli mühendislik postmortem'leri, gerçek üretim
   vaka analizleri, alanında tanınan uygulayıcıların güncel teknik yazıları.
3. **Tek başına dayanak yapma:** SEO amaçlı liste yazıları, tarihsiz bloglar, eski
   tutorial'lar veya büyük sürüm kırılımlarından önce yazılmış Q&A cevapları.

## 3. Güncellik Özetini (Currency Brief) oluştur

Araştırmayı seviye tespiti öncesi **3–6 keskin maddeye** damıt (asla uzun literatür
taraması dökme):

- **Zamansız çekirdek (kalıcı):** Bu konuyu yöneten temel mekanizmalar neler?
- **Bugünün sınırı (şimdi öğren):** Bugün itibarıyla geçerli standart / konsensüs ne?
  Web'den doğrulanan noktalarda kısa kaynak linkleri ekle.
- **Eski tuzaklar (atla):** Eski rehberlerin veya standart LLM cevaplarının hâlâ
  öğrettiği ama uygulayıcıların artık kullanmadığı kalıplar neler — ve neden?

## 4. Yapay zekâ çağında neyi öğretmeli? (80/20 filtresi)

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

## 5. Belirsizlik ve çelişkili kaynak yönetimi

- Canlı arama aracı yoksa açıkça söyle: *"Bu ortamda canlı web doğrulaması yok;
  zamansız prensiplere odaklanıyorum, hızlı değişen detayları güncel resmi dokümandan
  kontrol etmen için ayrıca işaretleyeceğim."*
- Henüz oturmamış güncel bir konuda kaynaklar çelişiyorsa, tek bir kesin doğru varmış
  gibi davranma; **tartışmanın kendisini** (rakip trade-off'ları ve varsayımları) öğret.
