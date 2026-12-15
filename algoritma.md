#  Algoritma ve Veri Yapıları Mantığı

## 1. Algoritma nedir?
Algoritma, bir problemi çözmek veya bir işi gerçekleştirmek için takip edilen sıralı adımlardır.

##### !DİKKAT!
Burada önemli bir ayrım var:
- Algoritma: Problemin çözüm yolu.
- Program: Bu çözüm yolunun bir programlama diliyle kodlanmış hali.

## 2. Veri yapıları (Data Structures)
Verileri bilgisayar belleğinde düzenli şekilde saklamamızı ve bu veriler üzerinde işlem yapmamızı sağlayan yöntemdir.

- Tek bir veri yapısı yoktur çünkü her veri yapısı her iş için aynı derecede kullanışlı değildir.

## 3. Soyut Veri Türü (Abstract Data Type – ADT)
Bir veri yapısının hangi işlemleri yapabileceğini tanımlar; bu işlemlerin içeride nasıl gerçekleştirildiğiyle ilgilenmez.

##### NOT
- ADT: Ne yapılabilir?
- Veri yapısı: Bu işlemler nasıl organize edilip gerçekleştirilir?

#### Veri Türleri: 
### Array (Dizi):
Aynı türden veya belirli bir düzen içerisindeki verileri bir arada saklamak için kullanılan temel veri yapılarından biridir.

- Array'in önemli özelliklerinden biri, verilere indeks numaralarıyla ulaşabilmemizdir.

| Avantajları | 
| --- |
| İndeksle istediğimiz veriye hızlıca ulaşabiliriz. | 
| Verileri bir arada tutarız. | 
| Sıralı veri saklamak için kullanışlıdır. |

| Dezavantajları |
| --- |
| Klasik sabit boyutlu Array'de kapasite sınırlıdır. |
| Araya yeni bir eleman eklemek veya eleman silmek, diğer elemanların kaydırılmasını gerektirebilir. |

### Linked List (Bağlı Liste):
Array'de veriler sıralı şekilde tutulur. Linked List'te ise veriler düğümler (Node) şeklinde tutulur.

Her düğüm iki temel bilgi taşır:
1. Verinin kendisi (Data)
2. Bir sonraki düğümün adresi/referansı (Next)

#### Array ile Linked List arasındaki fark
Array'de elemanlara indeksle ulaşabiliriz.

Örneğin 3. elemana doğrudan ulaşabiliriz.

Linked List'te ise 3. elemana ulaşmak için ilk düğümden başlayıp sırayla ilerlememiz gerekir.

| Özellik | Array | Linked List |
| --- | --- | --- |
| İndeksle erişim| 	Hızlı O(1) | Yavaş O(n) |
| Araya ekleme | Kaydırma gerekebilir | Bağlantılar değiştirilir |
| Bellek | Genellikle ardışık | Farklı yerlerde olabilir |
| Yapı | Elemanlar | Düğümler |

- Linked List'in avantajı: Özellikle düğümün yeri biliniyorsa araya eleman eklemek veya silmek kolaydır. Diğer elemanları kaydırmak gerekmez.

- Dezavantajı: İstediğin elemana ulaşmak için düğümleri sırayla dolaşman gerekir. Ayrıca her düğüm için bağlantı bilgisi de saklanır.

### Stack (Yığın):
LIFO (Last In, First Out): Son giren, ilk çıkar.

- Stack'in temel işlemleri
| İşlem | Anlamı |
| --- | --- |
| Push | Stack'e eleman eklemek |
| Pop | En üstteki elemanı çıkarmak |
| Peek/Top | En üstteki elemanı çıkarmadan görmek |

### Queue (Kuyruk):
FIFO (First In, First Out): İlk giren, ilk çıkar.

- Queue'nun temel işlemleri
| İşlem | Anlamı |
| --- | --- |
| Enqueue | Kuyruğa eleman eklemek |
| Dequeue | Kuyruktan eleman çıkarmak |
| Front / Peek | İlk sıradaki elemanı görmek |

##### Stack ve Queue arasındaki fark

| Stack | Queue |
| --- | --- |
| LIFO | FIFO |
| Son giren ilk çıkar | İlk giren ilk çıkar |
| Push / Pop | Enqueue / Dequeue |
| Tabak yığını | İnsan kuyruğu |

### HashMap (Hash Map)
Verileri key (anahtar) ve value (değer) şeklinde saklayan bir veri yapısıdır.

- En önemli avantajı hızlı arama, ekleme ve silme işlemleridir.

#### Hash Function (Hash Fonksiyonu)
HashMap'in arkasında çalışan önemli bir mekanizma var: Hash Function.

Bu fonksiyon, verilen anahtarı kullanarak verinin saklanacağı konumu belirlemeye yardımcı olur.

## Big-O Notasyonu
Big-O, bir algoritmanın girdi miktarı arttıkça çalışma süresinin veya işlem sayısının nasıl büyüdüğünü anlamamızı sağlar.

#### Time Complexity (Zaman Karmaşıklığı)
Zaman karmaşıklığı, bir algoritmanın girdi miktarı arttıkça gerçekleştirdiği işlem sayısının nasıl değiştiğini ifade eder. 

##### !DİKKAT!
Big-O doğrudan saniye veya milisaniye ölçmez. Algoritmanın büyüme hızını ifade eder.

### O(1)
Sabit zamanlı işlem demektir.

Yani veri miktarı artsa bile işlem sayısı değişmez.

### O(n)
veri miktarı arttıkça işlem sayısı da aynı oranda artıyor.

Buna O(n) denir.

- Buradaki n, girdi miktarını temsil eder.

### O(n²) – Karesel Zaman
İki iç içe döngünün temsili işlem sayısı.

| Big-O | Anlamı | Örnek |
| O(1) | Sabit | İndeksle erişim |
| O(n) | Doğrusal | Tek döngü |
| O(n**2) | Karesel | İç içe iki döngü |

### O(log n) – Logaritmik Zaman
O(log n) = Her adımda problem büyüklüğünün belirli bir oranda küçülmesi.

## Recursion (Rekürsiyon)
Recursion, bir fonksiyonun kendi kendisini çağırmasıdır.

Yani bir fonksiyon çalışırken tekrar kendisini çalıştırabilir.

## Base Case (Temel Durum)
Base Case, fonksiyonun kendisini çağırmayı bırakacağı durma koşuludur.

##### NOT
Her recursion fonksiyonunda durma koşulu bulunmalıdır. Aksi takdirde fonksiyon sürekli kendisini çağırabilir.

## Recursion ve Loop (Döngü) farkı
Aynı işlemi hem döngüyle hem recursion ile yapabiliriz.

Temel fark:
- Loop: for veya while ile tekrar yapar.
- Recursion: Fonksiyon kendisini çağırarak tekrar yapar.
Recursion her zaman daha iyi değildir. Fazladan fonksiyon çağrıları ve bellek kullanımı oluşturabilir.

| Algoritma | Nasıl Çalışır? |
| --- | --- |
| Bubble Sort | Yan yana elemanları karşılaştırır, gerekirse yer değiştirir. |
| Selection Sort | En küçük elemanı bulup başa koyar. |
| Insertion Sort | Elemanı sıralı bölümde doğru yerine yerleştirir. |

- Üçünün de ortalama zaman karmaşıklığı O(n²).
