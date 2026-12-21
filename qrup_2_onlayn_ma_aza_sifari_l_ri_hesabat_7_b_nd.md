# Onlayn Mağaza Sifarişləri: Gəlir və Çatdırılma Keyfiyyətinin Təhlili

**Müəssisə:** Qarabağ Universiteti · Biznes və İqtisadiyyat Fakültəsi  
**Fənn:** Rəqəmsal Texnologiyalar və Proqramlaşdırma · Payız 2026  
**Qrup:** Qrup 2  
**Verilən mənbəyi:** `qrup2_sifarisler.csv` (orijinal fayl dəyişdirilmədən saxlanılmışdır)

---

## 1. Layihənin Məqsədi və Əsas Sual
Bu layihənin məqsədi elektronika aksesuarları satan və 5 şəhərə çatdırılma edən kiçik onlayn mağazanın sifariş tarixçəsini təhlil edərək gəlir və çatdırılma keyfiyyəti üzrə hesabat hazırlamaqdır.  
**Əsas tədqiqat sualı:** *Hansı şəhər ən çox gəlir gətirir, çatdırılma harada gecikir və çatdırılma müddəti məsafədən nə qədər asılıdır?*

---

## 2. Verilənlərin İdxalı, Yoxlanması və Təmizlənməsi
Orijinal `qrup2_sifarisler.csv` faylı `pandas` ilə oxunaraq `shape`, `dtypes`, `isna().sum()`, `duplicated().sum()`, `describe()` və `status.unique()` metodları ilə yoxlanılmışdır. Aşkar edilən xətalar və qəbul edilən qərarlar:
- **Təkrar sətirlər:** Təkrarlanan sifariş qeydləri silinmişdir. *(Buraya notebook-dan `f-string` ilə silinən sətir sayını əlavə edin: məs., `f"{tekrar_say} təkrar sətir silindi"`)*
- **Status yazılışı:** `status` sütunundakı böyük/kiçik hərf fərqləri və artıq boşluqlar (`.str.strip().str.title()`) standartlaşdırılmışdır (*Çatdırıldı, Ləğv edildi, Qaytarıldı*).
- **Boş və mənfi çatdırılma müddəti (`catdirilma_gun`):** Məntiqsiz (mənfi) və boş dəyərlər təhlilə mənfi təsir etməməsi üçün təmizlənmiş / uyğun qaydada çıxarılmışdır.
- **Sıfır qiymət (`qiymet == 0`):** Real satış dəyəri olmayan `0 AZN` qiymətli sətirlər təmiz məlumat dəstindən çıxarılmışdır.

*Təmizlənmiş məlumat dəsti ayrıca faylda saxlanılmış və Excel hesabatının «Təmiz məlumat» vərəqinə köçürülmüşdür.*

---

## 3. Təhlilin Əsas Nəticələri
- **Şəhər üzrə gəlir:** `gelir = say * qiymet` düsturu ilə yalnız **“Çatdırıldı”** statuslu sifarişlər hesablanmışdır.  
  *(Notebook-dan f-string ilə doldurun: `f"Ən çox gəlir gətirən şəhər: {top_seher} ({top_gelir:.2f} AZN)"`)*
- **Status bölgüsü:** Ümumi sifarişlərdə *Çatdırıldı*, *Ləğv edildi* və *Qaytarıldı* payları hesablanmışdır.  
  *(Notebook-dan: ləğv + qaytarma faizini buraya yazın)*
- **Çatdırılma sinifləri (`catdirilma_sinfi`):** $\le 2$ gün **“Sürətli”**, $\le 4$ gün **“Normal”**, daha çox isə **“Gecikmiş”** kimi təsnif edilmişdir.
- **Şəhər üzrə gecikmə (`for` dövrü):** Hər bir şəhər üçün orta çatdırılma müddəti və gecikmiş sifariş sayı müəyyən olunmuşdur.  
  *(Notebook-dan: ən çox gecikmənin olduğu şəhəri və orta günü qeyd edin)*
- **Ən çox qaytarılan məhsul:** `status == "Qaytarıldı"` filtri ilə ən çox qaytarılan məhsul müəyyənləşdirilmişdir.  
  *(Notebook-dan: məhsulun adını və qaytarılma sayını qeyd edin)*

---

## 4. Qrafiklərdən Çıxarılan Nəticələr
1. **Şəhər üzrə gəlir (Sütun / Bar qrafiki):** *[Buraya qrafikə uyğun 1 cümləlik nəticə yazın: hansı şəhər liderdir və fərq nə qədərdir.]*
2. **Şəhər üzrə çatdırılma müddəti (Qutu / Boxplot qrafiki):** *[Buraya 1 cümləlik nəticə yazın: hansı şəhərdə median müddət daha yüksəkdir və kənar dəyərlər varmı.]*
3. **Məsafə və müddət əlaqəsi (Səpələnmə / Scatter qrafiki):** *[Buraya 1 cümləlik nəticə yazın: məsafə artdıqca çatdırılma müddətinin artma tendensiyasını qeyd edin.]*

---

## 5. Proqnoz Modeli (Xətti Reqressiya)
- **Hədəf dəyişən:** `catdirilma_gun`
- **Xüsusiyyətlər:** `mesafe_km`, `say`
- **Bölgü:** `train_test_split` (test: 25%, `random_state=42`)
- **Qiymətləndirmə:** Modelin **MAE** və **$R^2$** göstəriciləri baza modeli (təlim dəstinin orta dəyəri) ilə müqayisə edilmişdir.  
  *(Notebook-dan: `MAE_model`, `MAE_baza`, `R2` qiymətlərini f-string ilə köçürün)*
- **Məsafənin təsiri:** Model əmsalına əsasən, **100 km əlavə məsafə** çatdırılma müddətinə orta hesabla `100 * coef_mesafe` gün əlavə edir.

---

## 6. Məhdudiyyətlər və Düşündürücü Suallara Cavablar
- **Gecikmənin digər səbəbləri:** Məsafə çatdırılma müddətini qismən izah etsə də, gecikməyə yol və hava şəraiti, kuryer sıxlığı, anbarda qablaşdırma vaxtı, sifarişin verildiyi gün (həftəsonu/bayram) və şəhərdaxili tıxac kimi amillər də təsir edə bilər.
- **Modelin etibarlılıq aralığı:** Model yalnız verilənlər dəstindəki real məsafə aralığı üçün etibarlıdır. Təlim dəstində mövcud olmayan və ya kənar məsafələr (məsələn, **150 km** kimi aralıqdan kənar dəyərlər) üçün ekstrapolyasiya xətası arta bilər.
- **Ləğv və qaytarmaların gəlirə təsiri:** Ləğv edilən və qaytarılan sifarişlər ümumi sifariş məbləğini yüksək göstərsə də, faktiki (xalis) gəliri azaldır. Gəlir hesabına yalnız **“Çatdırıldı”** statuslu sifarişlər daxil edilməlidir ki, biznesin real dövriyyəsi düzgün əks olunsun.

---

## 7. Təkliflər, Mənbələr və AI İstifadəsi Qeydi
- **Praktik təkliflər:** Gecikmənin yüksək olduğu şəhərlərdə çatdırılma marşrutlarını optimallaşdırmaq və ən çox qaytarılan məhsulun keyfiyyət/qablaşdırma yoxlanışını gücləndirmək tövsiyə olunur.
- **İstifadə olunan mənbələr:**
  1. *Python ilə Məlumatların Təhlili* dərs vəsaiti — Fəsil 6, 7, 8, 9, 11, 12, 13, 17, 19, 21.
  2. Pandas və Scikit-learn rəsmi sənədləşməsi.
- **AI alətindən istifadə qeydi:** Hesabat strukturunun təlimata uyğun qurulması və mətnin redaktəsi üçün AI köməkçisindən istifadə edilmişdir; bütün hesablamalar və qrafiklər komanda üzvləri tərəfindən Python notebook-da icra olunmalıdır.