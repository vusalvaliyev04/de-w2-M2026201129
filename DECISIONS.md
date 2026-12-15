# DECISIONS.md — Qərar jurnalı (ID 2026201129)

| # | Problem (sayı) | Qərar | Rədd edilən alternativ | Səbəb |
|---|---|---|---|---|
| 1 | `amount = "N/A"` (176 sətir) | Sətri silmək | Median (~33) ilə doldurmaq | Gəlir hesabatında uydurma məbləğ olardı; 176 sətir datanın ~0.3%-dir |
| 2 | Mənfi məbləğ (285 sətir) | Silmək | `abs()` ilə müsbətə çevirmək | Qaytarma olduğunu göstərən status yoxdur; işarəni təxmin etmək olmaz |
| 3 | `amount > 1200` (161 sətir, ~×500) | Silmək | Saxlamaq / 500-ə bölmək | Normal məbləğlər ≤ 991.34, sonrakı dəyər 1420 (log-miqyasda ~4.7σ); 161 sətir gəliri təhrif edir. 500-ə bölmək fərziyyədir |
| 4 | Müştərisi olmayan sifariş (842 sətir) | Ayrı fayla (`orphan_orders_<ID>.csv`) çıxarmaq, analitikadan kənarlaşdırmaq | Şəhəri "Naməlum" kimi saxlamaq | Tapşırıq şəhər üzrə gəlir istəyir; şəhərsiz sətir pivotda süni sətir yaradır, amma silinmir — ayrıca saxlanır |
| 5 | Müştəri dublikatları (14 sətir) | Birləşdirmədən ƏVVƏL silmək | Birləşdirmədən sonra silmək | Dublikatla birləşdirmə 375 sifariş sətrini ikiqat edir; `validate="many_to_one"` xəta verir |
| 6 | 2027 tarixi (134 sətir) | Silmək | Ili 2026-ya düzəltmək | Düzgün tarixi bilmirik; düzəliş təxmin olardı |
