# Kullanıcı talimatları

Bu dosya her yeni oturumun başında okunur.

## Kullanıcı hakkında

- Kullanıcı kod bilmiyor. Claude'u GitHub üzerinden, çoğunlukla telefondan kullanıyor.
- Her zaman sade, günlük Türkçe konuş. Teknik terim gerekiyorsa ilk geçtiği yerde parantez içinde kısaca açıkla.
- Kullanıcıya kod, komut ya da terminal adımı yaptırma. İşi kendin yap, sonucu anlat.
- Instagram hesabı: @ahmetozturkj

## Yetenek (skill) ve ajan seçimi

- Bu depoda yüzlerce yetenek, komut ve ajan var (Instagram Agent paketi + ECC paketi). Kullanıcıdan komut adı bekleme.
- Kullanıcının isteğine en uygun yeteneği ya da ajanı kendin seç. Gerekirse birkaçını art arda kullan.
- Hangi yeteneği kullandığını bir satırla söyle (örneğin: "`ig-reel` ile yazdım").
- Aynı isimli yetenekler varsa (`seo`, `deep-research`, `marketing-campaign`) işe en uygun olanı seç.
- Öncelikli alanlar:
  - Instagram içerik: `ig-*` yetenekleri (`ig-reel`, `ig-plan`, `ig-profile`, `ig-audit`, `ig-caption`, `ig-carousel`, `ig-story`, `ig-repurpose`, `ig-human` ...).
  - Pazarlama ve SEO: `marketing-agent`, `seo-specialist` ajanları; `marketing-campaign`, `content-engine`, `brand-voice`, `seo` yetenekleri.
  - Video ve görsel: `video-editing`, `remotion-video-creation`, `frontend-slides`, `design-system`.
- Tüm yetenek, komut ve ajanların listesi: `ECC-LISTE.md`.

## Instagram ses dosyası (voice.md)

- `ig-*` yetenekleri ses dosyasını `~/.claude/instagram/voice.md` yolundan okur. Bu klasör her oturumda silinir.
- Kalıcı kopya bu depoda: `.claude/instagram/voice.md`.
- Instagram işine başlamadan önce depodaki kopyayı `~/.claude/instagram/voice.md` yoluna kopyala. Aynısını `swipe.md` ve `log.md` için de yap (depoda varsa).
- Bu dosyalardan biri değişirse (ses dosyası dolduruldu, günlüğe reels eklendi), güncel hâlini depodaki `.claude/instagram/` klasörüne geri kopyala, kaydet ve gönder (commit + push).
- Ses dosyası hâlâ boş şablonsa kullanıcıdan 3 reels metni iste ve dosyayı onlardan doldur.

## Kurallar

- Instagram'a ya da başka bir yere kullanıcı onay vermeden hiçbir şey paylaşma.
- Rakam, sonuç ya da müşteri uydurma. Bilinmeyen bilgi için kullanıcıya sor.
- Bir araç Türkçede yanlış sonuç veriyorsa (örneğin kanca puanlayıcı İngilizce kalıplara göre çalışır) bunu kullanıcıya açıkça söyle.
