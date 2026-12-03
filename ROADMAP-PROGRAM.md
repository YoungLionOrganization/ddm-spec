# DDM program yol haritası

İlk teslim beş deponun belgeleridir. Aşağıdaki aşamalar geliştirme sırasını gösterir. İlk okuyucu sürümünün kabulü üç profilin tüm düzenlerine bağlıdır. Daha geç aşamaya yazılmış bir encoding bu düzenlerden biri için gerekliyse o düzenin testinden önce tamamlanır.

Bütün sistemi aynı anda yüzeysel olarak gerçekleştirmeye çalışma.

Her aşamada çalışan, test edilmiş ve belgelenmiş bir temel oluştur.

## Phase 1 — Specification Foundation

**Aşama kabul ölçütü.** Header ve registry örnekleri byte düzeyinde elle çözümlenir.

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

**Aşama kabul ölçütü.** Pozitif ve negatif integer sınırları, nested kayıtlar ve kısaltılmış girdiler sınanır.

- Safe reader.
- Safe writer.
- Arbitrary-precision INT ve UINT.
- Header parser.
- Field Registry.
- StandardDDM.
- Nested collections.
- Binary test vectors.

## Phase 3 — Basic Profiles

**Aşama kabul ölçütü.** Üç profilin tüm düzenleri için gramer ve bağımsız okuma vakası eşlenir.

- SchemaDDM.
- PackedDDM.
- HomogeneousSequence.
- FixedRecordArray.
- ContainerDDM.
- BlobDDM.
- Offset tables.
- Width tables.

## Phase 4 — Advanced Encoding

**Aşama kabul ölçütü.** Her encoding için ters dönüşüm ve uygunsuz parametre testi geçer.

- Dictionary.
- RLE.
- Bit packing.
- Delta.
- Frame-of-reference.
- Block adaptive.
- Sparse encoding.
- Canonical encoding.

## Phase 5 — Storage Foundation

**Aşama kabul ölçütü.** Relocation sonrasında referans ve snapshot kapsamı doğrulanır.

- Section manager.
- Stable references.
- Lazy access.
- Memory mapping.
- Immutable storage.
- Delta storage.
- Chunking.
- Overflow storage.

## Phase 6 — Database Core

**Aşama kabul ölçütü.** Yeniden açılan katalogdan aynı kayıtlar okunur.

- Database catalog.
- Page Manager.
- Record Manager.
- RowPageDDM.
- Buffer Pool.
- Primary index.
- Basic CRUD.

## Phase 7 — Transactions

**Aşama kabul ölçütü.** Crash sonrası WAL tekrar oynatma ve indeks tutarlılığı kanıtlanır.

- JournalDDM.
- WAL.
- Recovery.
- Commit.
- Rollback.
- Concurrency control.
- Crash testing.
- Secondary indexes.

## Phase 8 — Query Engine

**Aşama kabul ölçütü.** Aynı sorgu alternatif planlarda aynı sonucu verir.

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

**Aşama kabul ölçütü.** Her yeni motor için ortak veri kümesiyle doğruluk ve maliyet raporu çıkarılır.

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

**Aşama kabul ölçütü.** Doğrulayıcı, capability ve bütçe testleri geçer.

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

**Aşama kabul ölçütü.** Platform sonuçları, benchmark yöntemi ve gerçek bileşen durumları yayımlanır.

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


## İlerleme takibi

Aşama kapanırken ilgili repo, sürüm, commit ve doğrulama raporunu buraya bağla. Açık karara bağımlı işler karar günlüğünü referans alır. Performans karşılaştırmasında veri kümesini, donanımı, sürümleri, ölçülen gecikmeyi, throughput ve bellek kullanımını bildir.
