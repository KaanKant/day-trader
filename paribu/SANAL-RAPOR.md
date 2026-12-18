# Paribu sanal işlem

Son güncelleme: 2026-12-18 05:11 UTC (kapanmış günlük mum: 2026-12-17). Başlangıç: 2026-11-02.
**Sanal hesap. Gerçek emir verilmez.** Ücret %0.28 + kayma %0.05 her işlemde düşülür.

| Kural | Değer (USDT) | Başlangıçtan | Coinde olan pay | Bugünkü işlem |
|---|---|---|---|---|
| sma50_btc_vol | 200.00 | +0.0% | %0 | 0 |
| donchian_vol | 200.00 | +0.0% | %0 | 0 |
| al_tut | 131.59 | -34.2% | %100 | 0 |

### Vadeli (sanal, long + short)

Kaldıraç 1x, komisyon %0.05 + kayma %0.05, funding günlük %0.03 varsayımı (long öder, short alır). Fiyat: Paribu spot (vadeli fiyatına çok yakın).

| Hesap | Başlangıç | Değer (USDT) | Başlangıçtan | Long | Short | Tasfiye | Bugünkü işlem |
|---|---|---|---|---|---|---|---|
| sma50_btc_vol_1x | 2026-11-05 | 265.28 | +32.6% | - | BTC, ETH, SOL, XRP, DOGE, ADA, AVAX, LINK, TRX | - | 0 |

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

Kurallar: `sma50_btc_vol` = coin 50 günlük ortalamanın, BTC de kendi ortalamasının üstündeyse al; pay oynaklığa göre küçülür. `donchian_vol` = 20 günün zirvesini kırınca al, 10 günün dibini kırınca sat; pay oynaklığa göre. `al_tut` = karşılaştırma için baştan sona elde tut. Ayrıntı: PORTFOY-RAPORU.md.
