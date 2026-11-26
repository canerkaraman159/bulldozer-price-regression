Kaggle'ın "Blue Book for Bulldozers" veri setini kullanarak ağır iş makinelerinin (buldozer, yükleyici vb.) açık artırma satış fiyatlarını tahmin ettiğim regresyon projesi.

### Neler Öğrendim ve Yaptım?

* İlk olarak veri setini inceleyip satış tarihlerini kronolojik sıraya dizdim ve modelin anlayabilmesi için yıl, ay, gün ve haftanın günü olarak parçaladım.
* Sayısal sütunlardaki boşlukları medyan ile doldurup eksiklik bilgisini kaybetmemek için yanlarına `_is_missing` sütunları ekledim, kategorik metinleri de sayısallaştırdım.
* Geleceği tahmin edebilmek için veriyi rastgele bölmek yerine 2012 öncesini eğitim (train), 2012 yılını ise doğrulama (validation) seti olarak ayırdım.
* 400 binden fazla satır içeren bu karmaşık tablo verisinde aşırı öğrenmeye (overfitting) karşı dirençli olduğu ve doğrusal olmayan ilişkileri iyi yakaladığı için `RandomForestRegressor` seçtim. Süreci hızlandırmak adına önce `max_samples=10000` ile denemeler yaptım, ardından `RandomizedSearchCV` ile parametreleri optimize ettim.

### Model Sonuçları

* **MAE:** $7,177
* **RMSLE:** 0.293
* **R² Skoru:** 0.832

### Kullanılan Araçlar

Python, Pandas, NumPy, Scikit-Learn, Matplotlib, Jupyter Notebook
