# Mimari karar günlüğü

| Konu | Durum | Sonuç ve doğrulama |
|---|---|---|
| İlk okuyucu uyumluluğu | Kullanıcı onayladı | StandardDDM, SchemaDDM ve PackedDDM birlikte zorunlu. Üçü için ayrı sonuç yayımlanır. |
| Zorunlu profil düzenleri | Kullanıcı onayladı | Üç profilde taslakta listelenen tüm düzenler kapsanır. Her düzenin en az bir bağımsız okuma vakası olur. |
| Karma dosya uyumluluğu | Açık | Bir dosyada birden fazla profil mimari hedeftir. ContainerDDM okumanın ilk uyumluluk beyanına dahil edilmesi henüz kararlaştırılmadı. |
| Bootstrap ve ID tahsisleri | Taslak | Örnek 16 byte header ile büyük header ve genişletilmiş ID gereksinimleri birlikte değerlendirilir. Tahsis tablosu onaylandığında vektörler sürümlenir. |
| Yazıcı uyumluluğu | Açık | Okuyucu kapsamından bağımsız olarak yazıcının üretmesi gereken düzenler ve bunu belirten beyan tanımlanacak. |

Her yeni karar için kaynak bölümünü, seçenekleri, gerekçeyi, eski dosyalara etkisini, etkilenen depoları ve kabul testini yaz. Bir kararı değiştiren kayıt önceki karara bağlanır. Bölüm 69’daki 17 inceleme sorusunun sonuçları, ilgili kural onaylanmadan önce karar kayıtlarına işlenir.
