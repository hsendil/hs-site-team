# Plan: kod tarama uyarıları (2026-12-27)

Kaynak: SCRUM-102, CodeQL uyarıları 1 ile 7. Durum: uygulandı.

## Değişen dosyalar
- .github/workflows/chain2-deploy-triage.yml (değişir)
- .github/workflows/chain10-reel-medya.yml (değişir)
- scripts/kaynak-tarayici.mjs (değişir)
- scripts/x-generate.mjs (değişir)
- scripts/linkedin-generate.mjs (değişir)

## İş sırası
1. Uyarı 1 ve 2: iki iş akışına `permissions: contents: read`. Yazma gereken yerde ayrı secret zaten kullanılıyor.
2. Uyarı 4 ve 7: `temizle` etiketleri değişmeyene kadar siler, varlıkları tek geçişli eşlemeyle iki katman çözer.
3. Uyarı 5 ve 6: script ve style kapanış etiketi boşluk ve öznitelikle de tanınır.
4. Uyarı 3: x-post.mjs HMAC-SHA1, X OAuth 1.0a imzasıdır; parola özeti değildir. Kod değişmez.

## Riskler
- Haber başlığının bozulması. Eski ve yeni `temizle` örnek başlıklarla kıyaslanır.
- Yetki daralınca zincirin durması. Chain 10 site deposuna SITE_REPO_TOKEN ile yazar, GITHUB_TOKEN kullanmaz.

## Kanıt
- `node --test scripts/yazim-denetim.test.mjs` 13/13, `node scripts/yazim-denetim.mjs` çıkış 0.
- Eski ve yeni çıktının kıyası PR gövdesinde.
- PR'daki CodeQL koşusu.

## Sapma kaydı
- Yok.
