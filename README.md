# arac-fiyat-tahmini-projesi
Kullanılmış Araç Fiyat Tahmini Projesi
Bu proje, "CAR DETAILS FROM CAR DEKHO" veri setini kullanarak ikinci el araçların satış fiyatlarını tahmin etmeyi amaçlayan bir makine öğrenimi modelini içermektedir.

Model, bir aracın yakıt türü, kilometresi, yaşı ve vites türü gibi özelliklerine dayanarak fiyat tahmini yapmak için scikit-learn kütüphanesi ve RandomForestRegressor algoritması kullanılarak geliştirilmiştir.

Projenin Amacı
Projenin temel amacı, sağlanan özelliklere dayanarak mümkün olan en doğru fiyat tahminini yapabilen bir regresyon modeli oluşturmaktır. Bu model, hiperparametre optimizasyonu (GridSearchCV) kullanılarak en iyi R2 (R-squared) skorunu elde edecek şekilde ayarlanmıştır.

Veri Kaynağı: https://www.kaggle.com/code/yusufbilaldirav/random-forest-car-details

Veri Seti Özellikleri:
year: Aracın üretim yılı (Özellik mühendisliği için kullanıldı)

selling_price: Aracın satış fiyatı (Hedef Değişken - y)

km_driven: Aracın yaptığı kilometre

fuel: Yakıt türü (Diesel, Petrol, vb.)

seller_type: Satıcı türü (Individual, Dealer, vb.)

transmission: Vites türü (Manual, Automatic)

owner: Kaçıncı sahibi olduğu (First Owner, Second Owner, vb.)
