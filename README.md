# Okulu Bırakma ve Dersten Çekilme Tahminlerinde Adalet

Bu proje, yükseköğretimde okul bırakma ve dersten çekilme riskini tahmin eden modellerin başarısını, farklı öğrenci gruplarındaki hata oranlarını ve tahminleri hangi değişkenlerin etkilediğini inceler. Çalışma, Kocaeli Üniversitesi Bilişim Sistemleri Mühendisliği yüksek lisans programındaki Yapay Zekâ Etiği dersi kapsamında hazırlanmıştır.

## Analizler

| Notebook | İncelenen problem | Yöntem |
| --- | --- | --- |
| [UCI analizi](01_Veri_Analizi.ipynb) | Okulu bırakma ile mezuniyeti ayırt etme | Kayıt bilgileri ve birinci dönem verileriyle Random Forest modelleri kurulur. Cinsiyet değişkenini çıkarma ve Fairlearn ile karar eşiğini ayarlama yaklaşımları karşılaştırılır. |
| [OULAD analizi](02_OULAD_Analizi.ipynb) | Dersten çekilme riskini tahmin etme | Cinsiyet değişkeni dahil ve hariç iki Random Forest modeli karşılaştırılır. Aynı öğrencinin tüm kayıtları tek bir veri kümesinde tutulur. |

Her iki analizde SHAP ile değişkenlerin tahminlere katkısı incelenir. Fairlearn ile demografik parite, fırsat eşitliği ve gruplar arasındaki hata oranı farkları ölçülür.

## Sonuçlar

- UCI test kümesinde birinci dönem verilerini kullanan modelin F1 skoru `0,853`, yalnızca kayıt verilerini kullanan modelin skoru `0,685` oldu. [UCI performans tablosu](results/final_test/performance.csv)
- UCI test kümesinde cinsiyet değişkeni çıkarıldığında fırsat eşitliği farkı `0,0211`'den `0,0004`'e düştü. Eşik ayarlaması, karşılaştırılan dört model içinde en düşük demografik parite farkını (`0,1619`) verdi. [UCI adalet tablosu](results/final_test/fairness.csv)
- OULAD'da iki modelin doğruluğu yaklaşık `%70,7` olsa da çekilen öğrenciler için duyarlılık `%11,1–11,8` aralığında kaldı. [OULAD performans tablosu](results/oulad/performance.csv)

Grafikler ve ayrıntılı CSV çıktıları [`results/`](results/) klasöründe yer alır. [Proje raporunu (PDF)](Yapay_Zeka_Etigi_Raporu.pdf) okuyabilirsiniz.

## Çalıştırma

Analiz ortamı Python 3.11 kullanır. Proje klasöründe aşağıdaki PowerShell komutlarını çalıştırın.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab
```

JupyterLab içinden notebook'ları açın, `.venv` ortamındaki Python çekirdeğini seçin ve hücreleri baştan sona çalıştırın. İlk notebook veri setini `ucimlrepo` üzerinden yeniden indirdiği için internet bağlantısı ister. İkinci notebook `data/studentInfo.csv` dosyasını yerelden okur.

## Veri kaynakları

- [`data/student_dropout.csv`](data/student_dropout.csv) — Realinho, Vieira Martins, Machado ve Baptista (2021), *Predict Students' Dropout and Academic Success*. UCI deposundan alınan tablo CSV olarak kaydedildi. [Veri seti ve atıf](https://doi.org/10.24432/C5MC89)
- [`data/studentInfo.csv`](data/studentInfo.csv) — Kuzilek, Hlosta ve Zdrahal (2017), *Open University Learning Analytics Dataset*. Çalışmada OULAD'ın öğrenci bilgileri tablosu kullanıldı. [Veri seti](https://research.stem.open.ac.uk/ouanalyse/dataset/) · [Veri seti makalesi](https://doi.org/10.1038/sdata.2017.171)

İki veri seti de [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) kapsamında yayımlanmıştır.
