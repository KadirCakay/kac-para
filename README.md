# Kaç para?

Türkiye'deki eski ve yeni fiyatları tahmin ettiğin bir tarayıcı oyunu. Bıyıklı bakkal etiketi düşürmüş, kaç paraydı diye soruyor.

## Modlar

- **Günlük:** Herkese aynı etiket, beş tahmin hakkı. Gerçek fiyata yüzde 5 yaklaşan bilmiş sayılır.
- **Serbest:** Üst üste kaç etiket bilebilirsin?
- **Düello:** Aynı kodu yazan herkese aynı 5 etiket çıkar. İlk tahminde bilen 100 puan alır, her yanlış 20 puan düşürür.
- **Hangisi?:** 2, 3 ya da 4 karttan en pahalısını seç. Seri uzadıkça fiyatlar birbirine yaklaşır.

## Çalıştırma

Kurulum yok. `index.html` dosyasını tarayıcıda aç. Yazı tipleri Google Fonts'tan gelir, internet yoksa sistem yazı tipi kullanılır.

## Kod nerede?

Her şey `index.html` içinde, bağımlılık yok.

| Ne | Nerede |
|---|---|
| Kaynaklar | `S` |
| Ürün türleri ve varsayılan açıklamalar | `U` |
| Etiketler | `D` dizisi, `E(...)` ve `Y(...)` çağrıları |
| Ürün çizimleri (SVG) | `P` |
| Sesler (Web Audio) | `SES` |
| Asgari ücret tablosu | `W` |

Bir etiketin biçimi: `[tür, yıl, ay (0 = tüm yıl), fiyat, kaynak, ad, açıklama, çizim]`

### Yeni etiket eklemek

1. Kaynağı `S` içine ekle.
2. Etiketi `yeniler` fonksiyonunun **sonuna** ekle, örneğin:

```js
Y('market', 'bim', 'BİM aktüel', [['1 kg elma', 2026, 10, 49, 'elma']]);
```

Listenin uzunluğu değişince günlük sıra ve düello kodlarının getirdiği etiketler de değişir.

## Fiyatlar hakkında

Fiyatlar haber arşivlerinden, blog derlemelerinden ve açık veri setlerinden toplandı. Her sorunun sonunda kaynağı görünür. Ekmek, simit ve benzin gibi fiyatlar şehre ve güne göre değişebilir. Resmî veri olarak kullanma.

Big Mac fiyatları ve dolar kurları: [The Economist Big Mac verisi](https://github.com/TheEconomist/big-mac-data).

Marka adları sahiplerine aittir. Oyunun bu markalarla bir bağı yoktur.
