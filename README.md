# ddm-spec

Standardın sahibi. Tip anlamını, binary grameri, profil sınırlarını ve uyumluluk beyanını sürümlendirir.

İlk teslim belgelemedir. Uygulama ve test sonuçları henüz yayımlanmadı.

- [Repo hedefleri ve kabul ölçütleri](ROADMAP.md)
- [Teknik dayanaklar](DESIGN.md)
- [Çalışma kuralları](AGENTS.md)
- [Program yol haritası](ROADMAP-PROGRAM.md)

- [Özgün 71 bölüm](SOURCE.md)
- [Gereksinim ve repo eşlemesi](COVERAGE.md)
- [Onaylanan ve açık kararlar](DECISIONS.md)

## Bileşenler

- C++ referans okuyucu ve yazıcı, registry, encoding, dosya depolama ve CLI araçlarının sahibidir. [ddm-core](https://github.com/YoungLionOrganization/ddm-core)
- Kalıcı sayfalar, katalog, işlem, recovery, indeks, sorgu dili ve yürütme motorunun sahibidir. [ddm-db](https://github.com/YoungLionOrganization/ddm-db)
- Fonksiyon metadata’sını doğrulayan, DDM-IR yükleyen ve açık çağrıyla çalıştıran runtime’ın sahibidir. [ddm-runtime](https://github.com/YoungLionOrganization/ddm-runtime)
- Uygulamadan bağımsız uygunluk vektörleri, beklenen hatalar, birlikte çalışabilirlik ve sürüm kanıtlarının sahibidir. [ddm-conformance](https://github.com/YoungLionOrganization/ddm-conformance)
