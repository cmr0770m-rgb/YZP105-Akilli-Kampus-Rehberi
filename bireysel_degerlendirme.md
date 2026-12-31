# Görev 4 – Bireysel Değerlendirme

## Öğrenci ve Senaryo Bilgileri

- Ders: YZP105 – Yapay Zekâya Giriş
- Öğrenci numarasının son rakamı: 4
- Öğrenci grubu: Çift
- Hedef: Kütüphane (K)
- Kapalı bağlantı: D–K
- Kullanılan üretken yapay zekâ aracı: ChatGPT

## 1. Tabela Tanıma İşlemi İçin Hangi Makine Öğrenmesi Türü Kullanılabilir?

Tabela tanıma işlemi için denetimli öğrenme (Supervised Learning) kullanılabilir.

Denetimli öğrenmede model, doğru sınıfları önceden belirlenmiş etiketli verilerle eğitilir. Kampüs tabelalarının görüntüleri ilgili konum isimleriyle etiketlenerek modele sunulabilir.

Örneğin:

- Kütüphane tabelası → K
- Laboratuvar tabelası → L
- Öğrenci İşleri tabelası → O
- Danışma tabelası → D
- Asansör tabelası → A
- Giriş tabelası → G

Model, eğitim sırasında görüntülerdeki ayırt edici özellikleri öğrenerek daha önce karşılaşmadığı tabela görüntülerini sınıflandırabilir.

Bu işlem bir görüntü sınıflandırma problemidir. Modelin girdisi tabela görüntüsü, çıktısı ise tahmin edilen sınıf ve güven skorudur.

Modelin başarısı Accuracy, Precision ve karışıklık matrisi gibi ölçütlerle değerlendirilebilir.

## 2. CNN ve Aktarımlı Öğrenme Bu Sistemde Nasıl Kullanılabilir?

### CNN (Convolutional Neural Network)

CNN, Evrişimli Sinir Ağı olarak adlandırılan ve özellikle görüntü işleme alanında kullanılan bir derin öğrenme mimarisidir.

CNN, tabela görüntülerindeki kenarları, şekilleri, renkleri, sembolleri ve diğer görsel özellikleri öğrenebilir.

Kampüs rehberinde CNN kullanılarak kamera aracılığıyla alınan tabela görüntüleri sınıflandırılabilir.

Önerilen işlem sırası:

1. Kamera ile tabela görüntüsünün alınması.
2. Görüntünün uygun boyuta getirilmesi ve ön işleme yapılması.
3. Görüntünün CNN modeline verilmesi.
4. Tabela sınıfının tahmin edilmesi.
5. Güven skorunun değerlendirilmesi.
6. Tahminin kampüs haritasıyla karşılaştırılması.
7. Gerekirse insan kontrolüne gönderilmesi.

### Aktarımlı Öğrenme (Transfer Learning)

Aktarımlı öğrenme, daha önce geniş bir veri kümesi üzerinde eğitilmiş bir modelin yeni bir görev için uyarlanmasıdır.

MobileNet, ResNet veya EfficientNet gibi önceden eğitilmiş modeller kampüs tabelalarını tanımak için uyarlanabilir.

Modelin daha önce öğrendiği genel görüntü özelliklerinden yararlanılarak kampüs tabelalarına özel sınıflandırma katmanları eğitilebilir.

Aktarımlı öğrenmenin avantajları:

- Daha az eğitim verisiyle çalışabilme.
- Eğitim süresinin azalabilmesi.
- Hesaplama maliyetinin düşebilmesi.
- Uygun koşullarda sınıflandırma başarısının artabilmesi.

Bu çalışmada gerçek bir CNN modeli eğitilmemiştir. CNN ve aktarımlı öğrenmenin sistemde nasıl kullanılabileceği kavramsal olarak değerlendirilmiştir.

## 3. ELIZA ile Günümüzdeki Büyük Dil Modelleri Arasındaki Temel Fark Nedir?

ELIZA, Joseph Weizenbaum tarafından geliştirilen ve 1966 yılında yayımlanan erken dönem doğal dil işleme programlarından biridir.

ELIZA, önceden tanımlanmış kurallar, anahtar kelimeler ve kalıp eşleştirme yöntemleriyle kullanıcıya cevap üretmektedir.

Günümüzdeki büyük dil modelleri ise geniş veri kümeleri üzerinde eğitilen derin öğrenme modelleridir. Modern büyük dil modellerinin çoğu Transformer mimarisine dayanmaktadır.

| Özellik | ELIZA | Büyük dil modelleri |
|---|---|---|
| Çalışma yöntemi | Kural ve kalıp eşleştirme | Derin öğrenme |
| Yanıt üretimi | Önceden tanımlanmış kalıplar | Bağlama göre metin üretimi |
| Eğitim yaklaşımı | Elle hazırlanmış kurallar | Büyük veri kümeleri |
| Bağlam kullanımı | Sınırlı | Daha kapsamlı |
| Esneklik | Düşük | Daha yüksek |
| Hatalı yanıt ihtimali | Kalıpların yetersizliği | Yanlış çıkarım ve bilgi uydurma |

Kampüs rehberinde ELIZA benzeri bir sistem, belirli anahtar kelimelere önceden hazırlanmış yanıtlar verebilir.

Büyük dil modeli ise kullanıcının farklı biçimlerde ifade ettiği istekleri yorumlayabilir, açıklayıcı sorular sorabilir ve verilen kampüs bilgilerine göre yanıt oluşturabilir.

Ancak büyük dil modellerinin esnek olması her zaman doğru cevap verecekleri anlamına gelmez. Bu nedenle kaynak kontrolü ve doğrulama mekanizmaları gereklidir.

## 4. Kampüs Rehberinde Hangi Durumlarda Kural Tabanlı Sistemler Tercih Edilebilir?

Kesin, değişmez ve açık biçimde tanımlanabilen kararların verilmesinde kural tabanlı sistemler tercih edilebilir.

Kampüs rehberinde kullanılabilecek örnek kurallar:

### Kapalı Bağlantı Kontrolü

IF bağlantı kapalıysa,

THEN bağlantıyı rota hesaplamasından çıkar.

### Belirsiz Hedef Kontrolü

IF kullanıcı hedefini belirtmemişse,

THEN açıklayıcı soru sor.

### Kaynak Kontrolü

IF hedef kampüs haritasında bulunmuyorsa,

THEN rota oluşturma ve ek bilgi iste.

### Güven Skoru Kontrolü

IF tabela tahmininin güven skoru %80'in altındaysa,

THEN tahmini insan kontrolüne gönder.

### Rota Doğrulama

IF oluşturulan rota mevcut olmayan bir bağlantı içeriyorsa,

THEN rotayı geçersiz kabul et ve yeniden hesapla.

Kendi senaryomda D–K bağlantısı kapalı olduğundan sistem bu bağlantıyı kullanmamalıdır.

BFS algoritmasıyla G → A → L → K rotası oluşturulmalı ve toplam maliyet 3 adım olarak hesaplanmalıdır.

Kural tabanlı sistemler ile büyük dil modellerinin birlikte kullanılması, hem doğal iletişim hem de kontrollü karar verme açısından avantaj sağlayabilir.

## 5. Yapay Zekânın Yanlış Yönlendirme Yapması Nasıl Önlenebilir?

Yanlış yönlendirmeleri azaltmak için sistemde birden fazla doğrulama mekanizması kullanılmalıdır.

### Kaynak Temelli Yanıt Üretimi

Yapay zekâ yalnızca doğrulanmış kampüs haritasındaki noktaları ve bağlantıları kullanmalıdır.

### Algoritmik Rota Hesaplama

Bağlantı maliyetlerinin eşit olduğu bu senaryoda en kısa rota BFS algoritmasıyla hesaplanmalıdır.

### Kapalı Bağlantı Kontrolü

Kapalı bağlantılar graf üzerinden çıkarılmalı ve rota oluşturulurken kullanılmamalıdır.

### Rota Doğrulama

Oluşturulan rotadaki her bağlantının kampüs haritasında mevcut olup olmadığı kontrol edilmelidir.

### Belirsizlik Yönetimi

Kullanıcının başlangıç noktası veya hedefi bilinmiyorsa açıklayıcı sorular sorulmalıdır.

### Tabela Tahminlerinin Kontrolü

Tabela tanıma modelinin tahminleri güven skoru ve kampüs haritasıyla birlikte değerlendirilmelidir.

### İnsan Kontrolü

Modelin emin olmadığı veya kaynaklarla çelişen durumlarda yetkili bir kişinin kontrolü istenmelidir.

### Güncel Kampüs Bilgileri

Kapalı yollar, bakım çalışmaları ve değişen konum bilgileri düzenli olarak güncellenmelidir.

Bu önlemler yanlış yönlendirme ihtimalini azaltabilir ancak tamamen ortadan kaldırmayı garanti etmez.

## 6. Kullanıcıların Kişisel Verilerini Korumak İçin Hangi Önlemler Alınmalıdır?

Akıllı kampüs rehberi tasarlanırken kullanıcıların gizliliği ve kişisel verilerinin korunması dikkate alınmalıdır.

Uygulanabilecek önlemler:

- Yalnızca hizmet için gerekli olan veriler toplanmalıdır.
- Gereksiz kimlik, telefon ve öğrenci numarası bilgileri istenmemelidir.
- Kamera görüntülerindeki kişisel bilgiler mümkün olduğunca işlenmemelidir.
- Gerekirse yüzler ve kimlik bilgileri anonimleştirilmelidir.
- Konum bilgileri yalnızca gerekli süre boyunca saklanmalıdır.
- Veriler güvenli ve şifreli yöntemlerle aktarılmalıdır.
- Yetkisiz kişilerin verilere erişmesi engellenmelidir.
- Kullanıcılara hangi verilerin hangi amaçla işlendiği açıklanmalıdır.
- Gerekli durumlarda açık rıza alınmalı ve uygun hukuki işleme şartları sağlanmalıdır.
- Saklama süresi dolan kişisel veriler güvenli biçimde silinmelidir.
- Türkiye'deki 6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) hükümleri dikkate alınmalıdır.

Örneğin, bir kullanıcının Kütüphaneye gitmek istemesi durumunda sistemin kullanıcının adı, telefon numarası veya kimlik numarasını bilmesine gerek yoktur.

Başlangıç noktası ve hedef bilgisi rota hesaplamak için yeterlidir.

## 7. Gerçekleştirilen Deneylerde Karşılaşılan En Önemli Hata Nedir?

Prompt deneylerinde tamamen başarısız bir test gözlemlenmemiştir. Ancak en önemli geliştirilebilir durum, belirsiz kullanıcı isteklerinin yönetilmesidir.

Birinci promptta kullanıcı hedefini kesin olarak belirtmeden danışmaya alternatif rota önerilmiştir.

Bu rota mevcut kampüs bağlantılarına uygun olduğu için doğrudan yanlış değildir. Ancak kullanıcının ziyaret amacı öğrenilmeden rota önerilmesi gereksiz yönlendirmeye neden olabilir.

Ayrıca birinci promptun kopyalanan Test 1 çıktısında toplam maliyet 3 adım olarak belirtilmesine rağmen rota noktaları görünmemektedir. Bu durum yanıtın denetlenebilirliğini azaltmaktadır.

İkinci promptta hedef doğrulanmadan rota oluşturulmamıştır.

Üçüncü promptta ise ziyaret amacı ve mevcut konum sorgulanmış, amaca uygun seçenekler sunulmuş ve hedef doğrulaması beklenmiştir.

Tabela tanıma modelinin verilen test sonuçlarında karşılaşılan en önemli sınıflandırma hatası ise Örnek 2'dir.

- Gerçek sınıf: Laboratuvar (L)
- Tahmin edilen sınıf: Kütüphane (K)
- Güven skoru: %84
- Sonuç: Yanlış tahmin

Bu örnek, yüksek güven skorunun doğru tahmini garanti etmediğini göstermektedir.

Kendi değerlendirmeme göre sistemin en önemli risklerinden biri, yeterli doğrulama yapılmadan kesin bir yönlendirme oluşturulmasıdır.

## 8. Sistem Hangi Durumlarda İnsan Kontrolüne İhtiyaç Duyar?

Yapay zekâ sistemi aşağıdaki durumlarda insan kontrolüne ihtiyaç duyabilir:

- Tabela tanıma güven skoru %80'in altında olduğunda.
- Yüksek güvenli bir tahmin kampüs haritasıyla çeliştiğinde.
- Kullanıcı isteği açıklayıcı sorulara rağmen belirsiz kaldığında.
- Hedef konum kampüs haritasında bulunmadığında ve ek bilgi sağlanamadığında.
- Kampüs haritasının güncelliğinden emin olunamadığında.
- Geçerli bir rota bulunamadığında.
- Tabela görüntüsü okunamayacak kadar düşük kalitede olduğunda.
- Acil durumlarda veya kullanıcı güvenliğini etkileyebilecek yönlendirmelerde.
- Kişisel verilerin korunmasıyla ilgili olağan dışı durumlarda.

Verilen tabela tanıma sonuçlarında Örnek 4 ve Örnek 6, %80 güven eşiğinin altında oldukları için insan kontrolüne gönderilmelidir.

Örnek 2 ise %84 güven skoruyla yanlış tahmin edilmiştir. Bu nedenle yalnızca düşük güven skorlarının değil, haritayla çelişen veya şüpheli yüksek güvenli tahminlerin de kontrol edilmesi önemlidir.

## 9. Genel Bireysel Değerlendirme

Bu çalışma kapsamında yapay zekânın yalnızca cevap üreten bir sistem olmadığını, aynı zamanda kararlarının doğrulanması gereken bir teknoloji olduğunu değerlendirdim.

Kampüs rota probleminde BFS algoritmasının eşit maliyetli bağlantılarda en kısa yolu bulmak için uygun olduğunu öğrendim.

Tabela tanıma analizinde modelin genel doğruluk oranının %50, Kütüphane sınıfına ait Precision değerinin ise yaklaşık %33,33 olduğunu hesapladım.

Prompt deneylerinde açık görev tanımlarının, kısıtlamaların ve standart çıktı formatlarının yanıtların denetlenebilirliğini artırdığını gözlemledim.

Üçüncü promptta kullanıcının ziyaret amacının öğrenilmesi ve hedefin doğrulanması, belirsiz isteklerin yönetilmesini geliştirmiştir.

Güvenilir bir kampüs rehberinin doğal dil işleme, görüntü sınıflandırma, rota algoritmaları, kural tabanlı karar mekanizmaları, veri güvenliği ve insan kontrolünü birlikte kullanması gerektiği sonucuna ulaştım.

Bu çalışma sınırlı sayıda test ve verilen örnek model sonuçları üzerinden gerçekleştirilmiştir. Gerçek bir kampüs uygulamasının güvenilirliğini değerlendirmek için daha geniş testler yapılmalıdır.## 10. Kişisel Görüşlerim ve Çalışmadan Edindiğim Kazanımlar

Bu çalışmada yapay zekâ sistemlerinin karar verme süreçlerini, kullanıcı isteklerini nasıl değerlendirdiğini ve hangi durumlarda hata yapabileceğini daha ayrıntılı inceleme fırsatı buldum.

Kampüs rehberi senaryosunda yalnızca bir hedefe ulaşmanın yeterli olmadığını, aynı zamanda en kısa ve geçerli rotanın belirlenmesi gerektiğini öğrendim. BFS ve DFS algoritmalarını karşılaştırdığımda, bütün bağlantı maliyetlerinin eşit olduğu bu problemde BFS algoritmasının daha uygun olduğunu gördüm.

Tabela tanıma modelinin sonuçlarını incelerken yüksek güven skorunun her zaman doğru tahmin anlamına gelmediğini fark ettim. Özellikle modelin Laboratuvar tabelasını %84 güven skoruyla Kütüphane olarak sınıflandırması dikkatimi çekti. Bu örnek, yapay zekâ sistemlerinin kararlarının sorgulanması ve doğrulanması gerektiğini gösterdi.

Prompt deneylerinde aynı kullanıcı isteklerini farklı promptlarla test ederek prompt mühendisliğinin önemini daha iyi anladım. İlk prompt temel ihtiyaçları karşılarken ikinci prompt daha düzenli, açıklayıcı ve kontrol edilebilir sonuçlar verdi. Üçüncü promptta ise kullanıcının ziyaret amacının öğrenilmesi ve hedefinin doğrulanması üzerinde durdum.

Bence başarılı bir yapay zekâ asistanı yalnızca hızlı cevap veren değil, eksik bilgileri fark edebilen, gerektiğinde soru sorabilen ve bilmediği konularda bilgi uydurmaktan kaçınan bir sistem olmalıdır.

Bu projeyi gerçek bir kampüs uygulamasına dönüştürmek isteseydim güncellenebilir bir kampüs haritası, kamera ile tabela tanıma, sesli yönlendirme, erişilebilir rota seçenekleri ve insan kontrolü mekanizmaları eklerdim. Ayrıca sistemi farklı kullanıcı istekleriyle test ederek güvenilirliğini artırmaya çalışırdım.

Robotik ve Yapay Zekâ alanında eğitim alan bir öğrenci olarak bu çalışmanın algoritmalar, makine öğrenmesi, doğal dil işleme, prompt mühendisliği ve yapay zekâ etiği arasındaki ilişkiyi anlamama katkı sağladığını düşünüyorum.

Sonuç olarak yapay zekânın insanlara yardımcı olabilecek güçlü bir teknoloji olduğunu, ancak ürettiği sonuçların her zaman sorgulanması gerektiğini düşünüyorum. Güvenilir bir sistem geliştirmek için doğru kaynak kullanımı, algoritmik doğrulama, kişisel verilerin korunması ve gerektiğinde insan denetimi birlikte ele alınmalıdır.
