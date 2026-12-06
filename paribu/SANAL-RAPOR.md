# Paribu sanal işlem

Son güncelleme: 2026-12-06 07:24 UTC (kapanmış günlük mum: 2026-12-05). Başlangıç: 2026-11-02.
**Sanal hesap. Gerçek emir verilmez.** Ücret %0.28 + kayma %0.05 her işlemde düşülür.

| Kural | Değer (USDT) | Başlangıçtan | Coinde olan pay | Bugünkü işlem |
|---|---|---|---|---|
| sma50_btc_vol | 200.00 | +0.0% | %0 | 0 |
| donchian_vol | 200.00 | +0.0% | %0 | 0 |
| al_tut | 127.60 | -36.2% | %100 | 0 |

### Vadeli (sanal, long + short)

Kaldıraç 1x, komisyon %0.05 + kayma %0.05, funding günlük %0.03 varsayımı (long öder, short alır). Fiyat: Paribu spot (vadeli fiyatına çok yakın).

| Hesap | Başlangıç | Değer (USDT) | Başlangıçtan | Long | Short | Tasfiye | Bugünkü işlem |
|---|---|---|---|---|---|---|---|
| sma50_btc_vol_1x | 2026-11-05 | 269.23 | +34.6% | - | BTC, ETH, SOL, XRP, DOGE, ADA, AVAX, LINK, TRX | - | 1 |

| Hesap | Coin | İşlem | Fiyat | Büyüklük (USDT) | Ücret | Binance vadeli emri (canlıda gidecek) |
|---|---|---|---|---|---|---|
| sma50_btc_vol_1x | XRP | short | 0.7418 | 10.69 | 0.01 | `{"symbol":"XRPUSDT","side":"SELL","type":"MARKET","quantity":"14.406182","reduceOnly":false}` |

## Bugünkü işlemler

Bugün işlem yok.

## Pozisyonlar

| Kural | BTC | ETH | SOL | XRP | DOGE | ADA | AVAX | LINK | TRX |
|---|---|---|---|---|---|---|---|---|---|
| sma50_btc_vol | - | - | - | - | - | - | - | - | - |
| donchian_vol | - | - | - | - | - | - | - | - | - |
| al_tut | %100 | %100 | %100 | %100 | %100 | %100 | %100 | %100 | %100 |

## Son 30 gün (USDT)

| Gün | sma50_btc_vol | donchian_vol | al_tut |
|---|---|---|---|
| 2026-12-05 | 200 | 200 | 128 |
| 2026-12-04 | 200 | 200 | 129 |
| 2026-12-03 | 200 | 200 | 149 |
| 2026-12-01 | 200 | 200 | 156 |
| 2026-11-30 | 200 | 200 | 159 |
| 2026-11-29 | 200 | 200 | 157 |
| 2026-11-28 | 200 | 200 | 156 |
| 2026-11-27 | 200 | 200 | 157 |
| 2026-11-26 | 200 | 200 | 163 |
| 2026-11-25 | 200 | 200 | 158 |
| 2026-11-24 | 200 | 200 | 154 |
| 2026-11-23 | 200 | 200 | 158 |
| 2026-11-22 | 200 | 200 | 158 |
| 2026-11-21 | 200 | 200 | 153 |
| 2026-11-20 | 200 | 200 | 151 |
| 2026-11-19 | 200 | 200 | 161 |
| 2026-11-18 | 200 | 200 | 165 |
| 2026-11-17 | 200 | 200 | 166 |
| 2026-11-16 | 200 | 200 | 164 |
| 2026-11-15 | 200 | 200 | 163 |
| 2026-11-14 | 200 | 200 | 162 |
| 2026-11-13 | 200 | 200 | 173 |
| 2026-11-12 | 200 | 200 | 177 |
| 2026-11-11 | 200 | 200 | 184 |
| 2026-11-10 | 200 | 200 | 185 |
| 2026-11-09 | 200 | 200 | 189 |
| 2026-11-08 | 200 | 200 | 186 |
| 2026-11-07 | 200 | 200 | 193 |
| 2026-11-06 | 200 | 200 | 194 |
| 2026-11-05 | 200 | 200 | 194 |

Kurallar: `sma50_btc_vol` = coin 50 günlük ortalamanın, BTC de kendi ortalamasının üstündeyse al; pay oynaklığa göre küçülür. `donchian_vol` = 20 günün zirvesini kırınca al, 10 günün dibini kırınca sat; pay oynaklığa göre. `al_tut` = karşılaştırma için baştan sona elde tut. Ayrıntı: PORTFOY-RAPORU.md.
