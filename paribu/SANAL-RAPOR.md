# Paribu sanal işlem

Son güncelleme: 2027-01-02 05:59 UTC (kapanmış günlük mum: 2027-01-01). Başlangıç: 2026-11-02.
**Sanal hesap. Gerçek emir verilmez.** Ücret %0.28 + kayma %0.05 her işlemde düşülür.

| Kural | Değer (USDT) | Başlangıçtan | Coinde olan pay | Bugünkü işlem |
|---|---|---|---|---|
| sma50_btc_vol | 200.00 | +0.0% | %0 | 0 |
| donchian_vol | 199.57 | -0.2% | %11 | 0 |
| al_tut | 129.05 | -35.5% | %100 | 0 |

### Vadeli (sanal, long + short)

Kaldıraç 1x, komisyon %0.05 + kayma %0.05, funding günlük %0.03 varsayımı (long öder, short alır). Fiyat: Paribu spot (vadeli fiyatına çok yakın).

| Hesap | Başlangıç | Değer (USDT) | Başlangıçtan | Long | Short | Tasfiye | Bugünkü işlem |
|---|---|---|---|---|---|---|---|
| sma50_btc_vol_1x | 2026-11-05 | 267.72 | +33.9% | - | BTC, ETH, SOL, XRP, DOGE, ADA, AVAX, LINK, TRX | - | 1 |

| Hesap | Coin | İşlem | Fiyat | Büyüklük (USDT) | Ücret | Binance vadeli emri (canlıda gidecek) |
|---|---|---|---|---|---|---|
| sma50_btc_vol_1x | ETH | short | 1527.41 | 28.75 | 0.03 | `{"symbol":"ETHUSDT","side":"SELL","type":"MARKET","quantity":"0.018825","reduceOnly":false}` |

## Bugünkü işlemler

Bugün işlem yok.

## Pozisyonlar

| Kural | BTC | ETH | SOL | XRP | DOGE | ADA | AVAX | LINK | TRX |
|---|---|---|---|---|---|---|---|---|---|
| sma50_btc_vol | - | - | - | - | - | - | - | - | - |
| donchian_vol | - | - | - | - | - | - | - | - | %100 |
| al_tut | %100 | %100 | %100 | %100 | %100 | %100 | %100 | %100 | %100 |

## Son 30 gün (USDT)

| Gün | sma50_btc_vol | donchian_vol | al_tut |
|---|---|---|---|
| 2027-01-01 | 200 | 200 | 129 |
| 2026-12-31 | 200 | 200 | 135 |
| 2026-12-30 | 200 | 200 | 138 |
| 2026-12-29 | 200 | 200 | 134 |
| 2026-12-28 | 200 | 200 | 135 |
| 2026-12-27 | 200 | 200 | 135 |
| 2026-12-26 | 200 | 200 | 137 |
| 2026-12-25 | 200 | 200 | 137 |
| 2026-12-24 | 200 | 200 | 140 |
| 2026-12-23 | 200 | 200 | 137 |
| 2026-12-22 | 200 | 200 | 135 |
| 2026-12-21 | 200 | 200 | 131 |
| 2026-12-20 | 200 | 200 | 135 |
| 2026-12-19 | 200 | 200 | 137 |
| 2026-12-18 | 200 | 200 | 138 |
| 2026-12-17 | 200 | 200 | 132 |
| 2026-12-16 | 200 | 200 | 130 |
| 2026-12-15 | 200 | 200 | 128 |
| 2026-12-14 | 200 | 200 | 130 |
| 2026-12-13 | 200 | 200 | 132 |
| 2026-12-12 | 200 | 200 | 133 |
| 2026-12-11 | 200 | 200 | 133 |
| 2026-12-10 | 200 | 200 | 129 |
| 2026-12-09 | 200 | 200 | 135 |
| 2026-12-08 | 200 | 200 | 134 |
| 2026-12-07 | 200 | 200 | 134 |
| 2026-12-06 | 200 | 200 | 135 |
| 2026-12-05 | 200 | 200 | 128 |
| 2026-12-04 | 200 | 200 | 129 |
| 2026-12-03 | 200 | 200 | 149 |

Kurallar: `sma50_btc_vol` = coin 50 günlük ortalamanın, BTC de kendi ortalamasının üstündeyse al; pay oynaklığa göre küçülür. `donchian_vol` = 20 günün zirvesini kırınca al, 10 günün dibini kırınca sat; pay oynaklığa göre. `al_tut` = karşılaştırma için baştan sona elde tut. Ayrıntı: PORTFOY-RAPORU.md.
