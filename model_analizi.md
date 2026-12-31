# Görev 2 – Tabela Tanıma Modelinin Analizi

## 1. Modelin Amacı

Yapay zekâ modelinin amacı, kampüsteki yön tabelalarını tanıyarak kullanıcıların doğru konumlara yönlendirilmesini sağlamaktır.

Öğrenci grubu: Çift
Hedef sınıf: K – Kütüphane

## 2. Modelin Test Sonuçları

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç |
|---|---|---|---|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

Doğru tahminler: 1, 3 ve 5.

Yanlış tahminler: 2, 4 ve 6.

Toplam örnek sayısı: 6
Doğru tahmin sayısı: 3
Yanlış tahmin sayısı: 3

## 3. Accuracy (Doğruluk Oranı) Hesaplaması

Accuracy, modelin tüm tahminleri içerisinde doğru yaptığı tahminlerin oranıdır.

Formül:

Accuracy = Doğru tahmin sayısı / Toplam örnek sayısı

Hesaplama:

Accuracy = 3 / 6

Accuracy = 0,50

Accuracy = %50

Modelin genel doğruluk oranı %50'dir. Model, test örneklerinin yarısını doğru sınıflandırmıştır.

## 4. Karışıklık Matrisi (Confusion Matrix)

Satırlar gerçek sınıfları, sütunlar tahmin edilen sınıfları göstermektedir.

| Gerçek / Tahmin | K | L | O |
|---|---|---|---|
| K | 1 | 1 | 0 |
| L | 1 | 1 | 0 |
| O | 1 | 0 | 1 |

Matrisin köşegenindeki değerler doğru tahminleri, diğer değerler yanlış tahminleri göstermektedir.

## 5. Kütüphane Sınıfı İçin Precision Hesaplaması

Öğrenci numaramın son rakamı çift olduğu için hedef sınıfım Kütüphane (K) sınıfıdır.

Precision, modelin K olarak tahmin ettiği örneklerin ne kadarının gerçekten K olduğunu gösterir.

### K sınıfı için değerler

- TP (True Positive): 1
  - Örnek 1: Gerçek K, tahmin K.

- FP (False Positive): 2
  - Örnek 2: Gerçek L, tahmin K.
  - Örnek 6: Gerçek O, tahmin K.

- FN (False Negative): 1
  - Örnek 4: Gerçek K, tahmin L.

- TN (True Negative): 2
  - Örnek 3 ve Örnek 5.

### Hesaplama

Precision = TP / (TP + FP)

Precision = 1 / (1 + 2)

Precision = 1 / 3

Precision = 0,3333

Precision = %33,33

Sonuç olarak Kütüphane sınıfının Precision değeri yaklaşık %33,33'tür.

Model üç tabelayı Kütüphane olarak tahmin etmiş ancak bunlardan yalnızca biri gerçekten Kütüphane tabelasıdır.

Bu durum, modelin Kütüphane sınıfındaki tahminlerinin yeterince güvenilir olmadığını göstermektedir.

## 6. Güven Skoruna Göre Karar Mekanizması

Sistemin otomatik kabul eşiği %80 olarak belirlenmiştir.

IF güven skoru %80 veya üzerindeyse,

THEN tahmini otomatik kabul et.

IF güven skoru %80'in altındaysa,

THEN tahmini insan kontrolüne gönder.

| Örnek | Güven skoru | Sistem kararı | Tahmin sonucu |
|---|---|---|---|
| 1 | %93 | Otomatik kabul | Doğru |
| 2 | %84 | Otomatik kabul | Yanlış |
| 3 | %92 | Otomatik kabul | Doğru |
| 4 | %55 | İnsan kontrolü | Yanlış |
| 5 | %95 | Otomatik kabul | Doğru |
| 6 | %52 | İnsan kontrolü | Yanlış |

Otomatik kabul edilen örnekler: 1, 2, 3 ve 5.

İnsan kontrolüne gönderilen örnekler: 4 ve 6.

Toplam 4 örnek otomatik kabul edilmiş, 2 örnek insan kontrolüne gönderilmiştir.

Otomatik kabul edilen tahminlerin doğruluk oranı:

3 / 4 = 0,75 = %75

Ancak otomatik kabul edilen tahminler arasında bir yanlış tahmin bulunmaktadır.

## 7. Yüksek Güven Skoruna Rağmen Yanlış Tahmin

Örnek 2:

- Gerçek sınıf: Laboratuvar (L)
- Tahmin edilen sınıf: Kütüphane (K)
- Güven skoru: %84
- Tahmin sonucu: Yanlış

Model, %84 güven skoruyla yanlış bir sınıflandırma yapmıştır.

Bu hata sonucunda kullanıcı Laboratuvar yerine Kütüphaneye yönlendirilebilir.

## 8. Yüksek Güven Skoru Neden Her Zaman Doğruluk Anlamına Gelmez?

Güven skoru, modelin yaptığı tahminden ne kadar emin olduğunu gösteren bir değerdir. Tahminin kesinlikle doğru olduğunu garanti etmez.

Yanlış tahminlerin olası nedenleri:

- Eğitim verilerinin yetersiz olması.
- Tabelaların görsel olarak birbirine benzemesi.
- Görüntü kalitesinin düşük olması.
- Aydınlatma koşullarının değişmesi.
- Modelin eğitim verilerine aşırı uyum sağlaması.
- Modelin güven skorlarının gerçek doğrulukla uyumlu olmaması.

Bu nedenle yalnızca güven skoruna dayanarak karar vermek güvenilir değildir.

## 9. Sistemin Güvenilirliğini Artırma Önerileri

- Daha fazla ve çeşitli tabela görüntüsüyle model eğitilmelidir.
- Farklı ışık ve görüntü koşullarında test yapılmalıdır.
- Model tahminleri kampüs haritasındaki bilgilerle karşılaştırılmalıdır.
- Düşük güven skoruna sahip tahminler insan kontrolüne gönderilmelidir.
- Yüksek güvenli ancak haritayla çelişen tahminler de kontrol edilmelidir.
- Güven eşiği daha geniş test verileriyle değerlendirilmelidir.
- Yanlış tahminler kaydedilerek modelin geliştirilmesinde kullanılmalıdır.

## 10. Genel Değerlendirme

Modelin genel Accuracy değeri %50, Kütüphane sınıfına ait Precision değeri ise %33,33 olarak hesaplanmıştır.

%80 güven eşiği, düşük güvenli iki yanlış tahminin otomatik kabul edilmesini engellemiştir. Ancak %84 güven skoruna sahip yanlış tahmin otomatik kabul edilmiştir.

Bu sonuç, güven skorunun tek başına yeterli olmadığını göstermektedir. Güvenilir bir kampüs rehberi için tabela tanıma modeli, kampüs haritası, kural tabanlı karar mekanizmaları ve gerektiğinde insan kontrolü birlikte kullanılmalıdır.

Verilen test kümesi yalnızca altı örnekten oluştuğu için bu sonuçlar modelin gerçek hayattaki genel performansını kesin olarak temsil etmez.
