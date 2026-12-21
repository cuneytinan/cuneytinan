# Merhaba, ben Cüneyt 👋

[English version](https://github.com/cuneytinan/cuneytinan/blob/main/README.md)

Programları küçültür ve/veya hızlandırırım.

İki takıntım var: Kolmogorov karmaşıklığı ve Shannon entropisi. Aynı işi yapan en kısa program hangisi? Bu veri aslında kaç bit? Bu bir eksen: boyut. Öbürü hız ve bellek: en az işlemci döngüsü, en az RAM, dallanma yerine bit işlemleri, boşa bellek ayırmamak. İkisi çoğu zaman birbirini çekiştirir; dengeyi bulmak işin en keyifli yanı.

İşlemciyi, RAM'i ve diski kafamda çözebiliyorum. GPU ise başka bir boyut; orada dostlarım Claude ve Gemini bana yol gösteriyor 😄

Gebze Teknik Üniversitesi'nde Moleküler Biyoloji ve Genetik okudum. Son zamanlarda bütün bunları genomlara uyguluyorum.

## ♟️ [FideLite](https://github.com/cuneytinan/FideLite): satranç, satranç kalarak ne kadar küçülebilir?

Kolmogorov karmaşıklığına bir simülasyonda sonuna kadar meydan okuma. Tek kural atlanmadan, FIDE'ye sadık kalarak, elimin yettiği her dilde.

| | Boyut | |
|---|---|---|
| **[FideLite](https://github.com/cuneytinan/FideLite)** | **1.527 bayt** | JavaScript, tam FIDE hakemi |
| **[chessinbytes](https://github.com/cuneytinan/chessinbytes)** | **911 bayt** | HTML, tıkla ve oyna |
| **[FullChess-512](https://github.com/cuneytinan/FullChess-512)** | **434 bayt** | x86 assembly, işletim sistemi olmadan açılır |
| **[Rust-Chess](https://github.com/cuneytinan/Rust-Chess)** | **1.797 bayt** | Rust |

Onlarca varyantı var. **[fidelite.art](https://www.fidelite.art/tr)** hepsinin çatısı, ama bundan fazlası: kuralları [madde madde](https://www.fidelite.art/tr#rules) didik didik edip her birinin bir satranç programı için ne anlama geldiğini gösteriyor, [her platformda olması gerekenleri](https://www.fidelite.art/tr#wishlist) sıralıyor. Satranç oynamaktan çok, dünyasını anlamak benim için bir tutku.

## ⚖️ [Mateless](https://github.com/cuneytinan/Mateless): en uç duruma kadar en adil sonuç

Platformlar ve hakem uygulamaları bazı kuralları atlıyor, bazılarında kestirmeden gidiyor. Mateless hepsini yeniden inceliyor, en nadir uç durumlara kadar iniyor ve kazanmayı, kaybetmeyi, beraberliği en adil şekilde belirliyor.

İddiam şu: 23 dilde, var olan en modern ve en yüksek doğruluklu hakem algoritması. Veriler depoda, sınamaya açık.

Satranç programlamanın en hızlı yöntemi olan bitboard ile, yani bit düzeyinde çalışıyor ve işlemcinin sınırına dayanıyor. Mutlak sınır olduğunu iddia edemem, ama çok yakın olduğu kesin. Daha da hızlandırmanın yolunu biliyorsanız bana yazın.

## 🧬 [VisionC](https://github.com/cuneytinan/VisionC): tek C dosyasında genom sıkıştırma

Bağımlılık yok, kayan nokta yok. Altı seviyesi var ve her biri hız, oran ve bellekte en iyiler arasında. Üstüne eklediğim küçük bir sinir ağıyla insan genomunun tamamını **[522.075.864 bayta](https://github.com/cuneytinan/VisionC/tree/HEAD/rekor)** sığdırıyor. Bütün ölçümler depoda.

## 🦀 Katkı verdiklerim

- **Rust derleyicisi**: birleşmiş beş performans PR'ı: [#166978](https://github.com/rust-lang/rust/pull/166978), [#167029](https://github.com/rust-lang/rust/pull/167029), [#167242](https://github.com/rust-lang/rust/pull/167242), [#167313](https://github.com/rust-lang/rust/pull/167313), [#167470](https://github.com/rust-lang/rust/pull/167470)
- **[chasolver](https://github.com/miguel-ambrona/chasolver)**: birleşmiş üç düzeltme

## Buraya nasıl geldim

12 yaşında Counter-Strike 1.6'ya harita yapıyordum. Bir haritayı derlemek saatler sürüyordu, hata verdiğinde de ekranda nedenini söyleyen hiçbir şey yoktu. Hata ayıklamayı orada öğrendim. Yıllar sonra satrançla kod golfü, Kolmogorov karmaşıklığı dersim oldu: bir algoritmayı, hâlâ aynı işi yaparken ne kadar sadeleştirebilirsin? Aynı soru derleyicilerde de genomlarda da işe yaradı.

## Şimdi

2025 mezunuyum. Biyoinformatik ya da performans mühendisliği alanında junior bir pozisyon arıyorum; en çok da biyolojiyle dil modellerinin buluştuğu yerde.

[LinkedIn](https://www.linkedin.com/in/cuneytinan)
