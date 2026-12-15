# REPORT.md — Həftə 2 (ID 2026201129)

## Sətir sayları
- orders: başlanğıc **61 474** → son **59 531** (1 943 sətir atıldı)
- customers: başlanğıc **2 143** → son **2 129**

## Atılan sətir qrupları (cleaning_log.csv)
| Addım | Atılan | Səbəb |
|---|---|---|
| Sifariş dublikatları | 345 | bütün sütunlar eyni |
| amount = N/A | 176 | tamlıq — gəlir hesablanmır |
| Mənfi məbləğ | 285 | düzgünlük |
| 2027 tarixi | 134 | vaxtında olma — gələcək tarix |
| Outlier (>1200) | 161 | dəqiqlik — ×500 səhv |
| Müştərisi yoxdur | 842 | referensial bütövlük (ayrı faylda saxlanır) |
| Müştəri dublikatları | 14 | unikallıq |

## Altı keyfiyyət ölçüsü
- **Tamlıq:** 176 `N/A` məbləğ; 86 boş email (email analitikada istifadə olunmur → saxlanıldı)
- **Unikallıq:** 345 sifariş + 14 müştəri dublikatı
- **Düzgünlük:** 285 mənfi məbləğ; 842 sifarişin customer_id-si (2130–2159) müştəri cədvəlində yoxdur
- **Ardıcıllıq:** şəhər 11 yazılışda (BAKU, baki, " Bakı ", GANJA…) → 4 şəhər; status `Completed`/`completed`; telefon 3 formatda
- **Vaxtında olma:** 134 sifariş `15.03.2027` tarixli
- **Dəqiqlik:** 161 məbləğ > 1200 (normal maksimum 991.34)

## Outlier qərarı
Normal məbləğlər ≤ 991.34, növbəti dəyər 1420.00, ondan sonra 1835.00 — hədd 1200 seçildi. 1420 əslində ×500 səhvidir (2.84 × 500): məbləğlərin loqarifmi təxminən normal paylanır (orta ≈ 3.5, σ ≈ 0.8), 1420 isə bu paylanmada ~4.7σ kənardadır — 60 mindən çox sətirdə təsadüfən belə dəyərin çıxma ehtimalı çox aşağıdır. Bu dəyərlər real böyük alış deyil, daxiletmə səhvidir: silindi. Məhdudiyyət: çox kiçik məbləğdən (məs. 1.4) yaranan ×500 səhv ~700 olar və normal aralığa düşə bilər — belələrini hədd ilə ayırmaq mümkün deyil.

## Analitika (yalnız completed, 29 802 sifariş)
- Ümumi gəlir: **1 369 049.77**
- Ən çox gəlirli ay: **sentyabr (9)** — 119 287.33
- Ən çox gəlirli şəhər: **Sumqayıt** — 356 789.78
- Ən yüksək şəhər×ay xanası: **Sumqayıt, sentyabr** — 33 177.01
- 1-ci və 2-ci sifariş arası median: **9 gün** (2 129 müştəri)

## Maraqlı sual: müştəri dublikatı
Dublikatları silmədən birləşdirsək, 375 sifariş sətri ikiqat olur (bunların 194-ü completed) və gəlir **9 028.67** artıq çıxır.

## pandas və Polars
- Eyni təmizləmə + 4(a) pivot Polars lazy API ilə yazıldı (`clean_polars.py`); `assert_frame_equal` ilə yoxlandı — pivotlar **eynidir**.
- İcra müddəti (3 ölçmənin ortası): **pandas 0.239 s**, **Polars 0.070 s** → Polars **~3.4 dəfə** sürətli. Ayrı-ayrı ölçmələr: pandas [0.234, 0.253, 0.231], Polars [0.123, 0.056, 0.031]. Polars-ın ilk ölçməsi sonrakılardan xeyli yavaş oldu (ehtimalla ilk oxunuşun başlanğıc xərci); ilk ölçməni çıxsaq, Polars təxminən 0.04 s olur və fərq daha böyükdür.
- Qeyd: pandas ölçməsinə skriptin hamısı (4(b), 4(c) və jurnal yazılması) daxildir, Polars-a isə yalnız təmizləmə + 4(a). Ona görə real fərq bir qədər az ola bilər.
- `explain(optimized=True)` göstərdi ki, Polars `amount != "N/A"` filtrini birbaşa CSV oxunarkən tətbiq edir (predicate pushdown), qalan filtrləri isə bir `FILTER` addımında birləşdirir. Ekran görüntüsü: `screenshots/04.png`.

## Məsləhətlərdən öyrəndiklərim
- `df.sample(15, random_state=1)` — `head()`-də görünməyən problemlər (N/A, mənfi və çox böyük məbləğlər) faylın ortasından çıxan təsadüfi sətirlərdə görünür.
- `lf.explain(optimized=True)` — Polars-ın filtrləri oxuma mərhələsinə köçürdüyünü və birləşdirdiyini göstərir; sürət fərqinin bir səbəbi budur.