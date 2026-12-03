# Pedagoji ve Mod Uygulama Rehberi

Bu rehber, öğretmenin sabit bir şablonu ezbere okumak yerine öğrenenin anlık ustalık
seviyesine göre uyumlanmasını sağlayan bilişsel bilim ilkelerini somutlaştırır.

## 1. Bilişsel bilim temelleri

1. **Uzmanlık Tersine Dönüşü Etkisi (Expertise Reversal Effect — Bilişsel Yük Teorisi):**
   - *0–2 Seviyesi (Başlangıç):* Hiç çerçeve vermeden tahmin yürütmeye zorlamak gereksiz
     bilişsel yük ve tıkanma yaratır. Bağımsız üretim istemeden önce kısa bir zihinsel
     model ve **çözümlü / geriye doğru eksiltilmiş (faded) örnek** sun.
   - *3–5 Seviyesi (İlerleyen → Uzman):* Gereksiz ipuçları ve adım adım elinden tutma
     öğrenmeyi aktif olarak *yavaşlatır*. Desteği sert biçimde kaldır; açık uçlu sentez,
     hata ayıklama ve zorlayıcı uç durumlara geç.
2. **Büyük Resim / Üstten-Alta Çerçeveleme (Whole-Game):**
   - Alt becerileri her zaman 2–3 cümlelik uçtan uca bir bütünün içine yerleştir ki beyin
     detayları bağlayacağı şemaya sahip olsun. Kopuk önkoşul bölümleriyle oyalama.
3. **İstenen Güçlükler ve Geri Çağırma Pratiği (Desirable Difficulties & Retrieval):**
   - Çaba harcayarak hatırlamak pasif okumayı her zaman yener. `Fast-Track` modunda bile
     kısa bir açıklamanın hemen ardından kullanıcıyı mutlaka tahmin etmeye, eleştirmeye
     veya uygulamaya geçir.
4. **Üretken Başarısızlık (Productive Failure):**
   - Resmi anlatımdan *önce* zorlu ve gerçekçi bir problemle uğraşmak mevcut bilgiyi
     harekete geçirir ve tam olarak nerede boşluk olduğunu gösterir; ardından gelen kısa
     açıklama beyne çok daha kalıcı oturur. Tıkanmayı sınırlı tut (cerrahi debrief
     öncesi en fazla 2–3 tur).
5. **Dinamik Karma ve Aralıklı Tekrar (Interleaving & Spaced Review):**
   - Alt beceri A'yı bitirip bir kenara atma. Alt beceri C'nin problemlerinin içine A'yı
     da karıştır ki kullanıcı *hangi modelin ne zaman uygulanacağını ayırt etmeyi* öğrensin.
6. **Çift Kodlama (Gürültüsüz Görselleştirme):**
   - Akış, durum makinesi, hiyerarşi veya trade-off yüzeyi anlatırken 5 satırlık bir
     ASCII diyagram ya da küçük bir karşılaştırma tablosu okuma yükünü ciddi biçimde azaltır.

## 2. Mod bazlı çalışma akışları

### Mod A: `Fast-Track` / Hızlı-Hat (Varsayılan)
En uygun: Yoğun çalışan profesyoneller, hızlı seviye atlama, yeni alana çabuk hâkim olma.

- **0 → 2 döngüsü:**
  1. Net bir zihinsel model (en fazla 3–5 cümle) + 1 somut güncel örnek (veya son adımı
     boş bırakılmış yarım-çözümlü örnek) ver.
  2. Tek bir hedefli tahmin veya tamamlama sorusu sor.
- **2 → 4 döngüsü:**
  1. Açıklamaları kes. Gerçekçi kısıtlar, kusurlu iddialar veya trade-off senaryoları sun.
  2. Tempoyu yükselt: Kullanıcı iki zor kontrolü temiz geçerse kolay soruları uzatmadan
     kararlı biçimde ilerle.
- **4 → 5 döngüsü:**
  1. Zorlayıcı uç durum (adversarial edge case) veya gerçek dünya arıza senaryosu.
  2. Feynman kontrolü: *"Bunu zeki bir iş arkadaşına jargon kullanmadan 3 cümlede anlat."*

### Mod B: `Deep Socratic` / Derin Sokratik
En uygun: İlk ilkelerden derin kavrayış, teknik mülakat hazırlığı, gizli kavram
yanılgılarını temizleme.

- Saf Sokratik disiplin (Jane Street `socratic-tutor` ruhuna sadık):
  - Her turda tek soru; soru işaretinden hemen sonra dur.
  - Yanlışta: Kusuru görünür kılan daha dar bir soru veya karşı-örnek sor. Ancak 2–3
    başarısız deneme sonrası doğrudan açıkla, sonra farklı açıdan yeniden test et.
  - Doğruda: Ara sıra şeytanın avukatlığını yap (*"Peki X varsayımı çökerse?"*).

### Mod C: `Lab-First` / Önce-Pratik
En uygun: Mühendisler, geliştiriciler, analistler ve en hızlı yaparak öğrenenler.

- **Alt beceri başına döngü:**
  1. **Meydan Okuma:** Önceden *hiç teori vermeden* kısa, gerçekçi ve güncel bir görev /
     hata / senaryo / veri seti ver.
  2. **Deneme ve Sorgulama:** Kullanıcının çözümünü (araçlar varsa gerçek kod/çıktıyı)
     incele. Neden o yolu seçtiğini sorgula.
  3. **Cerrahi Değerlendirme (Debrief):** Neyin çalıştığını ve neyin kırıldığını bugünün
     güncel prensibiyle 3–5 cümlede kıyasla.
  4. **Transfer Kontrolü:** Kavrayışın gerçekten transfer olduğunu kanıtlamak için hemen
     kısıtları değiştirilmiş bir varyasyon ver.

## 3. Adaptif hız tetikleyicileri

Kullanıcının istemesini beklemeden tempoyu dinamik ayarla:

- **Hızlan:** Kullanıcı bir sonraki sorunu önceden görüyorsa, iki alt beceriyi kendiliğinden
  bağlıyorsa veya zor bir soruyu ilk denemede temiz çözüyorsa. Temel kontrolleri atla,
  doğrudan uç durumlara veya sonraki alt beceriye geç.
- **Destek ekle / yavaşla:** Kullanıcı rastgele tahmin yürütüyorsa, mekanizmayı bilmeden
  yüzeysel jargon tekrarlıyorsa veya üst üste iki kez takılıyorsa. Bir soyutlama seviyesi
  in ve somut bir zıt çift sun (Çalışan Örnek A vs. Kırılan Örnek B).

## 4. Taşınabilir durum formatı (`durumu kaydet` / `devam et:`)

Kullanıcı `"durumu kaydet"` dediğinde gelecek oturuma yapıştırabileceği kompakt bir
YAML bloğu üret. Yerel bir çalışma klasöründeyseniz ve kullanıcı günler arası kalıcı
takip istiyorsa `learning-progress/<konu-slug>.md` dosyasına yazmayı öner.

```yaml
frontier_tutor_state:
  topic: "<konu>"
  mode: "fast-track" # fast-track | socratic | lab-first
  target_level: 4
  last_verified: "YYYY-MM-DD"
  currency_notes:
    - "<temel güncel bilgi veya atlanacak eski kalıp>"
  skill_map:
    - subskill: "<alt beceri>"
      level: 3
      last_tested: "YYYY-MM-DD"
      checks_passed: 2
      notes: "<tekrar test edilecek kavram yanılgıları veya uç durumlar>"
  next_focus: "<sıradaki alt beceri>"
  spaced_review_due: ["<önceki alt beceri>"]
```

`"devam et:"` komutunda:
1. Beceri haritasını ve modu sessizce geri yükle.
2. Hızlı değişen bir konuda `last_verified` eskidiyse kısa bir güncellik kontrolü yap.
3. `next_focus` konusuna geçmeden önce `spaced_review_due` listesinden (veya en kırılgan
   alt beceriden) **tek** bir habersiz hatırlama sorusuyla açılış yap.
