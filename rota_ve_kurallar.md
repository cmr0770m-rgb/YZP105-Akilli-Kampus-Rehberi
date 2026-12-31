# Görev 1 – Rota Planlama ve Karar Kuralları

## 1. Öğrenci Senaryosu

- Öğrenci numarasının son rakamı: 4
- Öğrenci grubu: Çift
- Başlangıç: Giriş (G)
- Hedef: Kütüphane (K)
- Kapalı bağlantı: D–K
- Her bağlantının maliyeti: 1 adım
- Bağlantılar çift yönlüdür.

## 2. Tüm Bağlantılar Açıkken En Kısa Rota

G → D → K

1. Girişten Danışmaya gidilir.
2. Danışmadan Kütüphaneye gidilir.

Toplam maliyet: 1 + 1 = 2 adım.

Giriş ile Kütüphane arasında doğrudan bağlantı bulunmadığından 2 adım mümkün olan en kısa rotadır.

## 3. D–K Bağlantısı Kapalıyken Alternatif En Kısa Rota

G → A → L → K

1. Girişten Asansöre gidilir.
2. Asansörden Laboratuvara gidilir.
3. Laboratuvardan Kütüphaneye gidilir.

Toplam maliyet: 1 + 1 + 1 = 3 adım.

D–K bağlantısı kullanılamadığı için rota Asansör ve Laboratuvar üzerinden oluşturulmuştur.

## 4. Rotaların Karşılaştırılması

| Durum | En kısa rota | Adım sayısı |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | 2 |
| D–K bağlantısı kapalı | G → A → L → K | 3 |

Bağlantının kapanması sonucunda rota 1 adım uzamıştır.

## 5. BFS ve DFS Algoritmalarının Karşılaştırılması

### BFS (Breadth-First Search)

Genişlik öncelikli arama algoritmasıdır. Başlangıç noktasından itibaren komşu noktaları seviyeler halinde inceler. Kuyruk veri yapısını kullanır. Bağlantı maliyetlerinin eşit olduğu graflarda en kısa yolu bulmayı garanti eder.

D–K bağlantısı kapalıyken BFS seviyeleri:

- Seviye 0: G
- Seviye 1: D, A
- Seviye 2: O, L
- Seviye 3: K

Hedefe üçüncü seviyede ulaşılır.

### DFS (Depth-First Search)

Derinlik öncelikli arama algoritmasıdır. Bir yol boyunca mümkün olduğunca ilerler, gerektiğinde geri döner. Yığın veya özyineleme kullanabilir. Hedefe ulaşabilir ancak en kısa rotayı bulmayı garanti etmez.

| Özellik | BFS | DFS |
|---|---|---|
| Arama yöntemi | Seviye öncelikli | Derinlik öncelikli |
| Veri yapısı | Kuyruk | Yığın |
| En kısa yol garantisi | Eşit maliyetli graflarda var | Yok |

### Algoritma Seçimi

Bu problem için BFS daha uygundur. Çünkü bütün bağlantıların maliyeti eşittir ve amaç hedefe en az adımla ulaşmaktır. BFS, kapalı bağlantı graf üzerinden kaldırıldıktan sonra alternatif en kısa rotayı belirleyebilir.

## 6. IF–THEN Karar Kuralları

### Kural 1: Bağlantının Kapalı Olması

IF rota üzerinde kapalı bir bağlantı bulunuyorsa,

THEN kapalı bağlantıyı değerlendirme dışı bırak ve BFS ile yeni en kısa rotayı hesapla.

Senaryoda uygulanması:

D–K bağlantısı kapalı olduğunda G → D → K rotası kullanılmaz. Bunun yerine G → A → L → K rotası önerilir. Kullanıcıya yeni rotanın 3 adım olduğu bildirilir.

### Kural 2: Hedef Bilgisinin Belirtilmemesi

IF kullanıcı hedef noktasını belirtmemişse,

THEN rota oluşturmadan önce kullanıcıya açıklayıcı bir soru sor.

Senaryoda uygulanması:

Kullanıcı nereye gitmek istediğini belirtmediğinde sistem doğrudan Kütüphaneye yönlendirme yapmaz.

Örnek soru:

"Kampüste hangi noktaya gitmek istiyorsunuz? Kütüphane, Laboratuvar, Danışma, Asansör veya Öğrenci İşleri seçeneklerinden birini belirtebilirsiniz."

Kullanıcı Kütüphaneyi seçerse kapalı bağlantı dikkate alınarak G → A → L → K rotası oluşturulur.

## 7. Sonuç

BFS algoritması ve IF–THEN karar kuralları birlikte kullanılarak kampüs rehberinin doğru, güvenilir ve değişen bağlantı koşullarına uyum sağlayabilen bir sistem olması amaçlanmıştır. Sistem kapalı bağlantıları kullanmamalı ve eksik hedef bilgisi karşısında varsayım yapmamalıdır.
