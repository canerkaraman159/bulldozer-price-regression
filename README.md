Kaggle'ın "Blue Book for Bulldozers" veri setini kullanarak ağır iş makinelerinin (buldozer, yükleyici vb.) açık artırma satış fiyatlarını tahmin ettiğim regresyon projesi.

Neler Öğrendim ve Yaptım?

- **Tarihleri Parçalama:** Satış tarihlerini modelin anlayacağı şekilde yıl, ay, gün ve haftanın gününe böldüm.
- **Eksik Verileri Temizleme:** Sayısal boşlukları medyan ile doldurup yanına `_is_missing` sütunları ekledim; kategorik metinleri ise sayısallaştırdım.
- **Zaman Serisi Mantığı:** Veriyi rastgele bölmek yerine, geleceği tahmin edebilmek için 2012 öncesini eğitim, 2012 yılını ise test olarak ayırdım.
- **Model:** `RandomForestRegressor` kullandım. Süreci hızlandırmak için `max_samples=10000` ile deneyler yapıp `RandomizedSearchCV` ile parametreleri optimize ettim.

Model Sonuçları

 **MAE:** ~$7,177
 **RMSLE:** ~0.293
 **R² Skoru:** ~0.832

Kullanılan Araçlar

Python, Pandas, NumPy, Scikit-Learn, Matplotlib
