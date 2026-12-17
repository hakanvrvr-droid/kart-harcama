# Kart Harcamalarım

Telefona kurulan (PWA) harcama takip uygulaması. Dosyalar: index.html, manifest.webmanifest, sw.js, 3 ikon.

## Yayınlama (GitHub Pages)
1. GitHub'da `kart-harcama` adında bir depo aç, bu dosyaların hepsini köke yükle.
2. Settings > Pages > Branch: main / root > Save.
3. Telefonda `https://KULLANICI.github.io/kart-harcama/` adresini aç. iPhone: Safari > Paylaş > Ana Ekrana Ekle. Android: Chrome > Uygulamayı yükle.

## Veriyi saklama (özel depo)
1. Ayrı bir ÖZEL depo aç (örn. `harcama-veri`). Kodu açık, veriyi özel tut.
2. GitHub > Settings > Developer settings > Fine-grained tokens: sadece `harcama-veri` deposu, Contents: Read and write.
3. Uygulama > Ayarlar: kullanıcı adı, `harcama-veri`, main, `veri/harcamalar.json`, token > Kaydet ve test et.
Değişiklikler birkaç saniye içinde otomatik GitHub'a gider.
