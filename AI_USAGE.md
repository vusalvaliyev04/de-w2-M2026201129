# AI_USAGE.md

Bu tapşırıqda Claude (Anthropic) süni intellekt köməkçisindən istifadə etdim.

Əvvəlcə tapşırığı səhv ID ilə hazırlamışdım. Düzgün ID (2026201129) ilə Claude-un köməyi ilə yenidən qurdum:
* Claude `gen_w2.py`, `clean_pandas.py`, `clean_polars.py`-ni yeni ID üçün uyğunlaşdırdı və `REPORT.md`, `DECISIONS.md` üçün qaralama hazırladı; outlier həddi yeni dataya görə yenidən müəyyən edildi (1200).

Özüm etdiklərim:
* Skriptləri (`gen_w2.py`, `clean_pandas.py`, `clean_polars.py`) öz kompüterimdə işlətdim və nəticələrin hesabatdakı rəqəmlərlə uyğun olduğunu yoxladım.
* `explore.ipynb`-ni öz kompüterimdə işlətdim, bütün ekran görüntülərini (istifadəçi adı, tarix, ID ilə) özüm çəkdim.
* Polars/pandas vaxt nəticələrini öz maşınımdakı işləmədən `REPORT.md`-yə yazdım.
* GitHub repo-nu özüm yaratdım və commit-ləri özüm etdim.

Kodun hər sətrini və hər qərarın səbəbini izah edə bilirəm.