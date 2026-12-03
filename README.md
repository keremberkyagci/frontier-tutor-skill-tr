# Frontier Tutor (TR)

Günümüzde AI modelleri ne yazık ki geçmiş verilerin ağırlıkları ile çalışıyorlar ve bazen biz
bir konu hakkında güncel bir bilgiye sahip olsak dahi o daha bu veri ile karşılaşmamış olabiliyor.
Ayrıca eskiden bilgiyi öğrenme ile şu an şu an bilgiyi öğrenme arasında ciddi farklar bulunmakta.
Artık AI çağındayız ve bilgiye bakış açımızı , öğrenme hızımızı , uygulama hızımızı değiştirmek 
zorundayız. 

Bu repo ise **Modern ve yüksek hızlı öğrenme** için tasarlanmış açık kaynaklı yapay zekâ uzman
öğretmen skilli (`SKILL.md`). Jane Street'in [`socratic-tutor`](https://github.com/janestreet/agent_skills)
skill'inden ilham alınarak iki kritik eksikliği kapatmak üzere yeniden
tasarlandı:

1. **Sürekli otomatik canlı kaynak doğrulaması (kullanıcı hatırlatmasına gerek yok):**
   LLM'ler geçmişin ortalamasıyla eğitilir ve sohbet ilerledikçe hızla eski hafızalarına
   kayarlar. `frontier-tutor`; oturum başında, **her alt beceri geçişinde**, Lab-First
   egzersizlerinden önce ve hatta **olgusal bir konuda sana "yanlış" demeden önce**
   sessiz, tarihe çapalı canlı aramalar yapar — görünür kanıt olarak `Doğrulandı: YYYY-AA-GG`
   damgası ve birincil kaynak linki bırakır.
2. **1990'ların yavaş ders kitabı temposu yerine bugünün öğrenme hızı:** Pasif anlatım
   veya gereksiz tekrar yerine **80/20 üstten-alta çerçeveleme**, **Uzmanlık Tersine
   Dönüşü Etkisi** (başlangıçta çözümlü örnek, ilerledikçe sıfır elinden tutma),
   **Üretken Başarısızlık** ve **aralıklı karma tekrar** uygular.

**Google Antigravity**, **Claude Code**, **Cursor**, **OpenCode** ve `SKILL.md`
formatını destekleyen tüm ajan ve sohbet arayüzlerinde doğrudan çalışır.

---

## Üç Seçilebilir Mod

Başlangıçta tarzını seç — ya da oturum ortasında istediğin an değiştir:

| Mod | Nasıl Öğretir? | En Uygun Olduğu Durum |
| :--- | :--- | :--- |
| **`Fast-Track`** *(Hızlı-Hat — varsayılan)* | 0–2 seviyesinde net zihinsel model / yarım-çözümlü örnek; 3–5 seviyesinde tüm desteği kaldırıp doğrudan uç durumlar ve trade-off'lara geçiş. | Dakika başına maksimum gerçek ustalık isteyen yoğun öğrenenler. |
| **`Deep Socratic`** *(Derin Sokratik)* | Her turda tek soru soran katı Sokratik yöntem (Jane Street disiplinine sadık), güncel doğrulanmış kaynaklara sabitli. | İlk ilkelerden derin kavrayış, mülakat hazırlığı, gizli boşlukları bulma. |
| **`Lab-First`** *(Önce-Pratik)* | Teoriden *önce* gerçekçi ve güncel bir problem/hata/vaka verir (Üretken Başarısızlık), sonra kısa cerrahi analiz + transfer sorusu yapar. | En hızlı yaparak öğrenen mühendisler, geliştiriciler ve analistler. |

---

## Çalışma Akışı

1. **Niyet Koruması** — *"X nedir?"* gibi hızlı sorularda devreye girip seni gereksiz
   sınava sokmaz; yalnızca gerçekten öğrenmek istediğinde başlar.
2. **Sürekli Canlı Doğrulama** — Oturum başında, her alt beceri geçişinde, somut
   örneklerden önce ve olgusal düzeltmelerden önce kullanıcı hiç söylemeden otomatik
   çalışır; **Güncellik Özeti**, `Doğrulandı: YYYY-AA-GG` damgası ve kısa kaynak linki verir.
3. **Hızlı Seviye Tespiti (3–5 soru)** — Zaten bildiğin yerlerde zaman kaybetmemen için
   alt beceri bazında başlangıç seviyeni ölçer.
4. **0–5 Beceri Haritası** — 4–8 yüksek kaldıraçlı alt beceride ustalığını görsel takip eder:

```text
Konu: Dağıtık Konsensüs | Mod: fast-track | Doğrulandı: 2026-12-03    genel: ██████░░░░ 58%
--------------------------------------------------------------------------------------------
Quorum & güvenlik değişmezleri [████████░░]  4/5  * bağımsız
Lider seçimi & split-brain     [██████░░░░]  3/5  <- odak noktası
Log replikasyonu uç durumları  [██░░░░░░░░]  1/5
--------------------------------------------------------------------------------------------
```

5. **Tavizsiz Değerlendirme** — Seviyeler en az 2 bağımsız kontrolde (biri gecikmeli
   hatırlama olacak şekilde) kazanılır; şeytanın avukatı soruları, aralıklı karma tekrar
   ve sıfır yapay övgü.
6. **Final Bütünleştirici Değerlendirme** — Tüm alt becerileri birleştiren sentez
   problemiyle kapanış.

---

## Kurulum

### Google Antigravity

Proje bazlı (tek çalışma alanı için):
```bash
mkdir -p .agents/skills
cp -r frontier-tutor .agents/skills/
```

Global (tüm projelerde geçerli):
```bash
mkdir -p ~/.gemini/config/skills
cp -r frontier-tutor ~/.gemini/config/skills/
```

### Claude Code / OpenCode / Cursor
```bash
mkdir -p ~/.claude/skills
cp -r frontier-tutor ~/.claude/skills/
```

### Standart Sohbet Arayüzleri (Gemini, ChatGPT, Claude web)
[`frontier-tutor/SKILL.md`](./frontier-tutor/SKILL.md) dosyasının içeriğini özel
talimat (system prompt) alanına veya sohbetin ilk mesajına yapıştır ve şöyle başla:

> *"Bana [konu] öğret."* (veya *"Bana [konu] konusunu lab-first modunda öğret."*)

---

## Oturum İçi Komutlar

* `"ilerleme"` / `"show progress"` — Beceri Haritasını (`Doğrulandı` damgasıyla) ve Güncellik Özetini göster
* `"mod: fast-track"` / `"mod: socratic"` / `"mod: lab-first"` — mod değiştir
* `"daha zor"` / `"daha kolay"` / `"daha hızlı"` — zorluk, tempo ve destek yoğunluğunu ayarla
* `"sadece söyle"` / `"just tell me"` — yalnızca bu tur için doğrudan cevap al
* `"kaynaklar"` / `"sources"` — oturumda otomatik doğrulanan tüm birincil kaynakları listele
* `"derin kaynak"` / `"deep dive sources"` — mevcut alt beceride derinlemesine birincil doküman/makale analizi çıkar *(rutin güncellik kontrolü zaten otomatik çalışır)*
* `"durumu kaydet"` / `"save state"` — `last_verified` tarihli taşınabilir YAML durum bloğu üret
* `"devam et:"` / `"resume from:"` — kaydedilen durumu yükle, gerekirse güncellik delta kontrolü yap ve kısa hatırlama sorusuyla devam et

---

## Klasör Yapısı

```text
frontier-tutor/
├── SKILL.md                           # Öz, tek başına da çalışabilen ana talimat dosyası
└── references/
    ├── research-protocol.md           # Alan yarı ömrü, kaynak hiyerarşisi, 80/20 filtresi
    └── pedagogy-and-modes.md          # Bilişsel bilim kuralları, mod döngüleri, durum şeması
```

---

## Atıf ve Lisans

Jane Street'in [`socratic-tutor`](https://github.com/janestreet/agent_skills)
çalışmasından türetilmiştir (MIT Lisansı, Copyright (c) 2026 Jane Street Group, LLC).
Tam lisans metni için [LICENSE.md](./LICENSE.md) dosyasına bakabilirsiniz.
