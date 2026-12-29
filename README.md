# Elektronika satışı və iadə təhlili

2025-2026-cı illər üçün yaradılmış 5 000 sintetik elektronika əməliyyatının SQL (Oracle / PostgreSQL), Python və Excel ilə analizi. Məlumatlar real müştərilərə aid deyil, [`data/elektronika_satis_data.csv`](data/elektronika_satis_data.csv) (UTF-8-SIG) və [`data/elektronika_satis_data.xlsx`](data/elektronika_satis_data.xlsx) fayllarındadır (14 sütun, 6 filial, 4 kateqoriya).

İşlədilən alətlər: Python (`pandas`, `numpy`, `openpyxl`, `matplotlib`, `seaborn`), Excel, Oracle SQL və PostgreSQL.

## Əsas rəqəmlər

Xalis gəlir satılmış məbləğdən qaytarılanların çıxılması ilə hesablanıb. Xalis mənfəət isə sadəcə xalis gəlir minus satılmış malların maya dəyəridir (vergi, maaş, logistika, təmir xərci yoxdur).

- 5 000 əməliyyatdan 4 146-sı satılıb (82,92%), 854-ü qaytarılıb (17,08%).
- Ümumi satış: 6 537 804,95 AZN. İadə məbləği: 1 230 411,20 AZN. Xalis gəlir: 5 307 393,75 AZN.
- Satılmış malların maya dəyəri: 5 128 482,47 AZN. Şərti mənfəət: 178 911,28 AZN.
- Daxili kreditdə iadə 23,21%, taksit kartında 16,08%, nağdda 11,65% olub. Daxili kredit iadələrinin 146-sı (35,18%) "Kredit təsdiqlənmədi" səbəbindəndir.
- Faizcə ən yüksək filial Lənkərandır (19,36%, 470-dən 91-i), sonra Gəncə (15,61%, 820-dən 128-i). Məbləğcə isə ən böyük itki Bakı - 28 May filialındadır (338 804,33 AZN).
- Zavod qüsuru üzrə 322 iadə və 396 147,01 AZN itki var. İlk üç səbəb (zavod qüsuru, fikrini dəyişmə, kredit təsdiqlənməməsi) ümumi zərərin 73,28%-ni verir.
- Noutbuklarda satış 2 610 038,38 AZN, iadə 480 016,18 AZN (18,39%). Smartfonlarda 2 421 012,37 / 455 853,59 AZN (18,83%). Məişət texnikasında 19,28%. Aksesuarlarda nisbət 25,86% çıxıb, amma məbləğ balacadır (61 918,90 AZN satış, 16 012,38 AZN iadə). Zavod qüsuru ilə qayıdanlarda adapter 66 dəfə düşüb.

## Qrafiklər

![Filial Analizi](images/1_filial_iade_faizi.png)
![İadə Səbəbləri](images/2_iade_sebebleri.png)
![Kateqoriya Müqayisəsi](images/3_kateqoriya_muqayisesi.png)
![Aylıq Dinamika](images/4_ayliq_dinamika.png)

## Fayllar və yenidən yaratmaq

Excel hesabatı [`reports/Rehberlik_Uchun_Analitik_Hesabat.xlsx`](reports/Rehberlik_Uchun_Analitik_Hesabat.xlsx), SQL sorğuları [`sql/analitik_sorgular.sql`](sql/analitik_sorgular.sql) faylındadır (`elektronika_satis_data` cədvəl adını gözləyir).

```bash
python scripts/generate_data.py
python scripts/create_excel_report.py
python scripts/generate_charts.py
```

Qeyd: generatorda daxili kredit riski və aksesuar qüsuru ehtimalı qəsdən yuxarı qoyulub, ona görə bu rəqəmləri real bazar nəticəsi kimi oxumaq düzgün deyil. Ayrı-ayrı filial göstəricilərinin niyə fərqləndiyini real prosesdə yoxlamaq üçün əlavə log/partiya datası lazım olardı.
