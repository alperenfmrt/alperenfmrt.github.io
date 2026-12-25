# Oyun sayfası ve ayarları

Oyunun ayarını değiştirmek için `config.json` dosyasını aç, kalem işaretine bas, sayıyı değiştir ve "Commit changes" de. Oyuncular yeni değeri oyunu sonraki açışında alır. Sayfanın yenilenmesi birkaç dakika sürebilir.

| Ayar | Anlamı | İzin verilen |
| --- | --- | --- |
| lifePrice | Bir canın altın fiyatı | 1 ile 1000 |
| levelCoins | Bölüm kazanınca verilen altın | 1 ile 500 |
| lifeRefillMinutes | Bir canın dolma süresi (dakika) | 1 ile 240 |
| levelsWithoutAds | Bu bölüme kadar kendiliğinden reklam çıkmaz | 0 ile 1000 |
| winsBetweenAds | İki reklam arasındaki kazanılan bölüm | 1 ile 100 |
| minutesBetweenAds | İki reklam arasındaki en az süre (dakika) | 1 ile 120 |

Sayıların dışında bir şeyi değiştirme. İzin verilen aralığın dışındaki sayıyı oyun dikkate almaz ve kendi değerini kullanır.
