# Teknik dayanaklar

Aşağıdaki bölümler özgün taslaktan alınmıştır. Örnek ID ve byte düzenlerinin durumu merkezi karar kaydında izlenir.

# 1. Projenin amacı ve genel vizyonu

Senden DDM (Dynamic Data Model) isimli, programlama dilinden, işletim sisteminden ve işlemci mimarisinden bağımsız, yüksek performanslı, genişletilebilir, dinamik bir binary veri standardı ve bu standart üzerine inşa edilen bir veritabanı teknolojisi tasarlamanı ve geliştirmeni istiyorum.

DDM yalnızca JSON'un binary alternatifi değildir. DDM, verinin mantıksal anlamını, veri tiplerini, fiziksel genişliğini, ilişkilerini, referanslarını, şemalarını, metadata'sını, gerektiğinde fonksiyonlarını ve farklı kullanım senaryolarına uygun depolama mimarilerini tanımlayan evrensel bir veri teknolojisi olmalıdır.

DDM'nin temel amacı aşağıdaki alanların ortak bir standart altında birleştirilebilmesidir:

- Genel amaçlı binary serialization.
- Dinamik ve arbitrary-precision veri tipleri.
- Şema tabanlı veri saklama.
- Yüksek yoğunluklu binary veri saklama.
- Satır tabanlı veri organizasyonu.
- Sütun tabanlı veri organizasyonu.
- Key-value depolama.
- Grafik ve nesne ilişkileri.
- Büyük binary dosyaların saklanması.
- Kalıcı indeksleme.
- Zaman serileri.
- Çok boyutlu sayısal veriler.
- Immutable veri ve snapshot sistemleri.
- Incremental değişiklikler.
- Lazy loading ve memory mapping.
- Fonksiyonların ve veri davranışlarının taşınabilmesi.
- Transaction destekleyen bağımsız bir veritabanı motoru.
- Bir dosyada birden fazla fiziksel veri mimarisinin kullanılabilmesi.

DDM farklı amaçlar için farklı fiziksel veri düzenleri kullanabilmelidir. Ancak bu fiziksel düzenlerin tamamı aynı mantıksal veri modeli, tip sistemi, binary standardı ve genişletilebilirlik kurallarına bağlı olmalıdır.

DDM'nin hafifliği, performansı, güvenliği, taşınabilirliği ve dinamikliği projenin temel öncelikleridir.

Herhangi bir mevcut serialization formatının tasarımını olduğu gibi kopyalama. Mevcut teknolojilerdeki başarılı yöntemlerden yararlanabilirsin; ancak DDM'nin özgün mimari kurallarına bağlı kal.

---


# 2. Projenin kapsamı

Bu proje aşağıdaki bağımsız bileşenleri kapsamalıdır:

1. DDM Specification
2. DDM Core
3. DDM Binary Reader
4. DDM Binary Writer
5. DDM Type System
6. DDM Registry System
7. DDM Schema System
8. DDM Reference System
9. DDM Encoding System
10. DDM Profile System
11. DDM Storage Layer
12. DDM Function System
13. DDM Runtime ve DDM-IR
14. DDM Analyzer
15. DDM Optimizer
16. DDM Converter
17. DDM Validator
18. DDM CLI
19. DDM Database Engine
20. DDM Query Language

Proje bağımsız olmalıdır. Herhangi bir mevcut uygulama veya uygulamaya özel veri modelleme kütüphanesi projenin zorunlu bağımlılığı olmamalıdır.

DDM standardı belirli bir programlama dilinin nesne modeline bağımlı olmamalıdır.

Referans implementasyonunda C++20 veya uygun olduğu takdirde daha güncel bir standart kullanılabilir. Ancak specification C++, Python, Rust veya herhangi bir başka dilin kendine özgü veri yapıları üzerinden tanımlanmamalıdır.

---


# 3. Değiştirilemez temel mimari kurallar

Aşağıdaki kurallar DDM'nin temel karakteristikleridir. Bunlar performans optimizasyonu veya geliştirme kolaylığı gerekçesiyle ortadan kaldırılmamalıdır.

## 3.1. Mantıksal veri tipi ile fiziksel genişlik bağımsızdır

DDM içerisinde aşağıdaki gibi ayrı mantıksal veri tipleri OLMAMALIDIR:

```text
INT8
INT16
INT32
INT64
INT128

UINT8
UINT16
UINT32
UINT64
UINT128
```

Bunların yerine yalnızca iki mantıksal integer tipi bulunmalıdır:

```text
INT
UINT
```

INT için tek bir Type ID, UINT için tek bir Type ID kullanılmalıdır.

Bir integer'ın kaç byte yer kapladığı Type ID tarafından belirlenmemelidir.

Örneğin:

```text
UINT, LENGTH = 1
UINT, LENGTH = 2
UINT, LENGTH = 3
UINT, LENGTH = 5
UINT, LENGTH = 17
UINT, LENGTH = 1000
```

Bunların tamamı aynı UINT tipidir.

Aynı kural INT için de geçerlidir.

Fiziksel byte uzunluğu, ilgili VALUE'nun LENGTH alanından veya ortak schema, block, column, array ya da section metadata'sından belirlenmelidir.

Genişliklerin yalnızca 1, 2, 4 ve 8 byte olması zorunlu değildir. 3, 5, 6, 7, 9, 11, 13 veya diğer geçerli genişlikler de desteklenmelidir.

## 3.2. Dinamik büyüme

DDM'nin temel amaçlarından biri sabit genişlikli integer sistemlerindeki temsil sınırlarının ortadan kaldırılmasıdır.

Örneğin:

```text
UINT
LENGTH = 1
VALUE = 255
```

Bu değere 1 eklendiğinde sonuç 0 olmamalıdır.

Doğru sonuç:

```text
UINT
LENGTH = 2
VALUE = 256
```

Veri tipinin kimliği değişmeden fiziksel genişlik büyüyebilmelidir.

Ancak LENGTH bilgisinin bulunması tek başına arithmetic overflow'u önlemez.

DDM Core ve Runtime:

- Checked arithmetic uygulamalıdır.
- Native integer işlemlerinde taşma kontrolü yapmalıdır.
- Gerektiğinde arbitrary-precision temsile geçmelidir.
- Sessiz truncation yapmamalıdır.
- Sessiz wraparound yapmamalıdır.
- Signed overflow oluşturmamalıdır.
- Geçersiz native type conversion işlemlerini reddetmelidir.

Performans amacıyla küçük integer'lar native işlemci tiplerinde tutulabilir. Bu tamamen implementasyon ayrıntısıdır; binary standardın mantıksal tip sistemini değiştirmemelidir.

## 3.3. Gereksiz metadata tekrarından kaçın

DDM'de bir VALUE'nun tipi daha önce belirlenmişse aynı TYPE bilgisi yeniden saklanmamalıdır.

Özellikle StandardDDM'de header içerisinde bir Field Registry bulunmalıdır.

Örneğin:

```text
Field ID 01:
    Name = name
    Type = STRING

Field ID 02:
    Name = age
    Type = UINT

Field ID 03:
    Name = scope
    Type = LIST
```

Body içerisinde bu alanlar şu şekilde saklanmalıdır:

```text
ID | LENGTH | VALUE
```

Aşağıdaki yapı, tipi önceden belirli standart field'lar için kullanılmamalıdır:

```text
ID | TYPE | LENGTH | VALUE
```

Çünkü ID zaten header'daki TYPE tanımına erişilmesini sağlar.

TYPE yalnızca mantıksal veri tipinin başka bir metadata üzerinden kesin olarak belirlenemediği durumlarda saklanmalıdır.

Örneğin:

```text
Heterogeneous list:

TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
```

Homogeneous list:

```text
COMMON_TYPE

LENGTH | VALUE
LENGTH | VALUE
LENGTH | VALUE
```

Homogeneous fixed-width list:

```text
COMMON_TYPE
COMMON_LENGTH

VALUE
VALUE
VALUE
```

DDM'nin genel metadata optimizasyonu şu prensibe dayanmalıdır:

**Bir bilgi üst seviyede güvenilir biçimde tanımlanmışsa alt seviyede gereksiz yere tekrar edilmemelidir.**

Bu prensip TYPE, LENGTH, FIELD_ID, SCHEMA_ID, ENCODING_ID ve diğer metadata alanlarına uygulanmalıdır.

## 3.4. LENGTH her zaman belirlenebilir olmalıdır

Her VALUE'nun fiziksel sınırı decoder tarafından kesin biçimde belirlenebilmelidir.

LENGTH doğrudan VALUE'dan önce bulunabilir veya aşağıdakilerden türetilebilir:

- Schema field width.
- Common element width.
- Column descriptor.
- Offset table.
- Slot descriptor.
- Block descriptor.
- Chunk descriptor.
- Fixed record layout.
- Bit-width descriptor.
- Encoding metadata.

Her VALUE için ayrı LENGTH saklanması zorunlu değildir. Ancak LENGTH hiçbir zaman belirsiz olmamalıdır.

## 3.5. Her VALUE için LENLEN kullanılmamalıdır

Genel binary sistem aşağıdaki şekilde tasarlanmamalıdır:

```text
ID | LENLEN | LEN | VALUE
```

LEN alanının kendisinin kaç byte ile saklandığı önceden header veya ilgili section descriptor içerisinde belirtilmelidir.

Örneğin:

```text
ID_WIDTH = 1
LENGTH_WIDTH = 2
```

Bu durumda standart field yapısı:

```text
ID:     1 byte
LENGTH: 2 byte
VALUE:  LENGTH byte
```

LENLEN gibi bir metadata'nın her VALUE için tekrar edilmesi yasaktır.

Belirli optimize edilmiş encoding'lerde kendini sonlandıran variable-length metadata kullanılabilir; ancak bu ayrı ve açıkça tanımlanmış bir encoding olmalıdır. Genel DDM sistemine zorunlu per-value LENLEN alanı eklenmemelidir.

---


# 4. DDM kavramsal katmanları

DDM mimarisini aşağıdaki bağımsız kavramlara ayır:

```text
DDM Specification
        |
        v
DDM Logical Data Model
        |
        v
DDM Type / Schema / Registry System
        |
        v
DDM Encoding System
        |
        v
DDM Physical Profiles
        |
        v
DDM Storage and Access Layer
        |
        +----------------------+
        |                      |
        v                      v
DDM Runtime               DDM Database
```

Aşağıdaki kavramlar birbirine karıştırılmamalıdır:

| Kavram | Sorumluluk |
|---|---|
| Type | Verinin mantıksal anlamı |
| Width | Verinin fiziksel byte genişliği |
| Encoding | Bir VALUE'nun fiziksel temsili |
| Profile | Verinin fiziksel organizasyonu |
| Codec | Binary veriye uygulanan dönüşüm |
| Schema | Mantıksal ve fiziksel alan kuralları |
| Storage semantics | Mutation, immutability, versioning |
| Access policy | Eager, lazy, mapped veya streaming erişim |
| Runtime | Fonksiyonlar ve yürütülebilir davranışlar |
| Database engine | Sorgulama, kalıcı storage ve transaction |

Örneğin:

```text
TYPE            = UINT
PROFILE         = COLUMNAR
ENCODING        = FRAME_OF_REFERENCE
WIDTH_POLICY    = BLOCK_ADAPTIVE
COMPRESSION     = ZSTD
ACCESS_POLICY   = LAZY
STORAGE_MODE    = IMMUTABLE
```

Bu kombinasyon yeni bir mantıksal veri tipi oluşturmamalıdır.

Bütün kombinasyonlar geçerli olmak zorunda değildir. Bir compatibility matrix aracılığıyla izin verilen kombinasyonlar belirlenmelidir.

---


# 5. Universal DDM Type System

DDM'nin standart ve özel veri tipleri için ortak bir Type Registry geliştir.

Type ID'leri veri tipinin anlamını belirtmelidir, fiziksel boyutunu değil.

## 5.1. Type ID grupları

Daha önce belirlenen şu sınıflandırmayı koru:

```text
0x0*  Basic types
0x1*  Dynamic / composite types
0x2*  Additional dynamic types, if required
Sonrası: Custom and extension types
```

Temel tip gruplarının ayrılması zorunludur.

Kesin sayısal ID tahsisleri specification aşamasında doğrulanmalıdır.

Başlangıç için aşağıdaki tabloyu değerlendir:

| Type ID | Name | Description |
|---|---|---|
| 0x00 | NULL | Değersizlik |
| 0x01 | BOOL | Boolean |
| 0x02 | INT | Signed arbitrary-precision integer |
| 0x03 | UINT | Unsigned arbitrary-precision integer |
| 0x04 | FLOAT | Floating-point |
| 0x05 | STRING | Encoded character sequence |
| 0x06 | BYTES | Raw binary |
| 0x07 | DECIMAL | Exact decimal number |
| 0x08 | TIMESTAMP | Temporal instant |
| 0x09 | DURATION | Temporal duration |
| 0x0A–0x0F | RESERVED | Gelecekteki temel tipler |
| 0x10 | RECORD | Field ID tabanlı nesne |
| 0x11 | LIST | Sıralı koleksiyon |
| 0x12 | MAP | Key-value koleksiyonu |
| 0x13 | SET | Benzersiz koleksiyon |
| 0x14 | TUPLE | Pozisyonel bileşik veri |
| 0x15 | REFERENCE | Object reference |
| 0x16 | FUNCTION_REF | Function reference |
| 0x17 | FUNCTION | Function definition |
| 0x18 | TENSOR | Multidimensional data |
| 0x19 | UNION | Alternatif tiplerden biri |
| 0x1A | EXTENSION | Genişletilebilir veri tanımı |

Bu tablo bir başlangıç önerisidir.

Her yeni tip için şu bilgiler belgelenmelidir:

- Mantıksal anlam.
- Geçerli VALUE encoding'leri.
- Minimum ve maksimum geçerli uzunluklar.
- Nullability.
- Canonical representation.
- Equality semantiği.
- Ordering semantiği.
- Hash semantiği.
- Referans veya nested data içerip içermediği.
- Farklı profillerle uyumluluğu.

## 5.2. INT encoding

INT için two's complement binary encoding değerlendirilmeli ve referans specification içerisinde kesin biçimde tanımlanmalıdır.

Önerilen başlangıç byte order little-endian'dır.

```text
Value       LENGTH       Binary

0           1            00
127         1            7F
128         2            80 00
255         2            FF 00
-1          1            FF
-128        1            80
-129        2            7F FF
-256        2            00 FF
```

Dinamik ve canonical encoding'de gereksiz sign-extension byte'ları kaldırılmalıdır.

Fixed-width encoding'de sign extension kullanılarak değer şemada belirlenen fiziksel genişliğe tamamlanmalıdır.

Signed integer karşılaştırması sıradan byte dizisi karşılaştırması üzerinden yapılmamalıdır.

## 5.3. UINT encoding

UINT unsigned binary integer olarak saklanmalıdır.

Örnek:

```text
0       -> 00
255     -> FF
256     -> 00 01
65536   -> 00 00 01
```

18.446.744.073.709.551.616 değeri:

```text
00 00 00 00 00 00 00 00 01
```

Bu değerin LENGTH bilgisi 9 byte'tır.

Canonical encoding'de gereksiz yüksek anlamlı sıfır byte'ları kaldırılmalıdır.

Sıfır değerinin canonical temsili açıkça belirlenmelidir. Başlangıç için 1 byte `00` önerilir.

Negatif bir INT değerinin UINT'e dönüştürülmesi sessizce gerçekleştirilmemelidir.

## 5.4. FLOAT encoding

FLOAT için farklı fiziksel genişlikleri ayrı mantıksal Type ID'leri olarak tanımlama.

Aşağıdaki gibi metadata kullan:

```text
TYPE = FLOAT
ENCODING = IEEE754
BYTE_LENGTH = 4
```

veya:

```text
TYPE = FLOAT
ENCODING = IEEE754
BYTE_LENGTH = 8
```

FLOAT değerlerinin uzunluğu tek başına bütün floating-point semantiğini belirlemek için yeterli olmayabilir.

Şunları açıkça tanımla:

- Exponent ve mantissa düzeni.
- IEEE 754 uyumluluğu.
- NaN.
- Infinity.
- Signed zero.
- Subnormal değerler.
- Precision.
- Rounding policy.
- Canonical NaN policy.
- Alternatif yüksek hassasiyetli floating-point encoding'ler.

FLOAT'un dinamik genişlikli olması her işlemin otomatik ve kayıpsız hassasiyet artışıyla sonuçlanacağı anlamına gelmez. Arithmetic precision policy ayrıca tanımlanmalıdır.

## 5.5. DECIMAL encoding

DECIMAL, özellikle exact decimal arithmetic gereken sistemler için kullanılmalıdır.

Örnek mantıksal temsil:

```text
VALUE = COEFFICIENT × 10^EXPONENT
```

Örneğin:

```text
12.345
COEFFICIENT = 12345
EXPONENT = -3
```

Coefficient ve exponent arbitrary-precision INT kullanabilmelidir.

Şunları belirle:

- Scale.
- Precision.
- Canonical trailing-zero policy.
- Exact equality.
- Representation-preserving equality.
- Rounding mode.
- Overflow ve kaynak sınırları.

DECIMAL ve FLOAT farklı mantıksal tiplerdir.

## 5.6. STRING encoding

STRING için varsayılan metin encoding'i UTF-8 olarak değerlendirilmeli ve specification içerisinde belirlenmelidir.

LENGTH Unicode karakter sayısını değil encoded byte sayısını belirtmelidir.

Örnekler:

```text
Ali       = 3 bytes
YoungLion = 9 bytes
Çağ       = 5 bytes
🦁        = 4 bytes
```

STRING içerisinde `00` byte'ı bulunabilir. Null-terminated string mantığı genel DDM storage sisteminde kullanılmamalıdır.

Geçersiz UTF-8 verileri açıkça reddedilmeli veya specification'da tanımlanmış ayrı bir validation politikası kullanılmalıdır.

Unicode normalization otomatik ve sessiz bir veri değişimine neden olmamalıdır.

STRING equality ve collation kuralları veritabanı katmanında ayrıca tanımlanmalıdır.

## 5.7. NULL, MISSING ve EMPTY

Aşağıdaki durumlar birbirinden farklı olmalıdır:

```text
NULL
MISSING
EMPTY_STRING
EMPTY_LIST
EMPTY_MAP
ZERO
FALSE
```

Örneğin:

```text
NULL               -> TYPE NULL, LEN 0
Empty STRING       -> TYPE STRING, LEN 0
UINT zero          -> TYPE UINT, LEN 1, VALUE 00
```

Schema alanının mevcut olmaması ile mevcut olup NULL değer taşıması birbirinden ayrılmalıdır.

Gerekirse presence bitmap ve validity bitmap birlikte kullanılmalıdır.

---


# 6. Universal DDM File Header

Her DDM dosyası, okuyucunun dosya hakkında önceden bilgi sahibi olmadan formatı tanıyabilmesine olanak veren ortak bir bootstrap header ile başlamalıdır.

Header aşağıdaki bilgileri sağlamalıdır:

```text
Magic
Specification version
Profile ID
Profile version
Feature flags
Root mode
Byte order
ID width
TYPE width
LENGTH width
REFERENCE width
OFFSET width
Header length
Section directory information
Registry descriptors
Required feature information
Optional extensions
```

Her dosyada gereksiz bütün metadata alanlarını zorunlu tutma. Küçük dosyalar için minimal header, gelişmiş dosyalar için genişletilebilir header kullanılabilmelidir.

## 6.1. Bootstrap header

Decoder değişken genişlikli metadata'yı okumadan önce gerekli width bilgilerini öğrenebilmelidir.

Bu nedenle başlangıç header'ının belirli alanları sabit ve önceden tanımlanmış olmalıdır.

Örnek başlangıç taslağı:

```text
Offset  Size  Field

0       4     Magic
4       1     Major version
5       1     Minor version
6       1     Profile ID
7       1     Base flags
8       1     ID_WIDTH
9       1     TYPE_WIDTH
10      1     LENGTH_WIDTH
11      1     REF_WIDTH
12      1     OFFSET_WIDTH
13      1     Root / options
14      2     Header length
```

Toplam başlangıç boyutu: 16 byte.

Örnek:

```text
44 44 4D 00
01 00
01
00
01 01 02 01 02
00
10 00
```

Bu yalnızca taslak bir bootstrap düzenidir. Nihai specification hazırlanırken aşağıdakiler değerlendirilmelidir:

- Genişletilmiş Profile ID desteği.
- Profile version.
- Büyük header desteği.
- Header checksum.
- Required ve optional feature ayrımı.
- Registry offsetleri.
- Section directory offseti.
- Metadata namespace'leri.
- Header extension framing.

16 byte ile sınırlı olmak zorunlu değildir. Ancak gereksiz header overhead'inden kaçın.

## 6.2. Metadata width sistemi

Aşağıdaki genişlikler birbirinden bağımsız olmalıdır:

```text
ID_WIDTH
TYPE_WIDTH
LENGTH_WIDTH
REF_WIDTH
OFFSET_WIDTH
```

Gerektiğinde aşağıdaki ilave width kategorileri tanımlanabilir:

```text
COUNT_WIDTH
SCHEMA_ID_WIDTH
PROFILE_ID_WIDTH
FUNCTION_ID_WIDTH
PAGE_ID_WIDTH
TRANSACTION_ID_WIDTH
SEQUENCE_WIDTH
```

Ancak gereksiz şekilde her metadata kategorisine ayrı bir width ekleme. Ortak width kullanılması anlamlı ve güvenli ise aynı width kullanılabilir.

Metadata genişlikleri 1, 2, 3, 4, 5, 6, 8 ve diğer geçerli byte uzunluklarına sahip olabilir.

Örnek:

```text
ID_WIDTH = 1
TYPE_WIDTH = 1
LENGTH_WIDTH = 3
REF_WIDTH = 5
OFFSET_WIDTH = 6
```

TYPE_WIDTH ile VALUE'nun genişliği birbirine karıştırılmamalıdır.

LENGTH_WIDTH ile gerçek LENGTH de birbirinden bağımsız kavramlardır.

## 6.3. Section-specific metadata

ContainerDDM veya segment tabanlı DDM dosyalarında her section kendi metadata genişliklerine sahip olabilmelidir.

Örnek:

```text
Global Header
    Default ID_WIDTH = 2
    Default LENGTH_WIDTH = 4

Section 01
    Profile = STANDARD
    ID_WIDTH = 1
    LENGTH_WIDTH = 2

Section 02
    Profile = COLUMNAR
    ID_WIDTH = 2
    LENGTH_WIDTH = 3

Section 03
    Profile = BLOB
    OFFSET_WIDTH = 8
    LENGTH_WIDTH = 6
```

Section override, global header'ı geçersiz veya belirsiz hale getirmemelidir.

Metadata inheritance kuralları açık olmalıdır.

---


# 7. Registry System

DDM içerisinde aynı metadata'nın sürekli tekrar edilmesini önlemek için registry sistemi oluştur.

Aşağıdaki registry kategorilerini değerlendir:

```text
Field Registry
Type Registry
Schema Registry
Object Registry
Reference Registry
Function Registry
Dependency Registry
Encoding Registry
Profile Registry
Codec Registry
Resource Registry
```

Küçük ve basit dosyaların bütün registry'leri içermesi zorunlu olmamalıdır.

Sadece kullanılan registry'ler bulunmalıdır.

## 7.1. Field Registry

Field Registry, field ID ile field name ve field type arasında ilişki kurar.

Örnek:

```text
ID  NAME        TYPE

01  name        STRING
02  age         UINT
03  scope       LIST
04  permissions LIST
05  account     RECORD
```

Field Registry ayrıca aşağıdaki opsiyonel metadata'yı taşıyabilmelidir:

```text
Nullable
Optional
Default value
Logical constraints
Child schema reference
Container mode
Common element type
Allowed types
Preferred encoding
Field aliases
Version metadata
```

Her field için bunların tamamı zorunlu tutulmamalıdır.

Field ID ile Field Type ilişkisinin tanımlı olduğu durumlarda body içerisinde TYPE bulunmamalıdır.

Registry scope mekanizması oluştur:

- Dosya genelindeki field registry.
- Section-local registry.
- Schema-local registry.
- Nested record context.
- Registry inheritance ve override.

Örneğin iki farklı record schema'sında ID 01 farklı field'ları ifade edebilir. Bu durum decoder tarafından context üzerinden çözülebilmelidir.

Registry çakışmaları, geçersiz ID'ler ve duplicate field tanımları doğrulanmalıdır.

## 7.2. Type Registry

Custom type'lar kendi mantıksal tanımlarına sahip olmalıdır.

Örnek:

```text
Custom type: Color

Fields:
    red   UINT
    green UINT
    blue  UINT
    alpha UINT
```

Fiziksel genişlik:

```text
red:   1 byte
green: 1 byte
blue:  1 byte
alpha: 1 byte
```

Color değerinin her bileşeni aynı standart UINT tipini kullanır.

Custom type için şunlar tanımlanabilmelidir:

- Stable type identity.
- Type namespace.
- Type version.
- Base representation.
- Schema.
- Constraints.
- Validation.
- Canonical representation.
- Serialization behavior.
- Optional function references.
- Optional dependency metadata.

Custom type ID'lerinin fiziksel genişliği header tarafından desteklenmelidir.

Global built-in ID'ler ile dosya-local custom ID'lerin çakışması engellenmelidir.

## 7.3. Schema Registry

Schema Registry tekrar kullanılan record ve collection yapılarının tanımlanmasını sağlar.

Bir schema aşağıdaki bilgileri içerebilir:

```text
SCHEMA_ID
SCHEMA_VERSION
FIELD_COUNT

For each field:
    FIELD_ID
    LOGICAL_TYPE or FIELD_REGISTRY_REF
    REQUIRED / OPTIONAL
    NULLABLE
    DEFAULT_VALUE
    ENCODING
    WIDTH
    WIDTH_POLICY
    CONSTRAINTS
```

Eğer TYPE zaten Field Registry üzerinden kesin olarak biliniyorsa schema içerisinde tekrar saklanmasına gerek yoktur.

Mantıksal schema ile fiziksel layout schema birbirinden ayrılabilmelidir.

## 7.4. Object ve Reference Registry

Reference sistemi native memory pointer kullanmamalıdır.

Referanslar aşağıdaki yöntemlerle çözülebilir:

- Object ID.
- Section ID + Object ID.
- Page ID + Slot ID.
- Content hash.
- Relative offset.
- External resource identity.

Fiziksel offset ve mantıksal Object ID aynı kavram değildir.

Object relocation işlemi mantıksal referansların bozulmasına neden olmamalıdır.

Dangling reference, invalid reference, duplicate object ID ve cyclic reference durumları ayrı ayrı yönetilmelidir.

---


# 8. StandardDDM root modes

StandardDDM yalnızca key-value record köklerine sahip olmamalıdır.

Daha önce belirlenen üç root mode desteklenmelidir.

## 8.1. Field root

Root yalnızca field'lardan oluşur.

```text
ROOT_MODE = FIELD

BODY:
    FIELD_COUNT

    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
```

TYPE header'dan alınır.

## 8.2. List root

Root doğrudan bir liste olabilir.

```text
ROOT_MODE = LIST

BODY:
    LIST_DESCRIPTOR
    LIST_PAYLOAD
```

Bir liste heterojen veya homojen olabilir.

Heterogeneous list:

```text
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
TYPE | LENGTH | VALUE
```

Homogeneous variable-width list:

```text
COMMON_TYPE
COUNT

LENGTH | VALUE
LENGTH | VALUE
LENGTH | VALUE
```

Homogeneous fixed-width list:

```text
COMMON_TYPE
COMMON_WIDTH
COUNT

VALUE
VALUE
VALUE
```

Ortak descriptor içerisinde bulunan TYPE ve LENGTH tekrar edilmemelidir.

## 8.3. Mixed root

Root hem field hem de liste içeriği taşıyabilmelidir.

```text
ROOT_MODE = MIXED

FIELD_SECTION
LIST_SECTION
```

Her bölüm kendi count, length ve gerekli descriptor bilgisine sahip olmalıdır.

Field ve list item'ların hangi sırada geldiğinin anlamlı olduğu senaryolar için ayrı ordered mixed layout değerlendirilebilir.

Ancak ordered mixed layout kullanılıyorsa field ile list item'ın nasıl ayırt edileceği kesin olarak tanımlanmalıdır.

Decoder tahmin ederek parse yapmamalıdır.

## 8.4. Nested containers

DDM aşağıdaki gibi nested yapıları desteklemelidir:

```text
RECORD
    LIST
        UINT
        STRING
        LIST
            BOOL
            MAP
            TUPLE
        RECORD
            REFERENCE
```

Her nested container kendi sınırlarına ve gerekli type context'ine sahip olmalıdır.

Bir RECORD içindeki field'ın TYPE bilgisi registry'den alınabilir.

Bir LIST içindeki elemanın TYPE bilgisi ortak element descriptor'dan veya heterojen item metadata'sından alınabilir.

Bir MAP içerisinde key type ve value type ayrı ayrı homojen veya heterojen olabilir.

Bir TUPLE içerisinde her pozisyonun tipi schema tarafından belirlenebiliyorsa TYPE tekrarına gerek yoktur.

---


# 13. DDM Encoding Registry

Encoding ID ve Type ID kesinlikle birbirinden ayrılmalıdır.

Aşağıdaki encoding yöntemlerini değerlendir ve yeniden kullanılabilir bir encoding library oluştur:

| Encoding | Amaç |
|---|---|
| RAW | Temel binary temsil |
| FIXED_WIDTH | Sabit element genişliği |
| VARIABLE_WIDTH | Dinamik element genişliği |
| INLINE_LENGTH | VALUE öncesinde LENGTH |
| OFFSET_TABLE | Offset tablosu |
| WIDTH_TABLE | Uzunluk tablosu |
| DICTIONARY | Tekrar eden değerler |
| RLE | Run-length encoding |
| DELTA | Değer farkları |
| DELTA_OF_DELTA | Farkların farkı |
| BITPACK | Bit seviyesinde encoding |
| BITMAP | Presence ve validity |
| SPARSE | Seyrek veri |
| PREFIX | Ortak prefix |
| FRONT_CODING | Sıralı string optimizasyonu |
| ZIGZAG | Signed integer transformation |
| VARINT | Değişken uzunluklu sayı encoding'i |
| BLOCK_ADAPTIVE | Block-specific width |
| FIXED_CAPACITY | Genişlemeye uygun slot |
| OVERFLOW_REF | External value reference |
| CHUNKED | Chunk-based storage |
| SMALL_INLINE | Inline small value |
| TILED | Tile-based storage |
| FRAME_OF_REFERENCE | Common numeric base |
| CANONICAL | Deterministik representation |

Bazıları encoding, bazıları layout stratejisi, bazıları metadata ve transformation tekniğidir.

Nihai registry tasarımında bunları doğru kategorilere ayır.

Encoding kombinasyonları desteklenebilir.

Örneğin:

```text
UINT
    -> FRAME_OF_REFERENCE
    -> BITPACK
    -> COMPRESSION
```

veya:

```text
STRING
    -> DICTIONARY
    -> RLE
    -> COMPRESSION
```

Decode sırası kesin ve doğrulanabilir olmalıdır.

Global Encoding ID'leri ile profile-local encoding ID'leri çakışmamalıdır.

---


# 14. DDM Physical Profiles

DDM en az aşağıdaki yirmi mimariyi kullanıcıya sunabilecek şekilde tasarlanmalıdır.

Bunların hepsinin ayrı ve birbirinden bağımsız binary decoder olması zorunlu değildir.

Bazıları gerçek physical layout, bazıları birleşik storage profile, bazıları storage semantics veya access policy olabilir.

Ancak her birinin kullanım amacı ve binary davranışı tanımlanmalıdır.

| Profile | Önerilen ID |
|---|---|
| StandardDDM | 0x01 |
| SchemaDDM | 0x02 |
| PackedDDM | 0x03 |
| RowPageDDM | 0x04 |
| ColumnarDDM | 0x05 |
| KeyValueDDM | 0x06 |
| IndexDDM | 0x07 |
| SortedRunDDM | 0x08 |
| JournalDDM | 0x09 |
| EventDDM | 0x0A |
| GraphDDM | 0x0B |
| ImmutableDDM | 0x0C |
| DeltaDDM | 0x0D |
| LazyDDM | 0x0E |
| MappedDDM | 0x0F |
| BlobDDM | 0x10 |
| SparseDDM | 0x11 |
| TimeSeriesDDM | 0x12 |
| TensorDDM | 0x13 |
| ContainerDDM | 0x14 |

Bu Profile ID tahsisleri taslaktır.

Profile ID ile Type ID aynı namespace içerisinde değildir.

Her profil için aşağıdakiler hazırlanmalıdır:

- Specification.
- Binary grammar.
- Header ve descriptor.
- Hexadecimal örnek.
- Okuma algoritması.
- Yazma algoritması.
- Mutation algoritması.
- Overflow davranışı.
- Validation kuralları.
- Random access özellikleri.
- Memory consumption.
- Compatibility.
- Benchmark.
- Avantaj ve dezavantajlar.
- Gerçek kullanım senaryoları.

---


# 34. ContainerDDM

ContainerDDM bütün DDM mimarilerini bir dosya içerisinde birleştirmelidir.

```text
UNIVERSAL HEADER
SECTION DIRECTORY
REGISTRIES

SECTION 01 -> StandardDDM
SECTION 02 -> SchemaDDM
SECTION 03 -> PackedDDM
SECTION 04 -> ColumnarDDM
SECTION 05 -> BlobDDM
SECTION 06 -> IndexDDM
SECTION 07 -> GraphDDM
SECTION 08 -> JournalDDM
```

Section descriptor aşağıdaki bilgileri içerebilir:

```text
SECTION_ID
PROFILE_ID
PROFILE_VERSION
FLAGS
OFFSET
STORED_LENGTH
LOGICAL_LENGTH
WIDTH_CONFIGURATION
ENCODING_REFERENCE
CODEC_REFERENCE
REGISTRY_REFERENCE
CHECKSUM
```

Küçük section'lar için minimal descriptor kullanılabilmelidir.

Basitleştirilmiş iki section örneği:

```text
SECTION_COUNT:
02 00

DIRECTORY:
01 01 0E 00 06 00
02 03 14 00 08 00
```

Section 01 StandardDDM payload:

```text
01 00
01 01 00 14
```

Boyut 6 byte. Field 01'in UINT olduğu registry'den bilinmektedir.

Section 02 PackedDDM payload:

```text
03
01 00
03 00
01 02 03
```

Boyut 8 byte.

Directory offsetleri container payload başlangıcına göredir.

Container payload toplam boyutu:

```text
2 + 12 + 6 + 8 = 28 bytes
```

ContainerDDM aşağıdaki özellikleri desteklemelidir:

- Independent section access.
- Section-local width configuration.
- Section-local registries.
- Shared registries.
- Cross-section references.
- Section replacement.
- Section append.
- Section compression.
- Section encryption.
- Section checksum.
- Nested containers, güvenli sınırlar dahilinde.
- Unknown optional section skipping.
- Required section validation.
- Lazy access.
- Streaming.
- Footer directory veya front directory seçenekleri.
- Crash-safe root publication.

Cross-section references, section relocation sonrasında bozulmamalıdır.

---


# 35. Profile, storage semantics ve access policy ayrımı

Yirmi profil kullanıcıya anlamlı mimari seçenekler olarak sunulmalıdır.

Ancak çekirdek tasarımda bağımsız ve tekrar kullanılabilir katmanlar kullanılmalıdır.

Örneğin:

```text
Physical Profile = COLUMNAR

Storage Semantics = IMMUTABLE

Access Policy = MAPPED

Encoding = BLOCK_ADAPTIVE

Compression = NONE
```

Aşağıdaki birleşimler mümkün olabilmelidir:

```text
GraphDDM + Immutable
PackedDDM + Mapped
ColumnarDDM + Lazy
SchemaDDM + Compressed
RowPageDDM + Checksummed
BlobDDM + Encrypted
SortedRunDDM + Immutable
ContainerDDM + Versioned
```

Her kombinasyon için yeni Profile ID oluşturma.

Profile preset sistemi oluşturulabilir.

Preset, birden fazla bağımsız konfigürasyonun hazır kombinasyonu olabilir.

---


# 39. DDM Compression, Encryption ve Integrity

Compression, encryption ve integrity işlemleri mantıksal Type ID'den bağımsız olmalıdır.

Örnek:

```text
TYPE = STRING
ENCODING = DICTIONARY
COMPRESSION = ZSTD
ENCRYPTION = NONE
```

Codec registry oluştur.

Compression için uygun algoritmaları değerlendir:

```text
NONE
LZ4
ZSTD
DEFLATE
```

Bunların tamamı zorunlu runtime dependency olmak zorunda değildir.

Basit DDM Core sıkıştırma olmadan çalışabilmelidir.

Her compressed block:

```text
STORED_LENGTH
LOGICAL_LENGTH
COMPRESSION_CODEC
CODEC_PARAMETERS
```

taşımalıdır.

Encrypted block'lar authenticated encryption kullanmalıdır.

Key management dosya formatından bağımsız güvenlik politikalarına sahip olmalıdır.

Nonce uniqueness ve authentication tag doğrulaması sağlanmalıdır.

Checksum ile cryptographic authentication birbirine karıştırılmamalıdır.

Desteklenebilecek integrity yöntemleri:

```text
CRC32C
Cryptographic hash
Authenticated encryption
Digital signature
Merkle root
```

Checksum yalnızca bozulma tespitinde kullanılabilir; saldırgana karşı authentication garantisi vermez.

---


# 40. Canonical Encoding

DDM aynı mantıksal VALUE'nun deterministik bir representation'a dönüştürülmesini sağlayabilmelidir.

Canonical encoding aşağıdaki alanlarda kullanılır:

```text
Content hash
Deduplication
Unique index
Digital signature
Deterministic serialization
Cross-platform equality
```

Canonical kurallar:

- Minimal integer representation.
- Signed integer sign-extension policy.
- Deterministic field order, order-insensitive record'larda.
- Map key ordering.
- Set element ordering.
- NaN canonicalization policy.
- Signed zero policy.
- DECIMAL trailing-zero policy.
- String normalization policy.
- Registry identity.
- Custom type identity.

Referans içeren cyclic graph'ların canonical hashing işlemi ayrı tasarım gerektirir.

Bütün graph'ların sıradan recursive hash ile güvenli şekilde hash'lenebileceğini varsayma.

Canonical logical hash ile physical binary hash ayrı tutulmalıdır.

---


# 62. Compatibility ve versioning

Aşağıdaki version kategorilerini ayrı tut:

```text
Specification version
Profile version
Schema version
Physical layout version
Encoding version
Runtime version
Database format version
```

Yeni optional özellik eski reader tarafından güvenli biçimde atlanabilmelidir.

Unknown required feature durumunda reader işlemi reddetmelidir.

Yeni Type ID bilinmiyorsa davranış specification tarafından tanımlanmalıdır.

Gerektiğinde bilinmeyen VALUE opaque bytes olarak korunabilir; ancak uygulamanın bunu doğru şekilde yorumladığı iddia edilmemelidir.

Converter bilinmeyen alanları sessizce silmemelidir.

Registry extension'lar açık framing ve length bilgisi taşımalıdır.

Reserved ID'ler amaç dışı kullanılmamalıdır.

---


# 68. Specification yazım kuralları

Specification içerisinde kesin kurallar ile implementasyon önerilerini birbirinden ayır.

Uygun yerlerde normatif ifadeler kullan:

```text
MUST
MUST NOT
SHOULD
SHOULD NOT
MAY
```

Her binary yapının grameri açık olmalıdır.

Her field için:

```text
Name
Offset or position
Width
Data interpretation
Byte order
Required or optional
Default
Validation rules
Compatibility behavior
```

belirtilmelidir.

Her profile ait binary grammar bağımsız olarak anlaşılabilmelidir.

Örnek hex dump'ların tamamı gerçek test vector'larına dönüştürülmelidir.

Bir LENGTH'in byte sayısı mı, element count mu, stored size mı veya logical size mı olduğu kesin olarak belirtilmelidir.

Bir OFFSET'in file-relative, section-relative, block-relative veya payload-relative olduğu belirtilmelidir.

Belirsiz binary grammar kabul edilmemelidir.

---


# 69. Mimari kararların değerlendirilmesi

Geliştirmeye başlamadan önce bütün prompt'u analiz et.

Aşağıdaki sorulara cevap veren bir architecture decision report hazırla:

1. Hangi kurallar DDM'nin değiştirilemez temel kararlarıdır?
2. Hangi alanlar henüz specification önerisidir?
3. Hangi metadata'lar gereksiz tekrar oluşturuyor?
4. Hangi profile'lar gerçek fiziksel layout?
5. Hangileri storage semantics?
6. Hangileri access policy?
7. Hangileri reusable encoding?
8. Hangi binary örneklerde ek framing gerekiyor?
9. Hangi registry'ler birleştirilebilir?
10. Hangi registry'lerin ayrı namespace'e ihtiyacı var?
11. Hangi özellikler ilk sürüm için gereksiz karmaşıklık oluşturuyor?
12. Hangi özelliklerin specification'ı ilk aşamada belirlenmeli?
13. Hangi özellikler daha sonraya bırakılabilir?
14. Hangi profile dönüşümleri kayıpsızdır?
15. Hangi kombinasyonlar geçersizdir?
16. Hangi security ve compatibility riskleri mevcut?
17. Hangi test vector'ları minimum conformance için gereklidir?

Temel kullanıcı kararlarını değiştirmeden geliştirme önerileri sun.

Gereksiz tasarım unsurlarını yalnızca açıklama yaparak sadeleştir. Dinamik tip sistemini veya header'dan TYPE çıkarımı prensibini kaldırma.

---


# 71. DDM'nin temel tasarım manifestosu

DDM'nin nihai sistemi aşağıdaki ilkelere uymalıdır:

**Birinci ilke:** Veri tipi, fiziksel byte genişliğinden bağımsızdır.

**İkinci ilke:** INT ve UINT ayrı genişlikler nedeniyle yeni Type ID'lerine bölünmez.

**Üçüncü ilke:** TYPE bilgisi yalnızca gerekli olduğu yerde saklanır.

**Dördüncü ilke:** Field ID'nin tipi header'da belirliyse standart field encoding yalnızca ID, LENGTH ve VALUE içerir.

**Beşinci ilke:** Homogeneous collection'larda TYPE ortak metadata üzerinden belirlenir.

**Altıncı ilke:** Fixed-width collection'larda TYPE ve LENGTH item başına tekrar edilmez.

**Yedinci ilke:** LENGTH her durumda güvenilir biçimde belirlenebilir.

**Sekizinci ilke:** Per-value LENLEN genel sisteme eklenmez.

**Dokuzuncu ilke:** Header ve section descriptor'ları metadata genişliklerini belirler.

**Onuncu ilke:** Mantıksal veri modeli fiziksel depolama mimarisinden bağımsızdır.

**On birinci ilke:** Farklı DDM profilleri aynı mantıksal tip sistemini kullanır.

**On ikinci ilke:** Bir DDM dosyası birden fazla DDM profili içerebilir.

**On üçüncü ilke:** Veri büyüdüğünde güvenli growth, relocation, overflow storage veya açık hata uygulanır.

**On dördüncü ilke:** Silent overflow, truncation ve wraparound kabul edilmez.

**On beşinci ilke:** Referanslar programlama dili ve native memory adresinden bağımsızdır.

**On altıncı ilke:** Fonksiyonlar açık ve doğrulanabilir metadata ile taşınabilir.

**On yedinci ilke:** Dosya açmak fonksiyon çalıştırmak anlamına gelmez.

**On sekizinci ilke:** DDM DB tek bir fiziksel storage engine ile sınırlı değildir.

**On dokuzuncu ilke:** Database transaction, recovery ve index consistency gerçek mekanizmalarla sağlanmalıdır.

**Yirminci ilke:** Performans, güvenlik, hafiflik, genişletilebilirlik ve veri bütünlüğü temel mühendislik hedefleridir.

---

Bu specification taslağını temel alarak DDM'yi yalnızca bir binary serialization kütüphanesi değil, farklı veri tipleri, encoding yöntemleri, storage profile'ları, referanslar, fonksiyonlar ve database engine'leri ortak bir standarda bağlayan bağımsız, uzun vadeli ve genişletilebilir bir veri teknolojisi olarak tasarla.

Önce mevcut tasarımı eleştirel olarak incele, teknik belirsizlikleri belirle, eksik binary kurallarını tamamla ve normatif specification'ı hazırla. Daha sonra mimariyi aşamalı olarak implemente et.

Temel DDM kurallarından taviz verme. Bunun dışında daha performanslı, daha hafif, daha güvenli veya daha genişletilebilir teknik çözümler bulursan bunları gerekçeleri, alternatifleri ve sonuçlarıyla birlikte değerlendir.
