# Sena'ya 💌

Sena için hazırlanmış, zarftan çıkan bir af mektubu + sevimli sürpriz içeren tek dosyalık web sitesi.

**Canlı link:** https://uurpy.github.io/for-sena/

## Metinleri değiştirme
`index.html` içindeki `const CONTENT = { ... }` bloğunu düzenle:
- `name`: isim (sayfadaki tüm isimler otomatik güncellenir)
- `verses`: mektubun paragrafları (sırayla açılır)
- `dodgeLabels`: "Hayır" butonu kaçarken aldığı sıralı laflar
- `finalNoLabel`: kaçma bittiğinde butonun son hâli

Affedildikten sonraki tek satırlık sözü değiştirmek için `scene-yes` bölümündeki `.final-note` metnini düzenle.

## Güncellemeyi yayınlama
```bash
git add index.html README.md
git commit -m "Mektubu güncelle"
git push
```
GitHub Pages `main` dalındaki `index.html` dosyasını otomatik yayınlar (genellikle 1 dakika içinde).

## Notlar
- Mobil öncelikli tasarım; harici JS bağımlılığı yok.
- Yazı tipleri Google Fonts'tan gelir, erişilemezse yerel yedek fontlara düşer.
- `prefers-reduced-motion` açıksa animasyonlar ve "Hayır" butonunun kaçması kapanır.
