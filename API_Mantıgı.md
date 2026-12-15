## API Nedir?
API (Application Programming Interface), Türkçede Uygulama Programlama Arayüzü anlamına gelir.
- API, iki farklı yazılımın birbiriyle iletişim kurmasını ve veri alışverişi yapmasını sağlayan arayüzdür.

Burada üç önemli kavram var:

- Client (İstemci): İsteği yapan taraftır. Örneğimizde telefon uygulaması.
- Server (Sunucu): İstekleri karşılayan ve gerekli verileri sağlayan taraftır.
- API: Client ile Server arasındaki iletişimi sağlayan arayüzdür.

API, yazılımlar arasındaki iletişimin belirli kurallara göre yapılmasını sağladığı için doğrudan sunucuya bağlanmaz.

API'nin sağladığı temel avantajlar:
1. İletişim: Farklı yazılımlar birbirleriyle veri alışverişi yapabilir.
2. Kolaylık: Her uygulamanın bütün sistemleri sıfırdan geliştirmesi gerekmez.
3. Güvenlik ve kontrol: Sunucunun bütün iç yapısını açmadan belirli işlemlere izin verilebilir.
4. Yeniden kullanılabilirlik: Aynı API farklı uygulamalar tarafından kullanılabilir.

##### örnek:
bir alışveriş uygulaması ödeme işlemlerinde bir bankanın veya ödeme kuruluşunun API'sini kullanabilir.

Yani uygulama ödeme sisteminin nasıl çalıştığını baştan yazmak zorunda değildir.

## Client – Server – Request – Response
API konusunun temelinde bu dört kavram bulunur.
### Client (istemci)
Client, bir sunucudan hizmet veya veri talep eden taraftır.

Yani bir işlem yapmak isteyen uygulama veya cihazdır.

Örneğin:
- Telefonundaki Instagram uygulaması
- Bilgisayarındaki internet tarayıcısı
- Bir alışveriş sitesi
- Bir mobil bankacılık uygulaması

Bunların hepsi birer client olabilir.
### Server (sunucu)
Server, istemcilerden gelen istekleri karşılayan ve gerekli yanıtları gönderen taraftır.

Sunucu genellikle verileri saklar, işler ve istemcilerin taleplerine göre hizmet verir.

Client bir istekte bulunur, server ise bu isteği değerlendirir.

Örneğin Instagram'da:
- Kullanıcı bilgileri sunucuda tutulabilir.
- Fotoğraflar sunucularda saklanabilir.
- Gönderilerle ilgili bilgiler sunucudan alınabilir.

| Client | Server |
| --- | --- |
| İstek gönderir. | İsteği karşılar. |
| Veri talep eder. | Veri sağlar veya işlem yapar. |
| Telefon uygulaması olabilir. | Uzak veya yerel bilgisayar olabilir. |

### Request (İstek)
Request, client'ın server'a gönderdiği istektir.

Bir request içerisinde genellikle şu bilgiler bulunabilir:
- HTTP Method: Ne tür bir işlem yapmak istediğimiz.
- URL: Hangi adrese veya kaynağa istek gönderdiğimiz.
- Headers: İstekle ilgili ek bilgiler.
- Body: İstekle birlikte gönderilen veri (her istekte bulunmaz).

### Response (Yanıt)
Response, server'ın client'a gönderdiği yanıttır.

Response içerisinde genellikle:
- Status Code: İşlemin sonucunu belirten durum kodu.
- Headers: Yanıtla ilgili ek bilgiler.
- Body: Döndürülen veri veya mesaj.

## HTTP ve HTTP Metotları
### HTTP
HTTP, İngilizce Hypertext Transfer Protocol kelimelerinin kısaltmasıdır.

Türkçesi Hiper Metin Aktarım Protokolüdür.

Protokol, iki sistemin iletişim kurarken uyması gereken kurallar bütünüdür.

HTTP, client ve server arasındaki iletişimin nasıl gerçekleşeceğini belirleyen protokollerden biridir.

Örneğin:
- Client sunucuya bir istek gönderir.
- Sunucu isteği değerlendirir.
- Sunucu bir yanıt oluşturur.
- Yanıt client'a gönderilir.

Bu iletişim HTTP kurallarına göre gerçekleşebilir.

#### HTTP ve HTTPS arasındaki fark
İnternet sitelerinin adreslerinde genellikle iki farklı başlangıç görürsün:
- http://
- https://

HTTPS, HTTP'nin güvenli sürümüdür.

Aralarındaki temel fark:
- HTTP'de iletişim şifrelenmeden gerçekleşir.
- HTTPS'de iletişim TLS kullanılarak şifrelenir.

##### Not: 
HTTPS, verilerin her durumda güvenli olduğu anlamına gelmez. Sunucunun ve uygulamanın da güvenli tasarlanması gerekir.

### HTTP Metotları nedir?
Client, server'a istek gönderirken ne yapmak istediğini de belirtmelidir.

Örneğin:
- Kullanıcı bilgilerini görüntülemek istiyorum.
- Yeni bir kullanıcı oluşturmak istiyorum.
- Kullanıcı bilgilerini değiştirmek istiyorum.
- Kullanıcıyı silmek istiyorum.

Bu işlemlerin türünü belirtmek için HTTP metotları kullanılır.

|  |  |  |
| --- | --- | --- |
| GET | Veri getirme | Sunucudan veri almak için kullanılır. |
| POST | Yeni veri oluşturma | Sunucuya yeni bir veri göndermek için kullanılır. |
| PUT | Veri güncelleme | Bir kaynağı tamamen değiştirmek için kullanılır. |
| DELETE | Veri silme | Bir kaynağı silmek için kullanılır. |

#### GET - Veri getirme
GET, sunucudan mevcut bir veriyi almak için kullanılır.

###### DİKKAT
GET, veri okumak için kullanılır. Normal kullanımında sunucudaki veriyi değiştirmemelidir.

#### POST - Yeni veri oluşturma
POST, sunucuya yeni bir veri göndermek ve genellikle yeni bir kaynak oluşturmak için kullanılır.

Ancak bu sefer yalnızca adres yeterli değildir. Eklemek istediğimizin bilgilerini de göndermemiz gerekir.

#### PUT – Veri güncelleme
PUT, mevcut bir kaynağı tamamen değiştirmek için kullanılır.

###### DİKKAT
PUT genellikle kaynağın tamamını değiştirmek için kullanılır. Gönderilmeyen alanlar API'nin tasarımına göre kaybolabilir veya varsayılan değer alabilir.

Bir alanı kısmen değiştirmek için ise PATCH metodu kullanılır

#### DELETE – Veri silme
DELETE, sunucudaki belirli bir kaynağı silmek için kullanılır.

##### NOT
- GET ve DELETE genellikle Body olmadan kullanılır. 
- POST ve PUT ise çoğunlukla Body içerisinde veri taşır. Ancak HTTP standardı her metot için katı biçimde bu kuralı zorunlu kılmaz.

## JSON
JSON, İngilizce JavaScript Object Notation kelimelerinin kısaltmasıdır.

JSON, farklı yazılımlar arasında veri alışverişi yapmak için kullanılan, okunması ve yazılması kolay bir veri formatıdır.

## JSON'un temel veri türleri
JSON içerisinde farklı veri türleri kullanılabilir.

### 1.String (Metin)
- Metinsel verileri ifade eder. 
- Çift tırnak içerisinde yazılır.

### 2.Number (Sayı)
- Sayısal değerleri ifade eder.
- JSON'da tam sayılar ve ondalıklı sayılar için ayrı bir veri türü bulunmaz; ikisi de number olarak değerlendirilir.

### 3.Boolean (Mantıksal değer)
İki değer alabilir:
- true (doğru)
- false (yanlış)

### 4.Array (Dizi)
- Birden fazla değeri sıralı şekilde tutmak için kullanılır.
- Köşeli parantez [] ile oluşturulur.
- Array içerisinde string, number, boolean veya başka JSON yapıları bulunabilir.

### 5.Null (Boş değer)
- Bir değerin bulunmadığını veya bilinçli olarak boş bırakıldığını ifade eder.

## JSON içerisinde Object (Nesne) yapısı
- JSON'da {} süslü parantezler bir object (nesne) oluşturur.

### JSON sembolleri
|  |  |  |
| --- | --- | --- |
| [] | Array(Dizi) | Sıralı birden fazla değeri tutar. |
| : | iki nokta | Anahtar ile değer arasına konur. |
| , | virgül | Öğeleri birbirinden ayırır. |


#### DİKKAT
JSON ve Python Dictionary arasındaki ilişki:
| Python Dictionary | JSON |
| --- | --- |
| Python içerisinde kullanılır. | Farklı programlama dillerinde kullanılabilir. |
| Tek tırnak kullanılabilir. | String değerlerde çift tırnak zorunludur. |
| True, False, None kullanılır. | true, false, null kullanılır. |
| Python veri yapısıdır. | Metin tabanlı veri formatıdır. |

- Python'da JSON işlemleri için json isimli hazır bir modül bulunur. Bu modülü kullanarak Python dictionary yapısını JSON metnine dönüştürebiliriz.

- json.dumps() → Python verisi → JSON metni
- json.loads() → JSON metni → Python verisi

## JSON API içerisinde neden kullanılır?
- API iletişimi sağlayan arayüzdür.
- HTTP iletişim kurallarını belirleyen protokoldür.
- JSON veri alışverişinde kullanılan formattır.

## REST API Nedir?
REST, İngilizce Representational State Transfer kelimelerinin kısaltmasıdır.

REST, yazılımların internet üzerinden iletişim kurarken nasıl tasarlanabileceğini belirleyen bir mimari yaklaşımdır.

- REST, API tasarlanırken kullanılabilecek belirli kurallar ve prensipler sunar.
- REST API, REST prensiplerine uygun şekilde tasarlanmış bir API'dir.

## REST'in temel prensipleri
REST'in bazı temel prensipleri bulunur. Hepsinin matematiksel veya kodlama ağırlıklı olması gerekmiyor.

### 1. Client-Server ayrımı
İstemci ve sunucu birbirinden ayrı sorumluluklara sahiptir.
- Client kullanıcı arayüzünü ve kullanıcı etkileşimini yönetebilir.
- Server verileri ve iş mantığını yönetebilir.

Böylece iki taraf birbirinden bağımsız geliştirilebilir.

### 2. Stateless (Durumsuzluk)
Stateless, sunucunun her isteği kendi başına değerlendirebilmesi anlamına gelir.

Yani sunucu, önceki isteklerin hatırlanmasına güvenerek mevcut isteği işlemek zorunda değildir.

### 3. Cacheability (Önbelleğe Alınabilirlik)
azı yanıtlar geçici olarak önbelleğe alınabilir.

Önbellek (cache), daha önce alınmış verilerin tekrar kullanılmak üzere saklanmasıdır.

### 4. Uniform Interface (Tekdüze Arayüz)
API'nin kaynaklara erişmek ve işlem yapmak için tutarlı kurallar kullanmasıdır.

### 5. Layered System (Katmanlı Sistem)
Client ile server arasında farklı ara sistemler bulunabilir.

Örneğin bir istek önce güvenlik kontrolünden geçebilir, ardından başka bir sunucuya yönlendirilebilir.

Client bu ara katmanların tamamını bilmek zorunda değildir.

### 6. Code on Demand (İsteğe Bağlı Kod)
Sunucu gerektiğinde istemciye çalıştırılabilir kod gönderebilir. Bu prensip isteğe bağlıdır ve diğerlerinden farklı olarak her REST sisteminde bulunması gerekmez.

## Endpoint
Endpoint, bir API üzerinden belirli bir kaynağa veya işleme erişmek için kullanılan URL yoludur.

###### Örnek:
https://api.ornek.com/kitaplar

| bölüm | anlamı |
| --- | --- |
| https:// | İletişim protokolü |
| api.ornek.com | Sunucunun adresi |
| /kitaplar | Endpoint yolu |

###### NOT:
Endpoint ile URL aynı şey değildir.
- URL, kaynağın tam adresidir.
- Endpoint ise API içerisinde belirli bir erişim noktasıdır; genellikle URL'nin yol kısmı olarak ifade edilir.

## HTTP durum kodları
Bir istemci (client), sunucuya (server) istek gönderdiğinde sunucu bu isteğe bir cevap verir.

HTTP durum kodları, sunucunun isteğe nasıl karşılık verdiğini gösteren sayısal kodlardır.

Yani sunucu bize kabaca şunu söyler:
- İstek başarılı oldu mu?
- Bir sorun mu oluştu?
- İstenen kaynak bulunamadı mı?
- Yetkimiz olmadığı için mi işlem yapılmadı?

### Durum kodlarının grupları
| Kod aralığı | anlamı |
| --- | --- |
| 1xx | Bilgilendirme |
| 2xx | Başarılı |
| 3xx | Yönlendirme |
| 4xx | İstemci kaynaklı hata |
| 5xx | Sunucu kaynaklı hata |


| Kod |	Anlamı | Ne zaman kullanılır? |
| --- | --- | --- |
| 200 |	OK	| İstek başarılı. |
| 201 |	Created | Yeni kaynak oluşturuldu. |
| 204 | No Content | İşlem başarılı, cevap gövdesi yok. |
| 400 | Bad Request | İstek veya gönderilen veri hatalı. |
| 401 | Unauthorized | Kimlik doğrulaması gerekli veya başarısız. |
| 403 | Forbidden | İşlem için yetki yok. |
| 404 | Not Found | İstenen kaynak bulunamadı. |
| 500 | Internal Server Error | Sunucuda beklenmeyen hata oluştu. |
| 502 | Bad Gateway | Başka bir sunucudan geçersiz yanıt alındı. |
| 503 | Service Unavailable | Sunucu geçici olarak hizmet veremiyor. |
