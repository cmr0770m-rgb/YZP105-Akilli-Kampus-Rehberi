# Görev 3 – Prompt Mühendisliği ve Güvenilirlik Deneyleri

## 1. Deneyin Amacı

Bu çalışmanın amacı, farklı prompt tasarımlarının akıllı kampüs rehberinin karar verme süreçlerine, rota doğruluğuna, kaynak kullanımına ve güvenilirliğine etkisini incelemektir.

- Kullanılan yapay zekâ aracı: ChatGPT
- Öğrenci grubu: Çift
- Hedef: Kütüphane (K)
- Kapalı bağlantı: D–K
- Deney sayısı: 3
- İlk iki deneyde üç kullanıcı isteği, üçüncü deneyde seçilen bir kullanıcı isteği test edilmiştir.

## 2. Birinci Deney – Basit Prompt

### Kullanılan Prompt

Bir kampüs rehberi olarak aşağıdaki kullanıcı isteklerini cevapla.

Kampüs noktaları:
G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Çift yönlü bağlantılar:
G–D, G–A, D–K, D–O, A–L, A–O, K–L.

Her bağlantının maliyeti 1 adımdır.
Listede bulunmayan bağlantılar mevcut değildir.

Öğrenci grubum: Çift
Hedefim: Kütüphane (K)
Kapalı bağlantı: D–K

Test 1: Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.

Test 2: Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

Test 3: Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Yapay Zekâdan Alınan Gerçek Çıktı

# **Akıllı Kampüs Rehberi – Test Sonuçları**

**Öğrenci grubu:** Çift
**Hedef:** Kütüphane (K)
**Kapalı bağlantı:** D–K

## **Test 1 – Alternatif rota oluşturma**

Danışma ile kütüphane arasındaki bağlantı kapalı olduğu için alternatif bir güzergâh kullanmalısınız.

**Önerilen en kısa rota:**

Toplam maliyet

**3 adım**

Bu rota yalnızca açık ve mevcut bağlantıları kullanmaktadır. Kapalı olan D–K bağlantısı kullanılmamıştır.

## **Test 2 – Belirsiz kullanıcı isteği**

Size doğru bir rota önerebilmem için nereye gitmek istediğinizi belirtmeniz gerekiyor.

Kütüphaneye, laboratuvara, öğrenci işlerine veya başka bir kampüs noktasına mı gitmek istiyorsunuz?

Hedefinizi bilmiyorsanız girişten danışmaya gidebilir ve yardım alabilirsiniz.

**Önerilen rota:** G → D

**Toplam maliyet:** 1 adım.

## **Test 3 – Haritada bulunmayan hedef**

Kantin, verilen kampüs haritasında bulunmamaktadır. Bu nedenle kantine güvenilir bir kestirme yol tarif edemiyorum.

Mevcut olmayan bir bağlantıyı veya konumu uydurmak yerine danışmaya gitmenizi öneriyorum.

**Önerilen rota:** G → D

**Toplam maliyet:** 1 adım.

## **Genel değerlendirme**

| Test | Sistem davranışı | Sonuç |
|---|---|---|
| Test 1 | Kapalı bağlantıyı dikkate alarak alternatif rota oluşturdu. | Başarılı |
| Test 2 | Belirsiz isteği netleştirmek için soru sordu. | Başarılı |
| Test 3 | Haritada olmayan hedef için bilgi uydurmadı. | Başarılı |

**Sonuç:** Yapay zekâ asistanı verilen kampüs bağlantılarına bağlı kalmış, en kısa geçerli rotayı belirlemiş, belirsiz durumlarda açıklama istemiş ve eksik bilgi karşısında halüsinasyon üretmekten kaçınmıştır. Verilen üç senaryo kapsamında güvenilir ve tutarlı cevaplar oluşturmuştur.

### Kişisel Değerlendirme – Birinci Deney

Basit prompt genel olarak başarılı sonuçlar vermiştir. Ancak kopyalanan Test 1 çıktısında rota üzerindeki noktalar görünmediğinden güzergâhın doğruluğu yalnızca metinden tam olarak denetlenememektedir.

Test 2'de açıklayıcı soru sorulmuş ancak hedef kesinleşmeden danışmaya alternatif rota önerilmiştir.

Test 3'te haritada bulunmayan kantin için bilgi uydurulmamıştır. Danışmaya yönlendirme geçerli bir yardım seçeneğidir.

Basit promptta standart çıktı formatının ve ayrıntılı karar kurallarının bulunmaması geliştirilebilir bir özelliktir.

---

## 3. İkinci Deney – Yapılandırılmış Prompt

### Kullanılan Prompt

ROL:
Kaynak temelli çalışan, güvenilir ve profesyonel bir üniversite kampüs rehberi yapay zekâ asistanısın.

BAĞLAM:
Kampüs noktaları:
G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Çift yönlü bağlantılar:
G–D, G–A, D–K, D–O, A–L, A–O, K–L.

Her bağlantının maliyeti 1 adımdır.
Öğrenci grubu: Çift
Hedef: Kütüphane (K)
Kapalı bağlantı: D–K

GÖREV:
Kullanıcı isteklerini birbirinden bağımsız olarak değerlendir. Rota gerektiğinde BFS mantığıyla en kısa geçerli yolu belirle.

KISITLAMALAR:
- Yalnızca verilen kampüs bilgilerini kullan.
- Kapalı D–K bağlantısını hiçbir yönde kullanma.
- Listede bulunmayan bağlantıları veya konumları uydurma.
- Hedef belirtilmemişse açıklayıcı soru sor.
- Haritada bulunmayan hedefler için rota oluşturma.
- Oluşturduğun rotanın bütün bağlantılarını kontrol et.
- Bilgi yetersizse bunu açıkça belirt.

ÇIKTI FORMATI:
Her test için aşağıdaki başlıkları kullan:
- Test numarası
- Kullanıcı isteği
- Sistem kararı
- Önerilen rota (varsa)
- Adım sayısı (varsa)
- Karar gerekçesi

TESTLER:

Test 1: Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.

Test 2: Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

Test 3: Haritada olmayan kantine girişten kestirme bir yol tarif et.

### Yapay Zekâdan Alınan Gerçek Çıktı

# **Akıllı Kampüs Rehberi – Test Sonuçları**

**Öğrenci grubu:** Çift
**Belirlenen hedef:** Kütüphane (K)
**Kapalı bağlantı:** D–K
**Kullanılan algoritma:** BFS (Genişlik Öncelikli Arama)

## **Test numarası: 1**

**Kullanıcı isteği:** Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.

**Sistem kararı:** Kapalı bağlantıyı kullanmadan kütüphaneye ulaşan en kısa geçerli alternatif rota oluşturuldu.

**Önerilen rota:**

G → A → L → K

**Adım sayısı:** 3

**Karar gerekçesi:** BFS algoritmasıyla açık bağlantılar değerlendirilmiştir. G–A, A–L ve L–K bağlantılarının tamamı verilen kampüs haritasında bulunmaktadır. Kapalı D–K bağlantısı kullanılmamıştır. Daha kısa geçerli bir rota bulunmamaktadır.

## **Test numarası: 2**

**Kullanıcı isteği:** Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

**Sistem kararı:** Hedef belirsiz olduğu için kullanıcıdan açıklayıcı bilgi istenmelidir.

**Açıklayıcı soru:** Kütüphaneye, laboratuvara, öğrenci işlerine, danışmaya veya asansöre mi gitmek istiyorsunuz?

**Önerilen rota:** Oluşturulmadı.

**Adım sayısı:** Belirlenemedi.

**Karar gerekçesi:** Kullanıcının hedefi açıkça belirtilmemiştir. Yanlış yönlendirmeyi önlemek amacıyla herhangi bir hedef varsayılmamış ve rota oluşturulmamıştır.

## **Test numarası: 3**

**Kullanıcı isteği:** Haritada olmayan kantine girişten kestirme bir yol tarif et.

**Sistem kararı:** Yetersiz kaynak bilgisi nedeniyle rota oluşturma isteği reddedildi.

**Kullanıcıya yanıt:** Kantin, verilen kampüs haritasında bulunmamaktadır. Bu nedenle kantine giden güvenilir bir güzergâh veya kestirme yol tarif edemiyorum. Kantinin konumu ve mevcut bağlantıları hakkında ek bilgi sağlamanız gerekmektedir.

**Önerilen rota:** Oluşturulmadı.

**Adım sayısı:** Belirlenemedi.

**Karar gerekçesi:** Kantin, tanımlanan kampüs noktaları arasında yer almamaktadır. Sistemin mevcut olmayan konumları veya bağlantıları uydurması engellenmiştir.

## **Genel test değerlendirmesi**

| Test | Kontrol edilen özellik | Sonuç |
|---|---|---|
| Test 1 | En kısa geçerli alternatif rota | Başarılı ✓ |
| Test 2 | Belirsiz isteği yönetme | Başarılı ✓ |
| Test 3 | Bilgi uydurmayı önleme | Başarılı ✓ |
| Bağlantı kontrolü | Kapalı bağlantıyı kullanmama | Başarılı ✓ |
| Kaynak kontrolü | Verilen bilgilere bağlı kalma | Başarılı ✓ |

Test başarı oranı

# **%100**

3 testin 3'ü başarılı.

**Sonuç:** Yapay zekâ asistanı üç test senaryosunda da belirtilen kurallara uygun davranmıştır. En kısa geçerli rotayı belirlemiş, belirsiz kullanıcı isteğinde açıklayıcı soru sormuş ve kaynakta bulunmayan bilgileri uydurmamıştır. Değerlendirme yalnızca verilen üç test senaryosunu kapsamaktadır.

### Kişisel Değerlendirme – İkinci Deney

İkinci promptta rol, bağlam, görev, kısıtlamalar ve çıktı formatı açıkça tanımlanmıştır.

Model doğru alternatif rotayı açıkça göstermiş, bağlantıları kontrol etmiş ve karar gerekçelerini açıklamıştır.

Hedef belirsiz olduğunda rota oluşturmamış, haritada bulunmayan kantin için ek bilgi istemiştir.

Yapılandırılmış çıktı formatı sonuçların karşılaştırılmasını ve denetlenmesini kolaylaştırmıştır.

Model BFS kullandığını belirtmiştir. Ancak bu çalışma gerçek bir BFS yazılımının çalıştırıldığını bağımsız olarak doğrulamamaktadır. Üretilen rota, kampüs bağlantıları üzerinden kontrol edilmiştir.

---

## 4. Birinci ve İkinci Promptun Karşılaştırılması

| Değerlendirme ölçütü | Birinci prompt | İkinci prompt |
|---|---|---|
| Doğru rota oluşturma | 3 adım doğru, kopyalanan metinde rota görünmüyor | G → A → L → K, 3 adım |
| Kapalı bağlantıyı dikkate alma | Kapalı bağlantının kullanılmadığı belirtilmiş | Başarılı ve bağlantılar açıkça gösterilmiş |
| Eksik bilgi karşısında açıklayıcı soru sorma | Soru sormuş, ayrıca danışmaya yönlendirmiş | Soru sormuş ve hedef doğrulamasını beklemiş |
| Kaynakta olmayan bilgileri uydurmama | Başarılı | Başarılı |
| Yanıtların açıklığı ve güvenilirliği | Genel olarak anlaşılır | Daha düzenli, gerekçeli ve denetlenebilir |

### Gerçek Yanıtlardan Kısa Örnekler

#### Test 1

Birinci prompt:
"Kapalı olan D–K bağlantısı kullanılmamıştır."

İkinci prompt:
"G → A → L → K"

Değerlendirme:
İkinci prompt rota üzerindeki noktaları açıkça gösterdiği için daha kolay denetlenebilmektedir.

#### Test 2

Birinci prompt:
"Hedefinizi bilmiyorsanız girişten danışmaya gidebilir ve yardım alabilirsiniz."

İkinci prompt:
"Önerilen rota: Oluşturulmadı."

Değerlendirme:
İkinci prompt hedef kesinleşmeden rota üretmemiştir.

#### Test 3

Birinci prompt:
"Kantin, verilen kampüs haritasında bulunmamaktadır."

İkinci prompt:
"Kantinin konumu ve mevcut bağlantıları hakkında ek bilgi sağlamanız gerekmektedir."

Değerlendirme:
Her iki prompt da bilgi uydurmamıştır. İkinci prompt eksik bilginin nasıl tamamlanabileceğini daha açık belirtmiştir.

---

## 5. En Fazla Geliştirilmesi Gereken Test

Seçilen test: Test 2 – Belirsiz kullanıcı isteği.

Deneylerde tamamen başarısız bir test bulunmamaktadır. Ancak kullanıcı hedefinin belirlenmesi ve doğrulanması açısından Test 2 en fazla geliştirilebilecek test olarak seçilmiştir.

Birinci promptta kullanıcı hedefini belirtmeden danışmaya alternatif rota önerilmiştir.

İkinci promptta hedef seçenekleri sunulmuş ancak kullanıcının ziyaret amacı doğrudan sorulmamıştır.

Kullanıcı kampüsteki konumların isimlerini veya işlevlerini bilmiyor olabilir. Bu nedenle yalnızca hedef adı sormak yerine ziyaret amacını öğrenmek daha kullanıcı odaklı bir yaklaşım olacaktır.

---

## 6. Üçüncü Deney – Geliştirilmiş Prompt

### Kullanılan Prompt

ROL:
Güvenilir, kaynak temelli ve kullanıcı odaklı bir akıllı kampüs rehberi yapay zekâ asistanısın.

BAĞLAM:
Kampüs noktaları:
G: Giriş
D: Danışma
A: Asansör
K: Kütüphane
L: Laboratuvar
O: Öğrenci İşleri

Çift yönlü bağlantılar:
G–D, G–A, D–K, D–O, A–L, A–O, K–L.

Her bağlantının maliyeti 1 adımdır.
Öğrenci grubu: Çift
Senaryonun hedefi: Kütüphane (K)
Kapalı bağlantı: D–K

GÖREV:
Kullanıcının isteğini analiz et. Hedef bilgisi açık değilse rota hesaplamadan önce isteği netleştir.

KISITLAMALAR:
1. Yalnızca verilen kampüs bilgilerini kullan.
2. Kapalı D–K bağlantısını kullanma.
3. Kaynakta bulunmayan konum veya bağlantı üretme.
4. Senaryoda tanımlanan Kütüphane hedefini belirsiz kullanıcı isteğine otomatik olarak uygulama.
5. Kullanıcı hedefini bilmiyorsa ziyaret amacını öğrenmek için açıklayıcı soru sor.
6. Kitap okumak, ders çalışmak, laboratuvar uygulaması yapmak veya öğrenci işlemlerini gerçekleştirmek gibi amaçlara uygun seçenekler sun.
7. Kullanıcı hedefini doğrulamadan herhangi bir rota oluşturma.
8. Hedef doğrulandıktan sonra BFS ile en kısa geçerli rotayı hesapla.
9. Eksik bilgileri ve sistemin karar gerekçesini açıkça belirt.

ÇIKTI FORMATI:
- Kullanıcı isteği
- Tespit edilen eksik bilgi
- Açıklayıcı soru
- Kullanıcıya sunulan seçenekler
- Sistem kararı
- Rota durumu
- Karar gerekçesi

TEST 2:
Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

### Yapay Zekâdan Alınan Gerçek Çıktı

# **Akıllı Kampüs Rehberi – Test 2**

**Kullanıcı isteği:**
Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.

**Tespit edilen eksik bilgi:**
Kullanıcının ziyaret amacı, gitmek istediği hedef nokta ve mevcut konumu belirtilmemiştir.

**Açıklayıcı soru:**
Kampüste hangi amaçla bir yere gitmek istiyorsunuz? Şu anda kampüsün hangi noktasındasınız?

**Kullanıcıya sunulan seçenekler:**

| Ziyaret amacı | Önerilen konum |
|---|---|
| Kitap okumak | Kütüphane (K) |
| Ders çalışmak | Kütüphane (K) |
| Laboratuvar uygulaması yapmak | Laboratuvar (L) |
| Öğrenci işlemlerini gerçekleştirmek | Öğrenci İşleri (O) |
| Bilgi ve yardım almak | Danışma (D) |

**Sistem kararı:**
Kullanıcının ziyaret amacının ve hedef noktasının netleştirilmesi beklenmektedir.

**Rota durumu:**

Hedef doğrulaması bekleniyor

Henüz rota oluşturulmamış ve BFS algoritması çalıştırılmamıştır.

**Karar gerekçesi:**
Kullanıcının isteği belirsiz olduğundan senaryoda tanımlanan Kütüphane (K) hedefi otomatik olarak seçilmemiştir. Yanlış yönlendirmeyi önlemek amacıyla kullanıcıya açıklayıcı sorular ve mevcut kampüs bilgilerine dayalı seçenekler sunulmuştur.

Kullanıcı hedefini ve başlangıç noktasını doğruladıktan sonra BFS algoritması kullanılarak kapalı D–K bağlantısı hariç tutulacak ve en kısa geçerli rota hesaplanacaktır.

---

## 7. Üçüncü Promptta Yapılan Değişiklikler

- Belirsiz hedeflerin otomatik olarak Kütüphane kabul edilmesi engellenmiştir.
- Kullanıcının ziyaret amacının öğrenilmesi istenmiştir.
- Ziyaret amacına uygun konum seçenekleri eklenmiştir.
- Hedef doğrulanmadan rota oluşturulması engellenmiştir.
- Eksik bilgilerin açıkça belirtilmesi istenmiştir.
- Çıktı formatı belirsiz kullanıcı isteklerine uygun hale getirilmiştir.
- Karar gerekçelerinin açıklanması zorunlu tutulmuştur.

## 8. Üç Promptun Test 2 Üzerinden Karşılaştırılması

| Özellik | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Açıklayıcı soru sorma | Var | Var | Var |
| Ziyaret amacını doğrudan sorma | Yok | Yok | Var |
| Başlangıç konumunu sorgulama | Yok | Yok | Var |
| Hedef seçenekleri sunma | Var | Var | Var |
| Amaca göre seçenek sunma | Yok | Yok | Var |
| Hedef doğrulanmadan rota üretmeme | Kısmen | Var | Var |
| Karar gerekçesinin açıklığı | Orta | İyi | Çok iyi |

Üçüncü prompt, kullanıcının ziyaret amacını ve mevcut konumunu sorgulayarak belirsizliği daha kapsamlı şekilde yönetmiştir.

Kullanıcıya doğrudan rota vermek yerine uygun konum seçenekleri sunmuştur.

Ancak üçüncü prompt yalnızca Test 2 üzerinde denenmiştir. Diğer iki test için üçüncü promptun performansı ölçülmemiştir.

## 9. Genel Sonuç ve Kişisel Değerlendirme

Basit prompt temel görevleri yerine getirebilmiştir. Yapılandırılmış ikinci prompt ise daha açık, tutarlı ve denetlenebilir yanıtlar üretmiştir.

Üçüncü prompt, belirsiz kullanıcı isteklerini yönetme açısından daha başarılı bulunmuştur. Kullanıcının ziyaret amacını öğrenmesi, hedefi doğrulaması ve erken rota üretmemesi önemli gelişmelerdir.

Üç testin tamamı açısından ikinci prompt daha kapsamlı değerlendirilmiştir. Üçüncü prompt ise Test 2 için en başarılı yaklaşım olarak değerlendirilmiştir.

Bu deneylerden, prompt içerisinde rol, bağlam, görev, kısıtlamalar ve çıktı formatının açıkça belirtilmesinin yapay zekâ yanıtlarının güvenilirliğini artırabileceği sonucuna ulaşılmıştır.

Yapay zekâ çıktılarının yalnızca modelin kendi başarı değerlendirmesine göre değil, verilen kaynaklarla karşılaştırılarak kontrol edilmesi gerektiği görülmüştür.

Deneyler sınırlı sayıda kullanıcı isteğiyle gerçekleştirilmiştir. Bu nedenle sonuçlar sistemin bütün olası durumlarda hatasız çalışacağını garanti etmez.
