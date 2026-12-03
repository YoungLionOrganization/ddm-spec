# DDM — Dynamic Data Model
## Universal Binary Data Format, Storage Architecture, Runtime and Database Engine
### Master Architecture, Specification and Engineering Prompt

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

# 9. StandardDDM tam binary örneği

Aşağıdaki binary örneğini temel test vector'larından biri olarak değerlendir.

Mantıksal veri:

```text
name  = "Ali"
age   = 20
scope = "read"
```

Registry:

```text
01 = name,  STRING
02 = age,   UINT
03 = scope, STRING
```

Bu örnekte:

```text
ID_WIDTH = 1
TYPE_WIDTH = 1
LENGTH_WIDTH = 2
REF_WIDTH = 1
OFFSET_WIDTH = 2
BYTE_ORDER = LITTLE_ENDIAN
```

Minimal registry entry düzeni:

```text
FIELD_ID | TYPE_ID | NAME_LENGTH | NAME_BYTES
```

Registry binary:

```text
03 00

01 05 04 00 6E 61 6D 65
02 03 03 00 61 67 65
03 05 05 00 73 63 6F 70 65
```

Registry count dahil boyut 26 byte'tır.

Örnek 16 byte bootstrap header ile birlikte header boyutu:

```text
16 + 26 = 42 bytes
```

Header length:

```text
2A 00
```

Body:

```text
03 00

01 03 00 41 6C 69
02 01 00 14
03 04 00 72 65 61 64
```

Body içerisinde hiçbir field için TYPE tekrar edilmemiştir.

Body boyutu 19 byte'tır.

Toplam minimal örnek dosya boyutu:

```text
42 + 19 = 61 bytes
```

Tam örnek:

```text
44 44 4D 00 01 00 01 00
01 01 02 01 02 00 2A 00

03 00

01 05 04 00 6E 61 6D 65
02 03 03 00 61 67 65
03 05 05 00 73 63 6F 70 65

03 00

01 03 00 41 6C 69
02 01 00 14
03 04 00 72 65 61 64
```

Bu örnek seçilen minimal header ve registry grameri için geçerlidir.

Nihai specification'da header framing değiştirilirse test vector'ları buna göre yeniden oluştur.

---

# 10. Liste encoding sisteminin detayları

LIST mantıksal tipi tek bir Type ID'ye sahip olmalıdır.

Aşağıdaki fiziksel liste düzenleri ayrı birer LIST Type ID'si oluşturmamalıdır:

```text
HETEROGENEOUS
HOMOGENEOUS_VARIABLE
HOMOGENEOUS_FIXED
HOMOGENEOUS_OFFSET
HOMOGENEOUS_BLOCK_ADAPTIVE
SCHEMA_RECORD_SEQUENCE
```

Bunlar LIST layout veya encoding metadata'sıdır.

## 10.1. Heterogeneous list

Mantıksal veri:

```text
[UINT(255), STRING("Ali"), INT(-129)]
```

Item payload:

```text
03 01 00 FF
05 03 00 41 6C 69
02 02 00 7F FF
```

TYPE gerekli çünkü her item farklı bir tipe sahip olabilir.

Container descriptor item count ve heterogeneous mode bilgisini taşımalıdır.

## 10.2. Homogeneous variable-width list

Mantıksal veri:

```text
[255, 256, 65536]
```

Descriptor:

```text
ELEMENT_TYPE = UINT
MODE = HOMOGENEOUS_VARIABLE
COUNT = 3
```

Payload:

```text
01 00 FF
02 00 00 01
03 00 00 00 01
```

TYPE eleman başına tekrarlanmaz.

## 10.3. Homogeneous fixed-width list

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 3
COUNT = 3
```

Payload:

```text
FF 00 00
00 01 00
00 00 01
```

Hiçbir item için TYPE veya LENGTH saklanmaz.

## 10.4. Homogeneous offset list

Mantıksal veri:

```text
["Ali", "YoungLion", "Çağ"]
```

Descriptor:

```text
ELEMENT_TYPE = STRING
COUNT = 3
OFFSET_WIDTH = 2
```

Offset table:

```text
00 00
03 00
0C 00
11 00
```

Payload:

```text
41 6C 69
59 6F 75 6E 67 4C 69 6F 6E
C3 87 61 C4 9F
```

Bir elemanın LENGTH değeri:

```text
OFFSET[i + 1] - OFFSET[i]
```

Offset tablosunun N+1 eleman içermesi gerekir.

Empty STRING iki eşit offset ile temsil edilebilir.

NULL için ayrı validity bitmap gerekir.

## 10.5. MAP ve TUPLE optimizasyonları

MAP descriptor aşağıdakileri bağımsız belirleyebilmelidir:

```text
KEY_TYPE_MODE
COMMON_KEY_TYPE
KEY_WIDTH_POLICY

VALUE_TYPE_MODE
COMMON_VALUE_TYPE
VALUE_WIDTH_POLICY
```

Örneğin bütün key'ler STRING, bütün VALUE'lar UINT ise TYPE tekrarına gerek yoktur.

TUPLE için pozisyonların tipleri önceden belirlenebilir:

```text
Position 0: STRING
Position 1: UINT, WIDTH = 3
Position 2: BOOL
```

Bu durumda her eleman için TYPE saklanmaz.

SET için equality, hashing ve uniqueness kuralları specification tarafından tanımlanmalıdır.

---

# 11. DDM Schema System

Schema sistemi veri tipleri ile fiziksel saklama kurallarını birbirinden bağımsız tanımlamalıdır.

Örnek schema:

```yaml
schema_id: 1
version: 1

fields:
  - id: 1
    name: user_id
    type: UINT
    encoding: FIXED_WIDTH
    byte_length: 3
    width_policy: GROW

  - id: 2
    name: age
    type: UINT
    encoding: FIXED_WIDTH
    byte_length: 1

  - id: 3
    name: name
    type: STRING
    encoding: INLINE_LENGTH
    length_width: 2

  - id: 4
    name: balance
    type: INT
    encoding: VARIABLE_WIDTH
```

Schema sisteminde aşağıdaki özellikler bulunmalıdır:

- Required fields.
- Optional fields.
- Nullable fields.
- Default values.
- Logical type constraints.
- Minimum ve maximum values.
- Minimum ve maximum encoded lengths.
- Fixed-width policy.
- Variable-width policy.
- Dynamic growth policy.
- Custom constraints.
- Nested schemas.
- Union types.
- Schema inheritance gerektiğinde.
- Field aliases.
- Field addition.
- Field removal.
- Field renaming.
- Schema migration.
- Schema versioning.
- Backward compatibility.
- Forward compatibility.
- Physical layout migration.

Field ID'leri schema migration sırasında mümkün olduğunca korunmalıdır.

Silinen field ID'nin hemen başka bir mantıksal field için tekrar kullanılması tehlikelidir. ID reuse kuralları açıkça tanımlanmalıdır.

## 11.1. Logical schema ve physical schema

Örneğin:

```text
Logical:
    id = UINT
    name = STRING

Physical Layout Version 1:
    id WIDTH = 2
    name INLINE_LENGTH

Physical Layout Version 2:
    id WIDTH = 3
    name OFFSET_TABLE
```

Mantıksal schema aynı kalabilirken fiziksel layout değişebilir.

Bu nedenle her fiziksel optimizasyon mantıksal schema version'ını değiştirmek zorunda olmamalıdır.

## 11.2. Width overflow policy

Aşağıdaki politikalar desteklenmelidir:

```text
STRICT
VALUE_GROW
BLOCK_GROW
SCHEMA_GROW
OVERFLOW_REF
RELOCATE
NEW_SEGMENT
```

Bir değer mevcut genişliğe sığmadığında decoder veya writer bunu sessizce truncation ile çözmemelidir.

Örneğin 3 byte UINT alanına 16.777.216 yazılması 4 byte gerektirir.

Politikaya göre:

- İşlem açık bir hata ile reddedilebilir.
- Yeni physical schema oluşturulabilir.
- Yeni block oluşturulabilir.
- Record relocate edilebilir.
- Overflow storage kullanılabilir.
- İlgili alan variable-width encoding'e dönüştürülebilir.

Eski kayıtlar kendi layout metadata'larıyla okunabilir kalmalıdır.

---

# 12. Variable-length data storage

STRING, BYTES, dinamik INT, dinamik UINT, nested RECORD, LIST ve diğer değişken uzunluklu değerler için yeniden kullanılabilir encoding yöntemleri geliştir.

## 12.1. Inline Length

```text
LENGTH | VALUE
```

TYPE daha önce belirlenmişse tekrar edilmez.

Avantaj: Basitlik.

Dezavantaj: Offset index olmadan random access için önceki kayıtları taramak gerekebilir.

## 12.2. Offset Table

```text
OFFSET[0]
OFFSET[1]
...
OFFSET[N]

VALUE_PAYLOAD
```

Her VALUE'nun uzunluğu iki offset arasındaki farktır.

Offsetler monoton olmalı ve payload sınırlarını aşmamalıdır.

## 12.3. Width Table

```text
WIDTH[0]
WIDTH[1]
...
WIDTH[N-1]

VALUE_PAYLOAD
```

Uzunluklar payload'dan ayrı tutulur.

Random access için prefix sum, checkpoint veya yardımcı offset index kullanılabilir.

## 12.4. Fixed Capacity

```text
ACTUAL_LENGTH
RESERVED_CAPACITY_BYTES
```

Örnek:

```text
Capacity = 8
Actual length = 3
Value = Ali
```

Binary:

```text
03 00 | 41 6C 69 00 00 00 00 00
```

Padding ile gerçek veri karıştırılmamalıdır.

## 12.5. Dictionary Encoding

Tekrar eden değerler dictionary içerisinde bir kez saklanmalıdır.

```text
00 -> admin
01 -> user
02 -> moderator
```

Payload:

```text
00 01 01 02 01 00 01 01
```

Dictionary entry'nin kendi TYPE ve LENGTH bilgisi context üzerinden belirlenebilir.

Dictionary index width veri tipinin Type ID'si değildir.

## 12.6. Overflow Reference

Belirli kapasiteyi aşan VALUE'lar ayrı overflow block içerisinde saklanabilir.

Inline descriptor, VALUE'nun inline mı yoksa external block reference mı olduğunu açıkça belirtmelidir.

```text
MODE_INLINE
MODE_OVERFLOW_REF
```

Overflow storage özellikle RowPageDDM, KeyValueDDM ve DDM DB için önemlidir.

## 12.7. Chunked Value

Büyük VALUE:

```text
TOTAL_LOGICAL_LENGTH
CHUNK_COUNT
CHUNK_DIRECTORY
CHUNK_PAYLOADS
```

Her chunk bağımsız erişilebilir ve gerekirse bağımsız sıkıştırılabilir olmalıdır.

## 12.8. Small Value Optimization

Küçük VALUE'lar ayrı bir allocation veya external block yerine descriptor içerisinde saklanabilir.

Inline kapasitesi ve gerçek LENGTH açıkça belirtilmelidir.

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

# 15. StandardDDM

StandardDDM genel amaçlı ve maksimum esnekliğe sahip DDM mimarisidir.

Temel binary field düzeni:

```text
HEADER:
    Field Registry
    Type Registry, if needed
    Root descriptor

BODY:
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
    ID | LENGTH | VALUE
```

Field Registry tarafından TYPE belirleniyorsa body içerisinde TYPE saklanmamalıdır.

Field type dynamic veya union ise runtime type discriminator yalnızca gerekli olduğu durumda saklanabilir.

Örneğin:

```text
Field 01 = name, STRING

01 03 00 41 6C 69
```

```text
Field 02 = age, UINT

02 01 00 14
```

StandardDDM'de VALUE genişliği kayıt bazında değişebilir.

Yeni field tanımı gerektiğinde registry güncellenmeli veya registry extension segment oluşturulmalıdır.

StandardDDM'nin aşağıdaki yetenekleri bulunmalıdır:

- Heterogeneous records.
- Nested records.
- Homogeneous lists.
- Heterogeneous lists.
- Maps.
- Sets.
- Tuples.
- Custom types.
- References.
- Optional schema validation.
- Unknown optional field preservation.
- Field lookup.
- Streaming decode.
- Optional index.

StandardDDM bütün mutation işlemlerinde in-place update garantisi vermek zorunda değildir.

Dosya yeniden yazma, segment append veya relocation gibi seçenekler kullanılabilir.

---

# 16. SchemaDDM

SchemaDDM tekrar eden veri yapılarının ortak schema üzerinden saklanmasını sağlar.

Örnek:

```text
Schema 01:
    Field 01: UINT, WIDTH = 3
    Field 02: UINT, WIDTH = 1
    Field 03: STRING, INLINE_LENGTH
```

Record:

```text
00 01 00 | 14 | 03 00 | 41 6C 69
```

Anlamı:

```text
Field 01 = 256
Field 02 = 20
Field 03 = Ali
```

Her record içerisinde Field ID ve TYPE tekrar edilmez.

Sabit alanların LENGTH bilgisi de schema'da bulunduğundan tekrar edilmez.

Değişken alanlar için INLINE_LENGTH, OFFSET_TABLE, FIXED_CAPACITY veya OVERFLOW_REF kullanılabilir.

SchemaDDM farklı record layout'larını destekleyebilmelidir:

- Fixed-width record.
- Variable-width record.
- Fixed prefix + variable tail.
- Offset-indexed record.
- Nullable record.
- Sparse optional record.
- Hybrid dynamic fields.
- Versioned record.

SchemaDDM'nin özellikle fixed prefix + variable tail düzenini değerlendir.

Örnek:

```text
RECORD HEADER
FIXED FIELDS
VARIABLE FIELD DIRECTORY
VARIABLE DATA
```

Sabit alanlar doğrudan offset üzerinden okunabilir.

Değişken alanlar directory üzerinden erişilebilir.

---

# 17. PackedDDM

PackedDDM maksimum binary yoğunluk ve minimum metadata tekrarını hedefler.

## 17.1. Fixed-width sequence

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 3
COUNT = 4
```

Payload:

```text
0A 00 00
14 00 00
00 01 00
00 00 01
```

Her elementin TYPE ve LENGTH bilgisi ortak descriptor'da bulunur.

Random access:

```text
offset = payload_start + index * element_width
```

## 17.2. Variable-width sequence

```text
ELEMENT_TYPE = UINT
COUNT = 4
```

Payload:

```text
01 00 0A
01 00 14
02 00 00 01
03 00 00 00 01
```

## 17.3. Block-adaptive sequence

Bir koleksiyon birden fazla block'a ayrılır.

```text
BLOCK 0:
    TYPE = UINT
    WIDTH = 1
    COUNT = 1000

BLOCK 1:
    TYPE = UINT
    WIDTH = 2
    COUNT = 1000

BLOCK 2:
    TYPE = UINT
    WIDTH = 3
    COUNT = 1000
```

TYPE bütün collection için ortak metadata'da tutulabiliyorsa block'larda yeniden saklanmamalıdır.

Tek bir büyük VALUE bütün collection'ın fiziksel genişliğini artırmamalıdır.

## 17.4. FixedRecordArray

Aynı fixed-width schema'ya sahip record'lar kesintisiz binary dizi olarak saklanabilmelidir.

```text
RECORD_WIDTH = 12
RECORD_COUNT = N

RECORD_0
RECORD_1
RECORD_2
...
```

Record içindeki field'lar schema offsets üzerinden erişilebilir.

PackedDDM'nin SIMD, cache locality, sequential scanning ve memory mapping optimizasyonlarını araştır.

3 byte veya 5 byte gibi native olmayan genişliklerin güvenli decoding algoritmalarını geliştir.

---

# 18. RowPageDDM

RowPageDDM disk tabanlı kayıt yönetimi ve DDM DB'nin OLTP storage engine'i için optimize edilmelidir.

Slotted page mimarisi kullan.

```text
PAGE START
+---------------------------+
| Page Header               |
+---------------------------+
| Slot Directory            |
| Slot 0: Offset, Length    |
| Slot 1: Offset, Length    |
+---------------------------+
| Free Space                |
+---------------------------+
| Record Payloads           |
+---------------------------+
PAGE END
```

Page boyutu configurable olmalıdır.

Örnek page boyutları:

```text
4 KiB
8 KiB
16 KiB
32 KiB
64 KiB
```

Bu değerler zorunlu tek seçenekler olmamalıdır.

Page header aşağıdaki bilgileri içerebilir:

```text
PAGE_ID
PAGE_TYPE
PAGE_VERSION
PAGE_GENERATION
SLOT_COUNT
FREE_SPACE_START
FREE_SPACE_END
PAGE_LSN
CHECKSUM
FLAGS
```

Slot directory:

```text
RECORD_OFFSET
RECORD_LENGTH
SLOT_GENERATION
SLOT_FLAGS
```

Record:

```text
SCHEMA_REFERENCE
RECORD_METADATA
FIELD_PAYLOAD
```

32 byte'lık basitleştirilmiş page örneği:

```text
0000: 01 01 02 00 10 00 16 00
0008: 16 00 05 00 1B 00 05 00
0010: 00 00 00 00 00 00
0016: 01 00 01 00 14
001B: 01 01 01 00 19
```

Bu örnekte ilk 8 byte header, sonraki 8 byte slot directory'dir.

Record konumu değişse bile slot identity korunabilmelidir.

Bir STRING veya UINT genişlediğinde:

1. Mevcut slot kapasitesini kontrol et.
2. Page free space kontrolü yap.
3. Gerekirse record relocate et.
4. Slot offset'ini güncelle.
5. Gerekirse overflow page kullan.
6. Referans bütünlüğünü koru.
7. Transaction ve recovery metadata'sını güncelle.

Page compaction, fragmentation, free-space map ve vacuum mekanizmaları geliştir.

---

# 19. ColumnarDDM

ColumnarDDM satırları değil sütunları fiziksel olarak saklamalıdır.

Örnek veri:

```text
id       name      age
1        Ali       20
256      Ece       NULL
65536    Çağ       21
```

Mantıksal schema:

```text
id:   UINT
name: STRING
age:  UINT, nullable
```

Physical column descriptors:

```text
id:
    TYPE = UINT
    ENCODING = FIXED_WIDTH
    WIDTH = 3

name:
    TYPE = STRING
    ENCODING = OFFSET_TABLE

age:
    TYPE = UINT
    ENCODING = FIXED_WITH_VALIDITY
    WIDTH = 1
```

TYPE schema üzerinden biliniyorsa column directory içerisinde yeniden saklanması zorunlu değildir.

Self-describing column section'larında bağımsız TYPE tanımı bulunabilir. Bu durum gerekli context'e göre belirlenmelidir.

## 19.1. Columnar layout

```text
COLUMNAR HEADER

SCHEMA_REFERENCE
COLUMN_COUNT
ROW_COUNT

COLUMN_DIRECTORY
    FIELD_ID
    ENCODING
    WIDTH
    OFFSET
    LENGTH

COLUMN_BLOCKS
```

Gerekirse column descriptor TYPE veya TYPE_REFERENCE içerebilir.

## 19.2. UINT column

```text
TYPE = UINT
WIDTH = 3
COUNT = 3

01 00 00
00 01 00
00 00 01
```

Payload boyutu 9 byte.

TYPE ve WIDTH her VALUE için tekrarlanmaz.

## 19.3. STRING column

```text
VALUES:
    Ali
    Ece
    Çağ
```

Offset table:

```text
00 00 03 00 06 00 0B 00
```

Data:

```text
41 6C 69
45 63 65
C3 87 61 C4 9F
```

Offset table 8 byte, STRING data 11 byte.

Toplam 19 byte.

## 19.4. Nullable UINT column

```text
VALUES:
    20
    NULL
    21
```

Validity bitmap:

```text
00000101
```

Hexadecimal:

```text
05
```

Data:

```text
14 00 15
```

Tam payload:

```text
05 14 00 15
```

NULL slot içerisindeki `00` VALUE olarak yorumlanmamalıdır.

## 19.5. Tam ColumnarDDM binary örneği

Bu örnekte bağımsız okunabilen column descriptor'ları için TYPE alanı bulunmaktadır.

Yerel encoding kodları:

```text
01 = FIXED_WIDTH
02 = OFFSET_TABLE
03 = FIXED_WITH_VALIDITY
```

Column header:

```text
01
03 00
03 00
```

Column directory:

```text
01 03 01 03 00 20 00 09 00
02 05 02 00 00 29 00 13 00
03 03 03 01 00 3C 00 04 00
```

Directory'deki her entry:

```text
FIELD_ID | TYPE | ENCODING | WIDTH | OFFSET | LENGTH
```

Payload:

```text
0000: 01 03 00 03 00 01 03 01 03 00 20 00 09 00 02 05
0010: 02 00 00 29 00 13 00 03 03 03 01 00 3C 00 04 00
0020: 01 00 00 00 01 00 00 00 01 00 00 03 00 06 00 0B
0030: 00 41 6C 69 45 63 65 C3 87 61 C4 9F 05 14 00 15
```

Toplam 64 byte.

Global header ve registry'ler dahil değildir.

Bu örneğin optimize edilmiş, schema-dependent versiyonunda TYPE alanları column directory'den de kaldırılabilir.

## 19.6. Row groups

Bir milyon kaydı tek bir column block olarak saklama zorunluluğu olmamalıdır.

```text
ROW_GROUP 0
    id WIDTH = 1

ROW_GROUP 1
    id WIDTH = 2

ROW_GROUP 2
    id WIDTH = 3

ROW_GROUP 3
    id WIDTH = 4
```

Mantıksal column tipi bütün gruplarda UINT kalır.

Her row group kendi encoding ve compression metadata'sına sahip olabilir.

ColumnarDDM aşağıdaki özellikleri desteklemelidir:

- Column projection.
- Predicate pushdown.
- Zone maps.
- Block-level minimum ve maximum.
- Null counts.
- Dictionary statistics.
- Vectorized scanning.
- Late materialization.
- Column pruning.
- Adaptive integer width.
- Variable-width STRING.
- Nested columns.
- List columns.
- Optional field bitmap.
- Block compression.
- Immutable column blocks.
- Update delta blocks.
- Compaction.

Nested LIST ve RECORD column'ları için parent-child offset, presence ve validity ilişkileri tasarlanmalıdır.

Variable-width STRING güncellemeleri bütün dosyanın yeniden yazılmasına neden olmamalıdır. Block-level replacement veya delta storage değerlendir.

---

# 20. KeyValueDDM

KeyValueDDM doğrudan key üzerinden VALUE erişimini optimize etmelidir.

Key yalnızca STRING olmak zorunda değildir.

Geçerli key tipleri arasında:

```text
STRING
INT
UINT
BYTES
TUPLE
Supported custom canonical types
```

bulunabilir.

Heterogeneous key-value entry örneği:

```text
KEY_TYPE | KEY_LENGTH | KEY
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Binary:

```text
05 01 00 61 | 03 01 00 FF
05 01 00 62 | 03 02 00 00 01
```

Key ve VALUE tipleri ortak descriptor üzerinden belirlenebiliyorsa TYPE kaldırılmalıdır.

KeyValueDDM aşağıdaki bileşenleri içerebilir:

```text
HASH_DIRECTORY
BUCKETS
KEY_VALUE_BLOCKS
OVERFLOW_STORAGE
FREE_SPACE_MANAGER
```

Hash çakışmaları yalnızca hash karşılaştırılarak çözülemez; mantıksal key equality de doğrulanmalıdır.

Value büyüdüğünde relocation veya append-only update kullanılabilir.

Persistent hash table, dynamic resizing, bucket splitting ve collision management geliştir.

---

# 21. IndexDDM

IndexDDM kalıcı indeks veri yapılarını temsil etmelidir.

Aşağıdaki index türleri değerlendirilmeli ve ortak bir Index Profile altyapısına bağlanmalıdır:

```text
BTree
BPlusTree
Hash
Inverted
Bitmap
Composite
Prefix
Spatial
Vector
NestedPath
Unique
```

B+ Tree leaf örneği:

```text
KEY_TYPE = UINT
KEY_WIDTH = 3
ENTRY_COUNT = 3

01 00 00 | 01
00 01 00 | 04
00 00 01 | 06
```

Her entry:

```text
KEY | RECORD_REFERENCE
```

Common key type ve width metadata'da bulunduğu için her key'in başında tekrar TYPE veya LENGTH bulunmaz.

Variable-width key'ler için offset table veya length-prefixed entries kullanılabilir.

IndexDDM şunları desteklemelidir:

- Internal nodes.
- Leaf nodes.
- Node splitting.
- Node merging.
- Root replacement.
- Range scans.
- Duplicate keys.
- Unique keys.
- Composite keys.
- Prefix compression.
- Posting lists.
- Stable record references.
- Index checksums.
- Index versioning.
- Transaction visibility.
- Recovery.

Little-endian byte dizilerini doğrudan lexicographic şekilde karşılaştırarak integer sıralaması yapma.

Comparator mantıksal veri tipini anlamalıdır.

Aynı UINT değerinin farklı fiziksel genişlikleri mantıksal olarak eşit kabul edilmelidir.

Örnek:

```text
01
01 00
01 00 00
```

Bunların tamamı UINT 1 değeridir.

---

# 22. SortedRunDDM

SortedRunDDM LSM-tree ve log-structured storage engine'ler için immutable sorted segment formatıdır.

Mimari:

```text
Mutable MemTable
        |
        v
Immutable MemTable
        |
        v
SortedRunDDM Segment
        |
        v
Compaction
```

Her segment:

```text
RUN_HEADER
DATA_BLOCKS
SPARSE_INDEX
BLOOM_FILTER
BLOCK_STATISTICS
FOOTER
```

içerebilir.

Entry örneği:

```text
KEY_LENGTH | KEY | SEQUENCE | OPERATION
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Key type ortak descriptor'dan alınabilir.

PUT ve DELETE operation'ları desteklenmelidir.

Delete için tombstone kullanılabilir.

Version ordering açıkça tanımlanmalıdır.

Compaction:

- Eski sürümleri birleştirmeli.
- Aktif snapshot'ların ihtiyaç duyduğu sürümleri korumalı.
- Tombstone'ları erken silmemeli.
- Crash-safe olmalı.
- Manifest güncellemesi atomik olmalı.

Read amplification, write amplification ve space amplification benchmark'ları hazırlanmalıdır.

---

# 23. JournalDDM

JournalDDM, DDM DB'nin crash recovery ve durability altyapısı için kullanılmalıdır.

Append-only framed journal records kullan.

Örnek:

```text
LSN | TX_ID | OPERATION | LENGTH | PAYLOAD | CHECKSUM
```

Operation türleri:

```text
BEGIN
INSERT
UPDATE
DELETE
COMMIT
ABORT
CHECKPOINT
PAGE_UPDATE
COMPENSATION
```

Basitleştirilmiş binary fragment:

```text
64 00 00 | 07 | 01 | 00 00
65 00 00 | 07 | 02 | 05 00 | 2A 03 01 00 14
66 00 00 | 07 | 03 | 00 00
```

Gerçek implementation'da:

- Record framing.
- Journal version.
- Transaction identity.
- Target record veya page identity.
- Undo ve redo bilgileri.
- Checksums.
- Truncated record detection.
- Segment sequence.
- Flush ordering.

kesin olarak tanımlanmalıdır.

JournalDDM tek başına transaction garantisi vermez.

Recovery algoritması, transaction manager, durable commit policy ve işletim sistemi flush davranışıyla birlikte tasarlanmalıdır.

---

# 24. EventDDM

EventDDM uygulamanın mantıksal olaylarını saklar.

JournalDDM ile EventDDM birbirinden ayrılmalıdır.

JournalDDM fiziksel veya logical database recovery amaçlıdır.

EventDDM domain event history amaçlıdır.

Örnek:

```text
InitialValue = 100
ValueAdded   = 20
ValueRemoved = 5
```

Binary event fragment:

```text
EVENT_ID | OBJECT_REF | TYPE | LENGTH | VALUE

01 01 03 01 00 64
02 01 03 01 00 14
03 01 03 01 00 05
```

Event payload type event schema'da önceden belirlenmişse TYPE tekrar edilmemelidir.

EventDDM:

- Event ordering.
- Event ID.
- Aggregate identity.
- Timestamp.
- Event schema version.
- Snapshot.
- Replay.
- Idempotency metadata.
- Retention policy.

destekleyebilmelidir.

Replay sırasında rastgele harici yan etkiler oluşmamalıdır.

---

# 25. GraphDDM

GraphDDM veriyi nesne grafiği olarak temsil etmelidir.

Object'ler birbirine referans verebilmeli ve cyclic graph desteklenmelidir.

```text
OBJECT 01 -> OBJECT 02
OBJECT 02 -> OBJECT 01

OBJECT 01 -> OBJECT 03
OBJECT 02 -> OBJECT 03
```

Object Registry:

```text
01 = Object A
02 = Object B
03 = Shared Object C
```

Edge Registry:

```text
01 = FRIEND
02 = MEMBER_OF
```

Edge payload:

```text
01 01 02
02 01 01
01 02 03
02 02 03
```

Entry:

```text
SOURCE_REF | EDGE_TYPE | TARGET_REF
```

GraphDDM aşağıdaki özellikleri değerlendirmelidir:

- Directed edges.
- Undirected edges.
- Edge properties.
- Node properties.
- Shared object identity.
- Cyclic references.
- Adjacency lists.
- Adjacency blocks.
- CSR/CSC-style layouts.
- Reverse adjacency index.
- Graph traversal.
- Referential integrity.
- Deleted object policy.
- Lazy reference resolution.
- Garbage collection.

Decoder cyclic graph oluşturabilmek için önce object identity'leri oluşturabilir, ardından referansları resolve edebilir.

Reference çözümleme recursive stack exhaustion oluşturmamalıdır.

---

# 26. ImmutableDDM

ImmutableDDM değiştirilemez veri blokları ve snapshot mimarisi sağlamalıdır.

Bir VALUE güncellendiğinde eski VALUE doğrudan değiştirilmez.

```text
ROOT VERSION 1
    REF A
    REF B

ROOT VERSION 2
    REF C
    REF B
```

Değişmeyen block B ortak kullanılabilir.

ImmutableDDM şu özellikleri destekleyebilir:

```text
COPY_ON_WRITE
CONTENT_ADDRESSING
MERKLE_TREE
SNAPSHOTS
DEDUPLICATION
VERSIONED_ROOTS
```

Canonical encoding özellikle önemlidir.

Aynı mantıksal UINT değeri farklı fiziksel genişliklere sahip olabilir.

Mantıksal content hash hesaplanıyorsa bunların aynı canonical representation'a normalize edilmesi gerekir.

Fiziksel byte hash ve mantıksal content hash birbirinden ayrılmalıdır.

Cryptographic hash algorithm ID ve digest length açıkça belirtilmelidir.

Hash tek başına digital signature veya authenticity sağlamaz.

Garbage collection aktif snapshot ve referansları korumalıdır.

---

# 27. DeltaDDM

DeltaDDM yalnızca değişen verileri saklamalıdır.

Örnek:

```text
BASE:
    health = 100
    gold = 255
    name = Ali

DELTA:
    gold = 256
    name = YoungLion
```

Patch operations:

```text
SET
REMOVE
INSERT
REPLACE
ADD
SUBTRACT
MERGE
MOVE
```

Field Registry TYPE bilgisini sağlıyorsa SET operation içerisinde TYPE tekrarlanmamalıdır.

Örnek:

```text
01 02 02 00 00 01
01 03 09 00 59 6F 75 6E 67 4C 69 6F 6E
```

Entry:

```text
OPERATION | FIELD_ID | LENGTH | VALUE
```

DeltaDDM aşağıdaki durumları ayırt etmelidir:

```text
SET NULL
REMOVE FIELD
UNCHANGED
SET EMPTY
```

Patch uygulamasının base identity veya base hash ile doğrulanması gerekir.

Yanlış base üzerine delta uygulanmamalıdır.

Delta chain limits, snapshot generation, conflict detection ve atomic application geliştir.

---

# 28. LazyDDM

LazyDDM verinin ihtiyaç anında yüklenmesi için tasarlanmalıdır.

Aşağıdaki kavramlar ayrılmalıdır:

```text
LAZY_STORAGE
LAZY_COMPUTATION
```

Lazy storage mevcut VALUE'nun diskten gerektiğinde okunmasıdır.

Lazy computation bir VALUE'nun fonksiyon veya expression üzerinden gerektiğinde hesaplanmasıdır.

Örnek descriptor:

```text
FIELD_ID
MODE
LOCATION or FUNCTION_REFERENCE
```

Mode:

```text
INLINE
OFFSET_AND_LENGTH
OBJECT_REFERENCE
COMPUTED_FUNCTION_REFERENCE
CHUNKED_REFERENCE
```

Field type registry'den biliniyorsa descriptor içerisinde tekrar TYPE saklanmamalıdır.

Lazy loading aşağıdaki profillere uygulanabilmelidir:

```text
StandardDDM
SchemaDDM
ColumnarDDM
PackedDDM
GraphDDM
BlobDDM
ContainerDDM
```

LazyDDM dosya açıldığında bütün VALUE'ları RAM'e almak zorunda olmamalıdır.

Memory budget, cache eviction, prefetch ve dependency-aware cache invalidation geliştir.

Computed field'lar açık izin olmadan çalıştırılmamalıdır.

---

# 29. MappedDDM

MappedDDM memory-mapped dosya erişimine uygun binary düzenleri temsil eder.

Dosya içerisine native memory pointer kaydetme.

Bunun yerine:

```text
RELATIVE_OFFSET
LENGTH
ALIGNMENT
```

kullan.

Memory mapping aşağıdaki fiziksel layout'larla uyumlu olmalıdır:

- Fixed-width sequences.
- FixedRecordArray.
- Column blocks.
- Offset-indexed STRING.
- Tensor blocks.
- Immutable objects.
- Read-only pages.

3 byte genişliğindeki integer gibi non-native genişlikler doğrudan native integer pointer'a cast edilmemelidir.

Zero-copy byte access ile zero-copy native typed access aynı şey değildir.

Aşağıdakileri tanımla:

- Mapping lifetime.
- Read-only ve writable mapping.
- File truncation behavior.
- Page alignment.
- Endianness conversion.
- Safe bounds.
- Concurrent file modification.
- Reference invalidation.
- Platform abstraction.
- Buffer ownership.

Compression veya encryption kullanılan block'larda doğrudan typed access mümkün olmayabilir.

Memory mapping bir access policy olarak başka DDM profilleriyle de birleştirilebilmelidir.

---

# 30. BlobDDM

BlobDDM büyük BYTES, STRING veya encoded resource payload'ları için optimize edilmelidir.

Mimari:

```text
BLOB_DESCRIPTOR
CHUNK_DIRECTORY
CHUNK_PAYLOADS
```

Blob descriptor:

```text
LOGICAL_TYPE
TOTAL_LOGICAL_LENGTH
CHUNK_COUNT
CHUNK_SIZE_POLICY
CODEC
CONTENT_METADATA
```

8 byte'lık blob örneği:

```text
DE AD BE EF AA BB CC DD
```

Chunk directory:

```text
00 00 | 03 00
03 00 | 03 00
06 00 | 02 00
```

Payload:

```text
DE AD BE
EF AA BB
CC DD
```

Her chunk:

```text
OFFSET
STORED_LENGTH
LOGICAL_LENGTH
OPTIONAL_CHECKSUM
CODEC_REFERENCE
```

taşıyabilir.

Stored length ile logical length birbirinden ayrılmalıdır.

BlobDDM:

- Streaming read.
- Streaming write.
- Partial read.
- Random access.
- Independent chunk compression.
- Optional authenticated encryption.
- Content hashing.
- Deduplication.
- External resource reference.
- Large file support.

özelliklerini değerlendirmelidir.

---

# 31. SparseDDM

SparseDDM büyük bölümünde default veya boş değer bulunan veri yapıları için geliştirilmelidir.

Örnek:

```text
[0, 0, 0, 256, 0, 0, 0, 1000, 0, 0]
```

Descriptor:

```text
TYPE = UINT
VALUE_WIDTH = 2
LOGICAL_COUNT = 10
STORED_COUNT = 2
DEFAULT_VALUE = 0
```

Payload:

```text
03 00 | 00 01
07 00 | E8 03
```

Her entry:

```text
INDEX | VALUE
```

SparseDDM şu alt düzenleri değerlendirmelidir:

```text
COORDINATE
BITMAP
CSR
CSC
RUN_BASED
DEFAULT_EXCEPTIONS
SPARSE_TENSOR
```

DEFAULT VALUE ile MISSING VALUE ve NULL birbirinden ayrılmalıdır.

Sparse encoding yalnızca gerçek alan kazancı sağladığı durumlarda seçilmelidir.

Optimizer density, index width ve VALUE width üzerinden maliyet analizi yapmalıdır.

---

# 32. TimeSeriesDDM

TimeSeriesDDM zamanla ilişkili ölçümleri ve olayları optimize etmelidir.

Örnek:

```text
Timestamp   Value

1000        20
1060        21
1120        25
1180        22
```

Descriptor:

```text
TIME_UNIT = SECOND
BASE_TIMESTAMP = 1000
INTERVAL = 60
COUNT = 4
VALUE_TYPE = UINT
VALUE_WIDTH = 1
```

Value payload:

```text
14 15 19 16
```

Timestamp:

```text
timestamp(i) = base + i * interval
```

Düzensiz zaman aralıkları için delta kullanılabilir:

```text
BASE = 1000
DELTAS = [60, 70, 60]
```

TimeSeriesDDM:

- Fixed interval.
- Irregular interval.
- Delta timestamps.
- Delta-of-delta timestamps.
- Time partitioning.
- Time range queries.
- Block statistics.
- Out-of-order insertion.
- Retention.
- Downsampling.
- Missing samples.
- Multiple measurements.
- Adaptive integer width.
- Floating-point compression.

özelliklerini değerlendirmelidir.

Timestamp birimi ve epoch metadata'sı açıkça tanımlanmalıdır.

Signed timestamp ve pre-epoch değerleri desteklenmelidir.

---

# 33. TensorDDM

TensorDDM çok boyutlu sayısal veri yapıları için geliştirilmelidir.

Element type ile fiziksel width birbirinden ayrılmalıdır.

Örnek matrix:

```text
1  256   2
3  1000  4
```

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 2
RANK = 2
SHAPE = [2, 3]
LAYOUT = ROW_MAJOR
```

Payload:

```text
01 00 00 01 02 00
03 00 E8 03 04 00
```

TensorDDM aşağıdaki layout'ları destekleyebilmelidir:

```text
ROW_MAJOR
COLUMN_MAJOR
STRIDED
TILED
BLOCK_ADAPTIVE
SPARSE
RAGGED
```

Her tile farklı fiziksel width kullanabilir.

Mantıksal element type değişmemelidir.

Tensor metadata'sı aşağıdaki bilgileri içerebilir:

- Shape.
- Rank.
- Stride.
- Element type.
- Element width.
- Layout.
- Alignment.
- Quantization metadata.
- Scale.
- Zero point.
- Tile shape.
- Sparse index.
- Compression.

Tensor shape çarpımları ve stride hesapları güvenli arithmetic ile yapılmalıdır.

DDM arbitrary-width integer'ları saklayabilse de donanımın bütün genişlikleri doğrudan işleyebileceği varsayılmamalıdır.

GPU interoperability ayrı bir fiziksel uyumluluk katmanı olmalıdır.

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

# 36. Metadata ve VALUE overflow yönetimi

DDM içerisinde iki farklı büyüme problemi bulunur.

## 36.1. VALUE width overflow

Örneğin:

```text
UINT WIDTH = 1
VALUE = 255

ADD 1

REQUIRED WIDTH = 2
VALUE = 256
```

Çözüm profile ve width policy'ye göre belirlenmelidir.

## 36.2. Metadata width overflow

Örneğin:

```text
LENGTH_WIDTH = 1
Maximum representable length = 255
```

256 byte STRING saklamak istendiğinde LENGTH_WIDTH yetersiz kalır.

Bu durumda:

- Header migration.
- Section-specific width override.
- New segment.
- Chunking.
- Explicit alternative metadata encoding.

değerlendirilmelidir.

Global header'daki width değerinin sessizce değiştirilmesi yasaktır.

Mevcut binary veriler eski width ile parse edilmeye devam edebilmelidir.

## 36.3. Arithmetic safety

Decoder içerisinde aşağıdaki unsafe yaklaşımı kullanma:

```cpp
if (offset + length > file_size) {
    return ERROR;
}
```

Bunun yerine host tip dönüşümleri doğrulandıktan sonra subtraction-based bounds checking veya checked arithmetic kullan.

```cpp
if (offset > file_size ||
    length > file_size - offset) {
    return ERROR;
}
```

Aşağıdaki bütün işlemler kontrol edilmelidir:

```text
OFFSET + LENGTH
COUNT * WIDTH
HEADER_SIZE + BODY_SIZE
INDEX * STRIDE
SHAPE PRODUCT
ALLOCATION SIZE
DECOMPRESSION SIZE
```

Format arbitrary-precision değerleri destekleyebilir. Ancak decoder sınırsız RAM tahsis etmek zorunda değildir.

Resource limit ve format capacity ayrı kavramlar olmalıdır.

---

# 37. DDM Function System

DDM yalnızca VALUE değil, gerektiğinde taşınabilir davranış tanımları da saklayabilmelidir.

Fonksiyon sistemi belirli bir programlama dilinin callable yapısına bağımlı olmamalıdır.

Aşağıdaki fonksiyon kategorilerini değerlendir:

```text
UniversalFunction
IRFunction
WASMFunction
NativeFunction
ExternalFunction
ExpressionFunction
LazyFunction
RemoteFunction
FunctionRef
```

Bunların mantıksal fonksiyon tipi, implementation türü ve yürütme politikası birbirinden ayrılmalıdır.

## 37.1. Function Registry

Bir fonksiyon aşağıdaki metadata'yı taşıyabilmelidir:

```text
FUNCTION_ID
FUNCTION_NAME
FUNCTION_VERSION
PARAMETERS
RETURN_TYPE
SIGNATURE
IMPLEMENTATION_COUNT
DEPENDENCIES
CAPABILITIES
EXECUTION_POLICY
```

Bir fonksiyonun birden fazla programlama dilindeki implementasyonları saklanabilmelidir.

Örneğin:

```text
FUNCTION: add

SIGNATURE:
    a: INT
    b: INT
    return: INT

IMPLEMENTATIONS:
    DDM-IR
    C++
    Rust
    WASM
```

Runtime desteklediği ve yetkilendirildiği implementation'ı seçebilir.

Birden fazla implementation aynı mantıksal fonksiyon sözleşmesine uymalıdır.

Dil bağımlı native kodun bütün platformlarda çalışacağı varsayılmamalıdır.

## 37.2. Dependency Registry

Fonksiyonların bağımlılıkları tanımlanabilmelidir.

```text
LANGUAGE
LANGUAGE_VERSION
RUNTIME
LIBRARY
LIBRARY_VERSION
ABI
PLATFORM
ARCHITECTURE
RESOURCE_REFERENCE
CONTENT_HASH
```

Gerekirse dependency version constraints kullanılabilir.

Bağımlılıklar dosya açıldığı anda otomatik olarak internetten indirilmemeli veya çalıştırılmamalıdır.

## 37.3. FunctionRef

FunctionRef, fonksiyonun tamamını her kullanımda yeniden saklamamalıdır.

```text
FUNCTION_REF -> Function Registry entry
```

Bir RECORD field, LIST item, schema computed field veya başka bir fonksiyon FunctionRef taşıyabilir.

FunctionRef identity ve version binding kuralları kesin olarak tanımlanmalıdır.

## 37.4. Closure

Closure aşağıdaki bileşenleri taşıyabilir:

```text
FUNCTION_REFERENCE
CAPTURED_VALUES
CAPTURED_REFERENCES
CAPTURE_MODE
```

Captured environment taşınabilir DDM VALUE'larından oluşmalıdır.

Rastgele native memory pointer veya process-local state serialize edilmemelidir.

---

# 38. DDM-IR ve Runtime

DDM-IR programlama dilinden bağımsız intermediate representation olarak geliştirilmelidir.

Amaç universal function'ların farklı platformlarda aynı mantıksal kurallarla çalışmasını sağlamaktır.

Örnek:

```text
FUNCTION add(a: INT, b: INT) -> INT

LOAD_ARG 0
LOAD_ARG 1
ADD
RETURN
```

Opcode sistemi aşağıdaki kategorileri değerlendirmelidir:

```text
CONSTANT
LOAD
STORE
ARITHMETIC
COMPARISON
BOOLEAN
BITWISE
CONTROL_FLOW
CALL
RETURN
COLLECTION
RECORD
REFERENCE
CONVERSION
ERROR_HANDLING
```

Arbitrary-precision integer işlemleri runtime tarafından desteklenmelidir.

Örneğin:

```text
UINT(255) + UINT(1) = UINT(256)
```

Fiziksel genişlik otomatik olarak genişleyebilmelidir.

Runtime:

- Bytecode verification.
- Type checking.
- Stack validation veya register validation.
- Instruction budget.
- Memory budget.
- Recursion limit.
- Execution deadline.
- Capability enforcement.
- Dependency validation.
- Deterministic execution mode.
- Error handling.

sağlamalıdır.

Dosya parsing ve fonksiyon execution birbirinden ayrı aşamalar olmalıdır.

Varsayılan davranış:

```text
OPEN FILE:
    Parse only.

EXECUTE FUNCTION:
    Explicit authorization required.
```

DDM fonksiyonlarının varsayılan olarak aşağıdakilere erişimi olmamalıdır:

```text
File system
Network
Shell
Process spawning
Native library loading
Credentials
Host memory
```

İzinler açık capability modeliyle verilmeli ve runtime tarafından uygulanmalıdır.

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

# 41. DDM Optimizer

DDM Optimizer verinin kullanım amacına göre uygun profile, encoding ve fiziksel width seçebilmelidir.

Analiz edilen özellikler:

```text
Dataset size
Field count
Schema stability
Type distribution
Integer magnitude distribution
String repetition
String length distribution
Null density
Default density
Read/write ratio
Random access requirement
Sequential scan requirement
Available memory
Disk characteristics
Mutation frequency
Reference density
Compression potential
```

Optimization targets:

```text
MINIMUM_SIZE
MAXIMUM_READ_SPEED
MAXIMUM_WRITE_SPEED
LOW_MEMORY
LOW_LATENCY
FAST_RANDOM_ACCESS
FAST_SEQUENTIAL_SCAN
BALANCED
```

Optimizer her zaman aynı profili önermemelidir.

Örneğin:

```text
Repeated structured records:
    SchemaDDM

Large analytical dataset:
    ColumnarDDM

Write-heavy key-value data:
    SortedRunDDM

Large homogeneous numbers:
    PackedDDM

Mostly empty values:
    SparseDDM

Large binary payload:
    BlobDDM
```

Optimizer'ın seçimi deterministic seçenekle tekrarlanabilir olmalıdır.

Optimizer raporu:

```text
Selected profile
Selected encoding
Estimated physical size
Metadata cost
Expected access characteristics
Compatibility restrictions
Conversion warnings
```

içermelidir.

Optimizer veri kaybına neden olan bir dönüşümü varsayılan olarak yapmamalıdır.

Bir profile dönüşümü mümkün değilse açık hata veya kullanıcı tarafından seçilen explicit lossy conversion kullanılmalıdır.

---

# 42. DDM Analyzer, Validator ve Converter

DDM için bağımsız araçlar geliştir.

Analyzer aşağıdaki bilgileri gösterebilmelidir:

```text
File header
Format version
Profile
Root mode
Registry contents
Section list
Physical offsets
Logical values
Metadata size
Payload size
Compression ratio
Type distribution
Schema distribution
Reference graph
```

Validator:

```text
Magic validation
Version validation
Header validation
Width validation
Registry validation
Section bounds
Field consistency
Type validation
Length validation
Schema validation
Reference validation
Checksum validation
Encoding validation
Resource limits
```

gerçekleştirmelidir.

Converter aşağıdaki dönüşümleri değerlendirmelidir:

```text
Standard -> Schema
Schema -> Packed
RowPage -> Columnar
Columnar -> Standard
Packed -> Sparse
Sparse -> Packed
Graph -> Reference-preserving standard representation
Container -> Individual sections
```

Her dönüşüm her veri seti için mümkün olmayabilir.

Dönüşüm işlemleri logical type preservation, references, NULL/MISSING, collection ordering ve custom types açısından doğrulanmalıdır.

---

# 43. DDM Database Engine — Genel vizyon

DDM DB bağımsız bir veritabanı motoru olmalıdır.

DDM DB yalnızca büyük bir StandardDDM dosyasını açıp bütün kayıtları RAM'e yükleyen bir kütüphane olmamalıdır.

Gerçek database engine mimarisine sahip olmalıdır.

```text
DDM DATABASE
    |
    +-- Query Layer
    |     Parser
    |     Binder
    |     Optimizer
    |     Planner
    |     Executor
    |
    +-- Transaction Layer
    |     Transaction Manager
    |     Lock Manager
    |     MVCC
    |     Recovery
    |
    +-- Catalog Layer
    |     Databases
    |     Tables
    |     Schemas
    |     Indexes
    |     Functions
    |
    +-- Storage Engines
    |     Row Engine
    |     Columnar Engine
    |     Key-Value Engine
    |     LSM Engine
    |     Graph Engine
    |     Time-Series Engine
    |
    +-- Storage Foundation
          Page Manager
          Record Manager
          Buffer Pool
          Journal
          Free Space Manager
          File Manager
```

DDM DB, DDM Core'un mantıksal tip sistemini değiştirmemelidir.

DDM DB için ayrıca UINT8, UINT16, INT64 gibi yeni mantıksal tipler oluşturma.

Bir tablo fiziksel storage profile seçebilmelidir.

---

# 44. Database Catalog

Database Catalog kalıcı ve versioned olmalıdır.

Aşağıdaki metadata tutulmalıdır:

```text
DATABASE_ID
TABLE_ID
TABLE_NAME
SCHEMA_ID
SCHEMA_VERSION
STORAGE_ENGINE
ROOT_REFERENCE
INDEX_REFERENCES
CONSTRAINTS
STATISTICS
```

Catalog'un kendisi SchemaDDM, RowPageDDM veya başka uygun DDM profilleri kullanabilir.

System Catalog içerisinde aşağıdaki kavramlar bulunmalıdır:

```text
Databases
Namespaces
Tables
Columns
Logical types
Physical layouts
Indexes
Constraints
Sequences
Transactions
Functions
Views
Permissions
Statistics
```

Catalog değişiklikleri transaction-safe olmalıdır.

Database crash sonrası catalog ve data storage arasında tutarsızlık oluşmamalıdır.

---

# 45. DDM DB storage engines

## 45.1. Row Storage Engine

Temel storage profile:

```text
RowPageDDM
```

OLTP kullanımına optimize edilmelidir.

Destek:

```text
INSERT
UPDATE
DELETE
POINT LOOKUP
RANGE SCAN
PRIMARY INDEX
SECONDARY INDEX
```

## 45.2. Columnar Storage Engine

Temel storage profile:

```text
ColumnarDDM
```

OLAP, aggregation ve analytical scan için optimize edilmelidir.

Destek:

```text
Column projection
Predicate pushdown
Vectorized execution
Row groups
Dictionary encoding
Zone maps
Delta updates
Compaction
```

## 45.3. Key-Value Storage Engine

Temel storage profile:

```text
KeyValueDDM
```

Exact lookup ve düşük latency hedeflemelidir.

## 45.4. LSM Storage Engine

Temel storage profile:

```text
SortedRunDDM
JournalDDM
```

Write-heavy sistemlere optimize edilmelidir.

MemTable, immutable segments, Bloom filters ve compaction kullanılabilir.

## 45.5. Graph Storage Engine

Temel storage profile:

```text
GraphDDM
IndexDDM
```

Node, edge ve relationship traversal için kullanılmalıdır.

## 45.6. Time-Series Storage Engine

Temel storage profile:

```text
TimeSeriesDDM
ColumnarDDM
```

Timestamp range query, retention ve time partitioning desteklemelidir.

## 45.7. Hybrid storage

Bir database içerisindeki farklı tablolar farklı storage engine kullanabilmelidir.

Örneğin:

```text
users         -> RowPageDDM
analytics     -> ColumnarDDM
sessions      -> KeyValueDDM
event_logs    -> SortedRunDDM
relationships -> GraphDDM
measurements  -> TimeSeriesDDM
attachments   -> BlobDDM
```

İlk sürümde bütün storage engine'lerin transaction desteğini aynı anda tamamlamak zorunda değilsin.

Ancak ortak storage interface ve transaction sözleşmesini baştan doğru tasarla.

Desteklenmeyen cross-engine transaction işlemleri sessizce eksik atomicity ile gerçekleştirilmemelidir.

---

# 46. Page Manager

Page Manager disk tabanlı fiziksel page'lerin yönetiminden sorumludur.

Görevleri:

```text
Allocate page
Read page
Write page
Free page
Extend file
Validate checksum
Resolve page identity
Manage page generation
Track free space
```

Page ID fiziksel offset ile aynı olmak zorunda değildir.

Page directory veya page mapping kullanılarak relocation desteklenebilir.

Page types:

```text
DATA_PAGE
INDEX_PAGE
OVERFLOW_PAGE
CATALOG_PAGE
FREE_PAGE
LOB_PAGE
MANIFEST_PAGE
```

Page allocation ve free-space yönetimi crash-safe olmalıdır.

Page reuse sırasında stale reference riskini azaltmak için generation kullanılabilir.

Torn page, partial write ve checksum mismatch durumları ele alınmalıdır.

---

# 47. Record Manager

Record Manager mantıksal kayıt kimlikleri ve fiziksel saklama konumlarından sorumludur.

Destek:

```text
INSERT RECORD
UPDATE RECORD
DELETE RECORD
READ RECORD
RELOCATE RECORD
SCAN RECORDS
RESOLVE RECORD_ID
```

Stable record identity oluştur.

Örnek:

```text
RecordID
    Logical object identity

PhysicalLocation
    File / Segment
    Page ID
    Slot ID
    Generation
```

Record büyüdüğünde başka page'e taşınabilir.

Index'lerin ve referansların bozulmaması için mantıksal kayıt kimliği korunmalıdır.

Row schema ve physical layout version ayrı yönetilmelidir.

---

# 48. Buffer Pool ve Cache

DDM DB bütün verileri RAM'e yüklemek zorunda olmamalıdır.

Buffer Pool disk page'lerini bellekte yönetmelidir.

Özellikler:

```text
Page frames
Pin / unpin
Dirty page tracking
Eviction policy
Prefetch
Background flushing
Memory budget
Read-ahead
```

LRU, CLOCK veya uygun alternatif replacement algoritmalarını değerlendir.

Cache kategorileri:

```text
Page cache
Schema cache
Catalog cache
Index cache
Decoded value cache
Query plan cache
Column block cache
```

Cache invalidation açık bir modele dayanmalıdır.

Dirty page flush işlemi WAL ordering kurallarını ihlal etmemelidir.

---

# 49. Transaction System

DDM DB gerçek transaction altyapısına sahip olmalıdır.

Transaction lifecycle:

```text
BEGIN
ACTIVE
PREPARE, if required
COMMIT
ABORT
RECOVERY
```

ACID özellikleri:

```text
Atomicity
Consistency
Isolation
Durability
```

Her özelliğin hangi mekanizmayla sağlandığını ayrıntılı belgeleyin.

Özellikle:

- Birden fazla record mutation.
- Record ve index güncellemesi.
- Catalog mutation.
- Constraint enforcement.
- Crash sırasında incomplete transaction.
- Rollback.
- Savepoints.
- Commit failure.
- Disk full.
- Interrupted write.

senaryolarını test et.

Cross-engine transaction gerekiyorsa ortak transaction coordinator tasarla.

Her storage engine'in commit ve rollback kontratı açık olmalıdır.

---

# 50. WAL ve Recovery

DDM DB JournalDDM tabanlı Write-Ahead Logging kullanabilir.

Temel kural:

Kalıcı data page'e bir değişiklik yazılmadan önce o değişikliğin gerekli WAL kaydı durable hale getirilmelidir.

Commit cevabı, seçilen durability politikası gereğince commit record durable olmadan verilmemelidir.

Recovery:

```text
Open database
    |
Read recovery metadata
    |
Validate journal
    |
Identify relevant transactions
    |
Redo required operations
    |
Undo or discard incomplete work
    |
Restore consistency
```

Seçilen recovery algoritmasına göre undo/redo veya copy-on-write tabanlı recovery kullanılabilir.

Steal/no-steal ve force/no-force buffer policy kararlarını belgeleyin.

Gerekirse ARIES benzeri recovery yaklaşımlarını değerlendir.

Checkpoint:

```text
Checkpoint LSN
Active transactions
Dirty pages
Durable state information
```

içerebilir.

WAL rotation ve truncation ancak eski kayıtların recovery, snapshot veya replication için gerekli olmadığı doğrulandıktan sonra yapılmalıdır.

Crash recovery testlerinde işlem her olası yazma sınırında kesilebilmelidir.

---

# 51. MVCC ve Concurrency

DDM DB birden fazla okuyucu ve yazıcıyı yönetebilmelidir.

MVCC uygulanacaksa her record version aşağıdaki metadata'nın uygun alt kümesini taşıyabilir:

```text
BEGIN_VERSION
END_VERSION
CREATING_TRANSACTION
DELETING_TRANSACTION
PREVIOUS_VERSION_REF
```

Snapshot visibility kuralları kesin olarak tanımlanmalıdır.

Isolation seviyelerini ayrı ayrı değerlendir:

```text
READ COMMITTED
SNAPSHOT ISOLATION
SERIALIZABLE
```

Snapshot isolation ile serializable isolation aynı şey değildir.

Write skew, phantom reads, lost update ve dirty read gibi concurrency anomalilerini test et.

Concurrency altyapısı:

```text
Transaction locks
Row locks
Page latches
Index latches
Deadlock detection
Lock timeout
Version visibility
```

içerebilir.

MVCC eski version'ların sonsuza kadar tutulmasını gerektirmemelidir.

Vacuum veya garbage collection aktif snapshot'ların ihtiyaç duyduğu version'ları korumalıdır.

---

# 52. DDM DB Index Engine

Database index sistemi IndexDDM üzerine kurulmalıdır.

Desteklenen logical index türleri:

```text
PRIMARY
SECONDARY
UNIQUE
COMPOSITE
NESTED_PATH
FULL_TEXT
RANGE
HASH
BITMAP
```

Örnek nested path index:

```text
profile.address.city
```

DDM'nin nested veri modeli database içerisinde korunmalıdır.

Index key'leri arbitrary-precision INT ve UINT desteklemelidir.

Physical width farklılıkları logical equality'yi değiştirmemelidir.

Bir kayıt güncellendiğinde:

1. Eski index key belirlenir.
2. Yeni index key hesaplanır.
3. Constraint'ler kontrol edilir.
4. İlgili index entry'leri güncellenir.
5. Record mutation ve index mutation aynı transaction içinde yönetilir.

Index stale durumda bırakılmamalıdır.

Index rebuilding, online veya offline index creation ve recovery kuralları tanımlanmalıdır.

---

# 53. DDM Query Language

DDM DB için SQL benzeri veya uygun bağımsız DDM Query Language geliştir.

Query Language, DDM'nin mantıksal type sistemiyle doğrudan uyumlu olmalıdır.

Örnek:

```sql
CREATE TABLE users (
    id UINT WIDTH 3 GROW,
    name STRING VARIABLE,
    age UINT WIDTH 1,
    balance INT VARIABLE,

    PRIMARY KEY (id)
)
USING ROW_PAGE;
```

Bu sözdizimi başlangıç önerisidir.

`WIDTH` bir Type ID seçimi değildir.

`UINT WIDTH 3` ve `UINT WIDTH 8` aynı mantıksal UINT tipidir.

Columnar örneği:

```sql
CREATE TABLE analytics (
    event_id UINT ADAPTIVE,
    timestamp TIMESTAMP,
    event_name STRING DICTIONARY,
    duration UINT ADAPTIVE
)
USING COLUMNAR;
```

Desteklenecek temel işlemler:

```text
CREATE TABLE
ALTER TABLE
DROP TABLE
INSERT
UPDATE
DELETE
SELECT
CREATE INDEX
DROP INDEX
BEGIN
COMMIT
ROLLBACK
```

Query language aşağıdaki özellikleri değerlendirmelidir:

- Nested path access.
- LIST operations.
- MAP operations.
- NULL checks.
- MISSING checks.
- Type predicates.
- Arithmetic.
- Comparison.
- Sorting.
- Grouping.
- Aggregation.
- Joins.
- Subqueries.
- Parameterized statements.
- Prepared statements.
- Query limits.
- Transactions.
- Schema introspection.
- Explain plans.

Örnek nested query:

```sql
SELECT
    name,
    profile.address.city,
    inventory.item_id
FROM users
WHERE
    tags CONTAINS 'premium'
    AND balance > 1000;
```

NULL ve MISSING sorgu semantiği birbirinden ayrılmalıdır.

---

# 54. Query Parser, Binder ve Planner

Query işlemleri aşağıdaki aşamalardan geçmelidir:

```text
Lexer
Parser
Abstract Syntax Tree
Binder
Semantic Validation
Logical Plan
Optimizer
Physical Plan
Executor
```

Binder:

- Table resolution.
- Column resolution.
- Nested path resolution.
- Function resolution.
- Type checking.
- Schema validation.

gerçekleştirmelidir.

Logical plan:

```text
Scan
Filter
Projection
Join
Aggregate
Sort
Limit
```

gibi operator'ları temsil edebilir.

Physical plan:

```text
SequentialScan
IndexScan
ColumnarScan
HashJoin
NestedLoopJoin
MergeJoin
HashAggregate
SortAggregate
```

gibi storage-aware operator'lar seçebilir.

Optimizer:

```text
Predicate pushdown
Projection pruning
Index selection
Join ordering
Constant folding
Partition pruning
Cost estimation
```

uygulayabilir.

Plan kararları gerçek statistics ve ölçümler üzerinden verilmelidir.

---

# 55. Query Executor

Executor bütün verileri tek seferde materialize etmek zorunda olmamalıdır.

Aşağıdaki execution modellerini değerlendir:

```text
Iterator-based execution
Batch execution
Vectorized execution
Streaming execution
```

Row engine için record batch, columnar engine için column vector kullanımı mümkün olmalıdır.

Arbitrary-width integer işlemleri:

- Küçük değerlerde native fast path.
- Büyük değerlerde arbitrary-precision fallback.
- Checked aggregation.
- Safe comparison.

kullanmalıdır.

Örneğin SUM sonucunun kaynak sütun genişliğine sığması zorunlu değildir.

```text
Column element:
    UINT WIDTH = 1

SUM result:
    UINT WIDTH = 5
```

Sonuç yine UINT'tir.

Aggregate işlemleri overflow nedeniyle sessizce yanlış sonuç üretmemelidir.

---

# 56. Database constraints ve schema evolution

Desteklenecek constraint'ler:

```text
PRIMARY KEY
UNIQUE
NOT NULL
CHECK
FOREIGN KEY
DEFAULT
```

Arbitrary-precision integer constraint'leri fiziksel storage width ile karıştırılmamalıdır.

Bir UINT field'ın fiziksel genişliğinin 3 byte olması, mantıksal olarak maksimum değerinin 16.777.215 olmak zorunda olduğu anlamına gelmez; growth policy bunu belirler.

Schema migration:

```text
ADD FIELD
REMOVE FIELD
RENAME FIELD
CHANGE CONSTRAINT
CHANGE LOGICAL TYPE
CHANGE PHYSICAL WIDTH
CHANGE ENCODING
CHANGE STORAGE PROFILE
```

işlemlerini ayırt etmelidir.

Bazı migration'lar metadata-only olabilir.

Bazıları record rewrite veya index rebuild gerektirebilir.

Online migration uygulanacaksa eski ve yeni layout'ların concurrent erişim ve transaction kuralları tanımlanmalıdır.

---

# 57. Database dosya organizasyonu

DDM DB tek dosyalı veya çok dosyalı çalışma modlarına sahip olabilir.

## Tek dosyalı mode

```text
database.ddmdb

    Database Header
    Catalog
    Table storage sections
    Index sections
    Overflow sections
    Manifest
```

Journal gerekiyorsa ayrı durable dosyada veya özel crash-safe segment içerisinde bulunabilir.

## Çok dosyalı mode

```text
database/
    manifest
    catalog
    data segments
    index segments
    journal segments
    overflow segments
```

Bütün bileşenler uygun DDM profilleri kullanabilir.

Dosya uzantıları ve fiziksel directory düzeni specification sırasında belirlenmelidir.

Önerilen `.ddm` ve `.ddmdb` uzantıları kesinleşmiş zorunlu standartlar değildir.

File extension tek başına format tanıma için kullanılmamalıdır. Magic ve header doğrulanmalıdır.

---

# 58. Database maintenance

Aşağıdaki bakım işlemlerini tasarla:

```text
CHECKPOINT
VACUUM
COMPACT
REINDEX
ANALYZE
VERIFY
BACKUP
RESTORE
RECOVER
```

Vacuum:

- Eski record version'larını temizlemeli.
- Aktif snapshot'ları korumalı.
- Free space'i geri kazanabilmeli.

Compaction:

- Fragmentation azaltmalı.
- SortedRun segmentlerini birleştirebilmeli.
- Column delta'larını birleştirebilmeli.
- Crash-safe olmalı.

Backup:

- Consistent snapshot üretmeli.
- Incremental backup destekleyebilmeli.
- ImmutableDDM ve DeltaDDM'den yararlanabilmeli.
- Integrity verification yapabilmeli.

Restore:

- Database version kontrolü.
- Manifest verification.
- Missing segment detection.
- Journal replay, gerekiyorsa.
- Catalog ve index consistency kontrolü.

gerçekleştirmelidir.

---

# 59. Performans hedefleri

DDM için performans ölçümü gerçek ve tekrarlanabilir benchmark'lara dayanmalıdır.

Ölçülecek metrikler:

```text
Encoded size
Metadata overhead
Encode throughput
Decode throughput
Random access latency
Sequential scan throughput
Peak RAM
Allocation count
CPU usage
Disk reads
Disk writes
Write amplification
Read amplification
Startup latency
Compression ratio
```

DDM DB benchmark'ları:

```text
Single record insert
Batch insert
Point lookup
Range query
Update
Delete
Concurrent reads
Concurrent writes
Transaction commit
Rollback
Recovery time
Column aggregation
Index build
Compaction
```

Veri setleri:

- Küçük heterojen kayıtlar.
- Bir milyon benzer record.
- Büyük arbitrary-precision integer'lar.
- Çok farklı STRING uzunlukları.
- Tekrarlanan STRING değerleri.
- Sparse data.
- Nested records.
- Cyclic graph.
- Büyük binary blob.
- Zaman serileri.
- Numeric tensor.
- Database OLTP workload.
- Database OLAP workload.

Uygun alanlarda JSON, MessagePack, CBOR ve benzer serialization formatlarıyla karşılaştırma yap.

Columnar storage için uygun columnar formatlarla, database işlemleri için SQLite ve uygun alternatiflerle karşılaştırma değerlendir.

Farklı semantik ve durability garantilerine sahip sistemleri eşitmiş gibi karşılaştırma.

Gerçek benchmark yapılmadan performans üstünlüğü iddiasında bulunma.

---

# 60. Security ve güvenli binary parsing

DDM parser güvenilmeyen dosyaları açabilmelidir.

Aşağıdaki risklere karşı koruma geliştir:

```text
Integer overflow
Buffer overflow
Out-of-bounds read
Out-of-bounds write
Use-after-free
Malformed header
Invalid widths
Corrupt lengths
Invalid offsets
Overlapping sections
Invalid UTF-8
Invalid type IDs
Duplicate registry IDs
Recursive nesting attacks
Cyclic reference attacks
Decompression bombs
Excessive allocation
Hash collision denial of service
Malformed bytecode
Untrusted function execution
```

Her parser allocation öncesinde length ve resource limits kontrolü yapmalıdır.

Bir reference graph'ın döngü içermesi tek başına geçersiz değildir. Ancak traversal ve materialization algoritmaları döngüleri güvenli yönetmelidir.

Varsayılan limits:

```text
Maximum file size
Maximum logical value length
Maximum allocation
Maximum nesting depth
Maximum registry entries
Maximum decoded elements
Maximum decompression ratio
Maximum runtime instructions
Maximum function recursion
```

konfigüre edilebilir olmalıdır.

Limit aşıldığında açık ve yapılandırılmış error döndürülmelidir.

---

# 61. Error model

DDM yapılandırılmış bir hata sistemi kullanmalıdır.

Örnek kategoriler:

```text
INVALID_MAGIC
UNSUPPORTED_VERSION
UNSUPPORTED_PROFILE
UNSUPPORTED_ENCODING
INVALID_HEADER
INVALID_WIDTH
INVALID_LENGTH
TRUNCATED_INPUT
INVALID_OFFSET
TYPE_MISMATCH
SCHEMA_VIOLATION
WIDTH_OVERFLOW
REFERENCE_ERROR
CHECKSUM_MISMATCH
RESOURCE_LIMIT
UNSUPPORTED_FEATURE
EXECUTION_DENIED
TRANSACTION_CONFLICT
DATABASE_CORRUPTION
```

Error metadata mümkün olduğunda şunları içermelidir:

```text
Error code
File offset
Section ID
Field ID
Schema ID
Expected value
Actual value
Context
```

Malformed data nedeniyle undefined behavior oluşmamalıdır.

Parser hataları, recoverable database hataları ve fatal corruption hataları ayrılmalıdır.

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

# 63. Önerilen proje organizasyonu

Bağımsız ve modüler bir repository yapısı oluştur.

```text
DDM/
├── CMakeLists.txt
├── README.md
├── LICENSE
├── CHANGELOG.md
│
├── specification/
│   ├── index.md
│   ├── terminology.md
│   ├── logical-model.md
│   ├── type-system.md
│   ├── binary-format.md
│   ├── header.md
│   ├── registries.md
│   ├── root-modes.md
│   ├── containers.md
│   ├── schemas.md
│   ├── references.md
│   ├── canonical-encoding.md
│   ├── compatibility.md
│   ├── security.md
│   ├── profiles/
│   ├── encodings/
│   ├── runtime/
│   └── database/
│
├── include/
│   └── ddm/
│
├── src/
│   ├── core/
│   ├── types/
│   ├── bigint/
│   ├── binary/
│   ├── registry/
│   ├── schema/
│   ├── encoding/
│   ├── profiles/
│   ├── references/
│   ├── storage/
│   ├── access/
│   ├── codecs/
│   ├── security/
│   ├── runtime/
│   ├── optimizer/
│   ├── validation/
│   ├── converter/
│   ├── analyzer/
│   └── database/
│       ├── catalog/
│       ├── pages/
│       ├── records/
│       ├── buffer/
│       ├── indexes/
│       ├── engines/
│       ├── transactions/
│       ├── wal/
│       ├── recovery/
│       ├── mvcc/
│       ├── concurrency/
│       ├── query/
│       │   ├── lexer/
│       │   ├── parser/
│       │   ├── binder/
│       │   ├── planner/
│       │   ├── optimizer/
│       │   └── executor/
│       └── maintenance/
│
├── tools/
│   ├── cli/
│   ├── inspect/
│   ├── convert/
│   ├── validate/
│   └── benchmark/
│
├── examples/
├── test-vectors/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── conformance/
│   ├── fuzz/
│   ├── property/
│   ├── security/
│   ├── compatibility/
│   ├── database/
│   └── crash-recovery/
│
├── benchmarks/
├── docs/
└── scripts/
```

Bu yapı öneridir.

Gereksiz klasör ve dosyalar oluşturarak yapay modülerlik yaratma.

Doğrudan bağımlı bileşenler mantıklı şekilde birleştirilebilir.

---

# 64. Test stratejisi

DDM için yalnızca birkaç happy-path unit test hazırlamak yeterli değildir.

Aşağıdaki test kategorileri zorunludur.

## 64.1. Golden binary vectors

Her desteklenen profil ve encoding için sabit binary örnekler oluştur.

Testler:

```text
Decode known bytes -> expected logical data
Encode logical data -> expected canonical bytes
Decode encoded data -> original logical data
```

şeklinde çalışmalıdır.

Her hex örneğinin offset, count ve LENGTH değerleri programatik olarak doğrulanmalıdır.

## 64.2. Integer boundary tests

Aşağıdaki sınırları test et:

```text
127 -> 128
255 -> 256
32767 -> 32768
65535 -> 65536
16777215 -> 16777216
Maximum native unsigned value -> larger value
-128 -> -129
```

Ayrıca 9, 17, 33, 100 ve daha fazla byte gerektiren arbitrary-precision integer'ları test et.

## 64.3. STRING tests

```text
Empty string
ASCII
UTF-8 multibyte characters
Embedded null
Very long string
Invalid UTF-8
Fixed capacity overflow
Offset table corruption
Dictionary corruption
```

## 64.4. Collection tests

```text
Heterogeneous list
Homogeneous variable-width list
Homogeneous fixed-width list
Nested mixed list
Map with mixed values
Tuple with schema
Set uniqueness
Empty collection
Large collection
```

## 64.5. Schema tests

```text
Optional fields
Nullable fields
Missing fields
Default values
Schema evolution
Physical width growth
Unknown fields
Invalid type
Rollback after invalid mutation
```

## 64.6. Reference tests

```text
Shared object
Cyclic object
Dangling reference
Cross-section reference
Reference relocation
Duplicate identity
Deleted object
```

## 64.7. Fuzzing

Header, registry, descriptor, TYPE, LENGTH, OFFSET ve COUNT alanlarını rastgele mutate et.

Malformed input altında:

```text
No crash
No undefined behavior
No unchecked allocation
No out-of-bounds access
```

hedeflenmelidir.

## 64.8. Database crash tests

Her kritik yazma aşamasında database process'ini kes.

Örnek:

```text
After WAL append
Before WAL flush
After WAL flush
During page write
Before commit record
After commit record
During checkpoint
During compaction
During catalog update
```

Recovery sonrası committed transaction'ların durability'si ve incomplete transaction'ların uygun rollback/visibility davranışı doğrulanmalıdır.

## 64.9. Concurrency tests

```text
Concurrent readers
Concurrent writers
Reader during update
Write-write conflict
Deadlock
Snapshot visibility
Index consistency
Vacuum during active snapshot
```

---

# 65. CLI araçları

DDM dosyalarının incelenebilmesi için bağımsız CLI oluştur.

Örnek komutlar:

```bash
ddm inspect file.ddm

ddm validate file.ddm

ddm dump file.ddm --hex

ddm dump file.ddm --logical

ddm info file.ddm --sections

ddm analyze file.ddm

ddm optimize input.ddm output.ddm

ddm convert input.ddm output.ddm --profile columnar

ddm extract container.ddm --section 03

ddm benchmark
```

Database CLI:

```bash
ddmdb create database.ddmdb

ddmdb inspect database.ddmdb

ddmdb query database.ddmdb

ddmdb verify database.ddmdb

ddmdb recover database.ddmdb

ddmdb backup database.ddmdb backup.ddm
```

CLI komutları öneridir.

CLI stable exit codes, machine-readable output ve verbose diagnostic mode desteklemelidir.

---

# 66. Geliştirme aşamaları

Bütün sistemi aynı anda yüzeysel olarak gerçekleştirmeye çalışma.

Her aşamada çalışan, test edilmiş ve belgelenmiş bir temel oluştur.

## Phase 1 — Specification Foundation

- Terminology.
- Logical type model.
- Header grammar.
- Registry grammar.
- ID/LENGTH/VALUE.
- Conditional TYPE usage.
- Root modes.
- Integer representation.
- STRING representation.
- Resource limits.
- Error model.

## Phase 2 — Binary Core

- Safe reader.
- Safe writer.
- Arbitrary-precision INT ve UINT.
- Header parser.
- Field Registry.
- StandardDDM.
- Nested collections.
- Binary test vectors.

## Phase 3 — Basic Profiles

- SchemaDDM.
- PackedDDM.
- HomogeneousSequence.
- FixedRecordArray.
- ContainerDDM.
- BlobDDM.
- Offset tables.
- Width tables.

## Phase 4 — Advanced Encoding

- Dictionary.
- RLE.
- Bit packing.
- Delta.
- Frame-of-reference.
- Block adaptive.
- Sparse encoding.
- Canonical encoding.

## Phase 5 — Storage Foundation

- Section manager.
- Stable references.
- Lazy access.
- Memory mapping.
- Immutable storage.
- Delta storage.
- Chunking.
- Overflow storage.

## Phase 6 — Database Core

- Database catalog.
- Page Manager.
- Record Manager.
- RowPageDDM.
- Buffer Pool.
- Primary index.
- Basic CRUD.

## Phase 7 — Transactions

- JournalDDM.
- WAL.
- Recovery.
- Commit.
- Rollback.
- Concurrency control.
- Crash testing.
- Secondary indexes.

## Phase 8 — Query Engine

- Lexer.
- Parser.
- AST.
- Binder.
- Planner.
- Executor.
- Nested path query.
- Aggregation.
- Joins.
- Explain plans.

## Phase 9 — Advanced Storage Engines

- ColumnarDDM.
- Columnar engine.
- KeyValueDDM.
- SortedRunDDM.
- LSM engine.
- GraphDDM.
- TimeSeriesDDM.
- EventDDM.
- TensorDDM.
- SparseDDM.

## Phase 10 — Runtime

- Function Registry.
- FunctionRef.
- Dependency Registry.
- DDM-IR specification.
- Bytecode verification.
- VM.
- Universal arithmetic.
- Capability model.
- Portable functions.

FunctionRef ve runtime metadata'sı Phase 1 specification'ında göz önünde bulundurulmalıdır. Tam execution engine'in daha sonra geliştirilmesi buna engel değildir.

## Phase 11 — Tooling ve Stabilization

- Analyzer.
- Optimizer.
- Converter.
- Validator.
- CLI.
- Performance benchmarks.
- Security audit.
- Cross-platform builds.
- Conformance tests.
- Documentation.

---

# 67. Engineering standartları

Geliştirme sırasında aşağıdaki kurallara uy:

- Büyük ve monolitik değişikliklerden kaçın.
- Görevleri küçük ve bağımsız mantıksal aşamalara böl.
- Her anlamlı tamamlanan geliştirmeyi ayrı atomic commit ile kaydet.
- Commit mesajlarını İngilizce Conventional Commits biçiminde yaz.
- Test, docs, refactor, feature ve fix değişikliklerini gerektiğinde ayrı commit'lere böl.
- Çalışmayan ara durumları zorunlu olmadıkça commit etme.
- Gereksiz veya yapay commit üretme.
- Her aşamada mevcut testlerin bozulmadığını doğrula.
- Public interface ve binary format değişikliklerini belgele.
- Native kodda undefined behavior'dan kaçın.
- Gereksiz third-party dependency kullanma.
- Platforma özel optimizasyonları portable fallback ile destekle.
- Unsupported özellikleri implement edilmiş gibi gösterme.
- Placeholder implementasyonların durumunu açıkça belirt.
- Benchmark sonuçları uydurma.
- Test geçmeden testin başarılı olduğunu iddia etme.

Performance-critical code için uygun olduğunda:

```text
SIMD
Cache-friendly layouts
Batch processing
Memory pooling
Arena allocation
Zero-copy views
Memory mapping
Lazy decoding
Sequential I/O
Parallel scanning
```

değerlendir.

Ancak optimizasyonlar logical type semantics, güvenlik veya binary compatibility'yi bozmamalıdır.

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

# 70. Nihai teslim beklentisi

Projenin sonucunda aşağıdaki çıktılar hazırlanmalıdır:

```text
Complete DDM Specification

DDM Reference Core

Safe Binary Reader and Writer

Arbitrary-Precision INT and UINT

StandardDDM

SchemaDDM

PackedDDM

All Specialized DDM Profiles or Clearly Documented Extension Points

DDM Registry System

DDM Reference System

DDM Encoding Library

DDM Storage Layer

DDM Runtime Specification and Implementation

DDM Database Engine

DDM Query Language

DDM CLI

Analyzer

Validator

Converter

Optimizer

Documentation

Examples

Binary Test Vectors

Conformance Suite

Security Tests

Fuzz Tests

Database Crash Recovery Tests

Benchmarks

Build and Release Infrastructure
```

Teslim raporu her bileşenin gerçek durumunu göstermelidir:

```text
Implemented
Tested
Partially implemented
Specification only
Extension point
Not implemented
```

Eksik bir bileşeni tamamlanmış gibi gösterme.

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
