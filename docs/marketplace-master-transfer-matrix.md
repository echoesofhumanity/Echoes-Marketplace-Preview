# Echoes Marketplace · Merchandise · EC — Ana aktarım ve kabul matrisi

Sürüm 0.5 — 30 Kasım 2026. **Çalışma belgesi; nihai denetim veya satış onayı değildir.**

Kaynak main: 7c086133690e9037e0b6e83e1cb845c19720836c; feature: dcaa532ebb04122e2cdb6cd3f10fb2efbc6739dc; kabul edilmiş önizleme: c4f1c02ce229f9cdf6f40f861286950347370ac9. Kaynaklar: https://github.com/echoesofhumanity/Echoes-5/tree/7c086133690e9037e0b6e83e1cb845c19720836c ve https://github.com/echoesofhumanity/Echoes-5/tree/dcaa532ebb04122e2cdb6cd3f10fb2efbc6739dc. FEATURE: öneki ikinci kaynağı belirtir. Aşağıdaki durumlar önceki kaynak incelemeleri ve kullanıcı kabulüne dayanır; bu commit ile test çalıştırılmadı.

## Koruma ve çalışma disiplini
Echoes-5 main, Admin V3, yedekler, Oracle, radyo, yönetim kurulu ve üretim veritabanı değişmez. Kurumsal fonlama kapsam dışıdır; bireysel bağış yok. Gerçek ödeme/satış kapalı. Dijital ürünler önce, fiziksel sonra. Bir değişiklik → test → commit. Kaynak envanteri aday dosyaları gösterir; içerik denetimi tamamlandı anlamına gelmez.

## İşlev matrisi
| ID | Alan | Kaynak | Mevcut kanıt/durum | Aktarım veya yeni geliştirme | Kabul testi |
|---|---|---|---|---|---|
| 01 | Kimlik | sections/marketplace/hero.html; sections/merchandise/products.html | Sinematik V3.3 kabul; hikâyeler kısmi | Altı renk, insan emeği, doğrulanmış üretici; kişisel isimleri kurumsal kimlikte kullanma | Mobil/masaüstü görsel kabul |
| 02 | Reyonlar | sections/marketplace/stores.html | Kısmi | Sanat, müzik, kitap, merchandise, öğrenme, emek/hizmet; dijital öncelik | Altı reyon, doğru kategori ve boş durum |
| 03 | Koleksiyonlar | sections/marketplace/collections.html | Eksik | Tematik ve çok üreticili koleksiyon, Echoes edisyonları | Ürün kimliği ve üretici korunur |
| 04 | Üretici/mağaza | docs/marketplace-multi-store-architecture.md; docs/marketplace-storefront-read-model.md | Yerel çok ürün testi kabul | Bağımsız mağaza, sahiplik, izinli profil, askıya alma; üretici onayı ürünlerden ayrı | İki üretici, çok mağaza, yetkisiz erişim reddi |
| 05 | Mal kabul | assets/js/producer-publication-policy-v1-synthetic.js; producer-product-portal-v1.html | Sentetik kabul; 13 test tanımlı | 7 rol; gerekçeli karar, kendi kendini onaylama yasağı, merchandise ek onay, revizyon, askıya alma boşluğu | 13 eski test + askıya alma ve sunucu kimliği |
| 06 | Ürün/varyant | sections/merchandise/products.html; assets/data/marketplace-catalog.json | Renk/beden kabul | S M L XL; tee Ivory Sand Terracotta; hoodie Terracotta Cocoa Rust; 1990/2490/1490/990 EC; SKU, malzeme, ölçü, bakım, teslimat | Varyant ve fiyat doğrulama |
| 07 | Görseller | producer-image-upload-v1-isolated-preview.html; producer-unified-flow-v1-synthetic-test.html | 6 görsel, kapak, kaldırma, yerel kalıcılık kabul | 6 adet, 10 MiB, JPEG PNG WebP AVIF GIF; kapak/sıra onayı korur, içerik değişimi yeniden onay; sunucu doğrulama | Tekil silme/değişim, çoklu ekleme, mobil, erişim |
| 08 | Keşif | sections/marketplace/search.html; sections/marketplace/featured.html | Arama/filtre/favori mevcut | Kaynak dil, mağaza, eser, koleksiyon araması; favori hesap senkronu | Dokuz dil, boş sonuç, doğru reyon |
| 09 | Sepet | assets/js/marketplace-selection.js; assets/js/marketplace-cart.js | V4.6 kabul | 50 satır, 1–99, sıfır onaylı silme, varyant anahtarı, güvenli tamsayı; eski 60 dk TTL ile kalıcı sepet uzlaştırılacak; sunucu yeniden fiyatlama | Çoklu ürün/varyant, 99, 0, yenileme, eski fiyat |
| 10 | Stok | docs/marketplace-v2-stock-reservation-concurrency-contract.md; docs/marketplace-v2-global-lock-order-and-seller-concurrency.md | Gerçek stok yok; izole yarış testi geçmişte başarılı | Cüzdan→sıralı satıcı→sıralı ürün kilidi, varyant stok, atomik rezervasyon, son birim, süre dolumu otomatik iade yok; TTL kararı açık | İki alıcı son birim; yetersiz stok/bakiye; eşzamanlı askıya alma |
| 11 | Sipariş | assets/js/marketplace-synthetic-order.js; docs/marketplace-v2-atomic-checkout-contract.md | V4.7.3/4 yerel DEMO numara ve takip kabul | Ödeme öncesi kalıcı sunucu kimliği, normalize sepet, idempotency, durum geçmişi, üretici alt siparişleri | Tekrar aynı sipariş, farklı sepet aynı anahtar reddi, yenileme |
| 12 | EC | sections/marketplace/economy.html; ec-wallet-preview.html; docs/ec-wallet-ledger-contract.md | Orijinal staging okuma; yeni entegrasyon eksik | 100 EC = 1 USD; 12 Ekim 2026 referansı 100 EC=49.29 TRY/0.893 EUR/0.755 GBP; fiat sadece EC alımı; immutable ledger | Dört para, tam sayı, bakiye/işlem geçmişi |
| 13 | Ödeme | docs/ec-wallet-72-hour-launch-gates.md; docs/ec-wallet-ledger-contract.md | Yeni geliştirme | Sağlayıcı ve hukuki uygunluk onayı; hosted ödeme, doğrulanmış webhook, tutar/para/merchant, idempotency, chargeback; kart saklama yok | Sandbox başarılı/başarısız/tekrar/sahte webhook; gerçek ödeme kapalı |
| 14 | İptal/iade | docs/marketplace-v2-ec-ledger-debit-reversal-contract.md; tests/marketplace-v2-postgres-cancel-race.sh | Yeni önizlemede eksik | Ödenmemiş iptal EC hareketi yok; ödenmiş uygun rezervasyonda tek ters kayıt, tek stok iadesi, clearing void; tüketilmiş ve kısmi iade ayrı politika | Çift iptal, yabancı sipariş, taşma, tüketilmiş rezervasyon |
| 15 | Dağılım | docs/marketplace-v2-allocation-rounding-test-vectors.md; docs/marketplace-v2-unsplit-test-only-policy-2026-10-18.md | Sentetik unsplit onaylı; gerçek dağılım açık | Üretici bazında G, floor operasyon ve yardım, kalan üreticiye; operasyon ≤300 bps; 70/27/3 örnek onaysız; gerçek politika ayrı onay | 12 vektör, toplam korunur, çok üretici |
| 16 | Mutabakat | docs/marketplace-v2-synthetic-ledger-reconciliation-contract-2026-10-19.md; docs/marketplace-v2-reporting-compatibility-audit.md | İzole kanıt; yeni eksik | Açılış + journal = bakiye; tek debit/reversal; legacy/V2 rapor ayrımı, dedup, rollback | Her işlem sonrası mutabakat ve hata enjeksiyonu |
| 17 | Dijital | FEATURE:assets/data/marketplace-digital-first-two-prelaunch.json; FEATURE:assets/js/marketplace-digital-delivery-readiness.js; FEATURE:assets/js/marketplace-unified-demo-cart.js | Sentetik sepet var; gerçek satış kilitli | 900/500/1200 EC; hak/lisans/bölge/özel dosya; PDF EPUB checksum; ücretsiz mevcut metni ücretli özel eser diye sunma; tüm dijital türler | Hak yoksa satış yok; yetkisiz indirme yok; dosya bütünlüğü |
| 18 | Fiziksel | docs/marketplace-multi-store-architecture.md; sections/merchandise/products.html | Konsept | Ülke uygunluğu, teslimat, kargo, takip, vergi, iade; gerçek stok ve üretici doğrulama | Ülke engeli, teslimat, iade; fiziksel satış sonra |
| 19 | Hesap/güvenlik | tests/marketplace-v2-real-security.sql; tests/marketplace-v2-real-auth-boundary.sql | Yerel hesap görünümü; gerçek auth eksik | Sunucu kimliği, RLS, minimum yetki, sahiplik, gizlilik; fixture kimliği üretime açılmaz | İki gerçek test kimliği, doğrudan yazma reddi |
| 20 | Dil/erişim | assets/js/i18n.js; tests/marketplace-language-switch-contract.test.js | 18 sözlük 2781 anahtar dolu; preview ayrı anahtar | echoes.language, canonical event, EN fallback, AR RTL, portal sırası, tüm dinamik metin, reduced motion | 9 dil, 5 sipariş durumu, Chrome/Safari, taşma |
| 21 | Academy/Media | docs/ec-wallet-ledger-contract.md | Yeni ortak entegrasyon gereksinimi | Aynı EC cüzdanı ve ödeme sağlayıcısı; ayrı bakiye yok; mevcut modüllere izinsiz dokunma | Ortak hesap ve işlem kaydı; yetki ve regresyon |
| 22 | Test/entegrasyon | docs/marketplace-v2-final-test-gate-2026-10-19.md; tests/marketplace-v2-unsplit-reference.test.mjs | 15/15 JS, 13/13 statik, 4 PG fixture geçmişte başarılı; release NO-GO | Eski testleri yeniden çalıştır, gerçek V2 staging izole doğrula, kullanıcı kabulü, tek değişiklik→test→commit; main yalnız onayla | Tüm kapılar, rollback, güvenlik, ödeme kapalı |

## Açık kararlar ve engeller
- Rezervasyon TTL ve expiry çözümü; kalıcı sepetin eski 60 dakika kuralıyla uyumu.
- Gerçek finansal dağılım, üretici hakları, masraf/vergi ve iade politikası; örnek oranlar gerçek politika değildir.
- Ödeme sağlayıcısı, hukuki uygunluk ve güvenli EC yükleme onayı.
- Ürün revizyonunda fiyat/stok/lisans/teslimat değişikliklerinin onay kuralları.
- Gerçek V2 şema/RPC, yetkilendirme ve staging testleri; fixture başarısı üretim onayı değildir.
- Önizleme dijital demo sepeti gerçek satış yetkisi vermez. İlk iki eserde haklar ve özel teslimat bekliyor.

## Denetim kapısı
- [x] Main ve feature ağaçları, dal başları kayıt altına alındı.
- [x] 22 alan için ilk işlev matrisi oluşturuldu.
- [ ] Aday dosyaların tamamının içerik/dependency denetimi ve dosya bazlı durum kaydı.
- [ ] İlgili 27 dalın main ile farkı ve kayıp düzeltmelerin doğrulanması (yedekler kapsam dışı).
- [ ] Preview kaynaklarıyla işlev bazında tam eşleme, eski testlerin yeniden çalıştırılması.
- [ ] Kullanıcı kabulü; bundan sonra V4.7.5 ve sonraki uygulama işleri.

Bir sonraki denetim: feature dijital yayın/teslimat SQL ve JS dosyaları, test dalı farkları, ardından kalan SQL ve görsel düzeltme dalları. Her yeni bulgu bu matrise işlenir. Durumlar: tasarım, kod, fixture test, staging test, kullanıcı kabulü ve üretim onayı ayrı tutulur.

## V0.2 — Dijital yayın ve teslimat ayrıntılı kabul paketi
Kaynak sabiti: dcaa532ebb04122e2cdb6cd3f10fb2efbc6739dc. İncelenen JS: marketplace-digital-publication-policy.js, marketplace-digital-delivery-readiness.js, marketplace-digital-prelaunch-adapter.js. Sözleşme: docs/marketplace-digital-prelaunch-acceptance.md. D3 SQL taslağı yürütülmemiştir.

| ID | Korunacak kural | Kabul |
|---|---|---|
| D01 | draft→submitted→reviewed→approved→published; pause, withdraw, reject, revise geçişleri | Geçersiz geçiş reddi |
| D02 | Creator yalnız kendi kaydını submit/withdraw/revise; reviewer ve publisher kendi eserini onaylayamaz | Yabancı ve öz onay reddi |
| D03 | Doğrulanmış üretici, yayın rızası, hak incelemesi, İngilizce lokalizasyon, onaylı preview, private deliverable, lisans, bölge; yayın için mağaza published | Her eksik koşul ayrı reddedilir |
| D04 | Ürün-manifest kimliği eşleşir; hak onayı, lisans, bölge, private storage, server_entitlement_only, malware scan passed, file review approved | Her eksik alan ready=false; checkout daima false |
| D05 | Kitap PDF ve EPUB, private object key, 64 küçük hex SHA256, pozitif güvenli byte sayısı, doğru MIME | Bozuk format/hash/boyut reddi; diğer dijital türlerde format politikası ayrıca tasarlanır |
| D06 | Public view security_invoker + security_barrier; published listing/store, creator verified/consent, EN localization, preview ve deliverable, checkout false; store/creator eşleşmesi | Draft/paused/withdrawn/uygunsuz sahiplik görünmez |
| D07 | D3 view PUBLIC/anon/authenticated revoke; ayrı least-privilege endpoint gerekir; private object key, rights evidence, private subject ID gizli | Doğrudan erişim reddi, gizli alan sızıntısı yok |
| D08 | Mevcut katalog/seçim/sepet/sipariş modüllerini kullan; lisans adet sınırı; gerçek ödeme kapalı | Ortak hesaplama, 1–99 yalnız lisans izinliyse; duplicate/cancel |
| D09 | Buyer library, receipt preview, support/refund, entitlement expiry/revocation, kısa ömürlü özel URL ve erişim audit | Yetkisiz indirme reddi; GitHub Pages özel teslimat değildir |
| D10 | D1 audit, D2 schema, D3 projection, D4 detail, D5 cart, D6 library, D7 languages/browser, D8 operations, D9 final live gate | D1–D8 checkout false; D9 explicit approval + G1–G10 |

Mevcut preview sentetik sepeti gerçek yetki değildir. Yeni ortak sepet motoru ile orijinal D1 yeniden kullanım şartı arasındaki fark açık entegrasyon borcudur. Gerçek ödeme, hak ve teslimat kapıları tamamlanmadan açılmaz. Bu revizyon kaynak incelemesidir, test çalıştırılmadı.

## V0.3 — Stok, atomik işlem ve finansal bütünlük
Kaynak: Echoes-5 main 7c086133690e9037e0b6e83e1cb845c19720836c, docs/sql/marketplace-staging-v2-*.DRAFT.sql. 13 taslağın ilgili güvenlik hükümleri tarandı; SQL yürütülmedi. Aşağıdaki kabul maddeleri uygulama tamamlandı anlamına gelmez.

| ID | Kaynak dosya öneki (marketplace-staging-v2-) | Zorunlu kural / kabul |
|---|---|---|
| F01 | cart-normalization | JSON dizi, 1–50 satır, UUID, 1–99 tamsayı, duplicate reddi; yeni varyant kimliğiyle uyarlanacak |
| F02 | atomic-checkout | Auth, wallet lock, buyer+idempotency, canonical digest, aynı anahtar farklı sepet reddi, legacy wallet-global anahtar çakışması reddi |
| F03 | atomic-checkout | Sıralı satıcı/ürün kilitleri, verified seller, satışa açık ürün, seller değişirse retry, sunucu fiyatı, güvenli tamsayı, yeterli stok/bakiye |
| F04 | atomic-checkout | Sipariş, satır, rezervasyon, stok, debit, event tek transaction; herhangi bir hata tam rollback |
| F05 | atomic-cancel | Wallet→order→product kilidi, buyer ownership, debit ve event kanıtı, rezervasyon cardinality, uygun durum, tek restock/reversal/void |
| F06 | reservation-transition-guards | İlk state reserved; satır miktarı eşleşir; kimlik, miktar, zamanlar değişmez; delete yasak; release/consume geçişleri denetlenir |
| F07 | order-lifecycle-guards | İlk created; kimlik/tutar değişmez; delete yasak; yalnız izinli geçişler |
| F08 | integrity-guards; consolidated-integrity-guards | Satırlar immutable, event append-only; deferred order/line toplam mutabakatı; örtüşen trigger taslakları birlikte körlemesine kurulmaz |
| F09 | ledger-event-reconciliation | Siparişe ait doğru buyer wallet; yabancı wallet yok; tek orijinal debit/created event; created için cancellation kanıtı yok; cancelled için reversal/event zorunlu |
| F10 | seller-allocations; allocation-reconciliation | EC, pozitif gross, negatif olmayan bileşenler, operasyon cap, satıcı bazında line/allocation/order toplamları deferred mutabakat |
| F11 | allocation-transition-guards | İlk pending, kimlik ve tutarlar immutable, delete yasak; void yalnız sipariş iptalinde |
| F12 | unsplit-clearing | UNSPLIT-TEST-ONLY-v0, test_only true, pending/voided, order amount eşleşmesi, delete yasak; gerçek üretici tahsisi değildir |
| F13 | rpc-access-guards | PUBLIC/anon erişimi kapalı, authenticated grant ancak açık onay ve tam test sonrası; SECURITY DEFINER owner/search_path/overload denetimi |

### Açık teknik çelişkiler ve kabul engelleri
- Eski UUID ürün bazlı normalizasyon varyant stok kimliğine genişletilmeli; aynı ürün farklı varyant kabul, aynı varyant duplicate normalize/reject sözleşmesi kesinleştirilmeli.
- Eski split allocation ve daha yeni unsplit test clearing alternatiflerdir; aynı işlemde iki model kurulmaz. Gerçek oranlar onaysızdır.
- Legacy ledger operation CHECK ve wallet-global idempotency uyumluluğu doğrulanmadan gerçek ledger yazılmaz.
- Taslakların başındaki RAISE güvenlik kilitleri kaldırılmaz; yeni izole migration paketi ayrı incelenir.
- Privileged writer, expiry TTL, tüketilmiş rezervasyon iadesi, gerçek auth/RLS, eşzamanlı satıcı askıya alma ve rollback testleri açık.
- D2 dijital SQL ile JS arasında revise olayı farkı var: JS revise destekliyor, review_events action CHECK içermiyor. D3 view yalnız asset varlığını denetliyor; onay/scan kanıtı için ek sunucu koşulları gerekli. Bu farklar giderilmeden gerçek yayın yok.

### Kabul kanıtı
F01–F13 için olumlu/olumsuz test, son birim iki alıcı, çift iptal, aynı wallet eşzamanlı debit, stale price, foreign cancel, rollback ve mutabakat zorunlu. Bu revizyonda test çalıştırılmadı. Sonraki adım: kalan schema/izole journal ve dal farklarının denetimi.

## V0.4 — Bağımsız katalog, sipariş şeması ve izole EC journal
Kaynak sabiti: Echoes-5 main 7c086133690e9037e0b6e83e1cb845c19720836c. Üç ek SQL dosyasının constraint, FK, erişim ve bütünlük hükümleri tarandı.

| ID | Kaynak (docs/sql/) | Kabul şartı |
|---|---|---|
| S01 | marketplace-staging-v2-independent-catalog.DRAFT.sql | staging/test_only, verified seller bağlantısı, EC pozitif güvenli fiyat, negatif olmayan stok, revision, publication/rights/policy/fulfilment gates; legacy katalog değişmez |
| S02 | marketplace-staging-multi-item-v2.DRAFT.sql | auth buyer FK, buyer+idempotency unique, 64 hex digest, EC güvenli total, created/cancelled, cancellation consistency |
| S03 | aynı | product+seller composite FK, 1–99 qty, unit/subtotal güvenli ve arithmetic check, order/product unique; varyant anahtarı için genişletilecek |
| S04 | aynı | order event reference unique, order/event_type unique, actor FK; geniş yaşam döngüsü için ayrı event tasarımı |
| S05 | aynı | bir satır bir reservation, composite line/order/product FK, expiry>reserved_at, reserved/released/consumed, release/consume consistency; expiry otomatik release değildir |
| S06 | marketplace-v2-isolated-synthetic-wallet-journal.REVIEW.sql | fixture buyer unique, opening/balance güvenli ve nonnegative, test_only; legacy wallet/ledger FK yok; opening immutable |
| S07 | aynı | checkout_debit negatif, checkout_reversal pozitif, wallet/request_key unique, wallet/order/operation unique, journal immutable |
| S08 | aynı | deferred balance ve order entries reconciliation; opening+sum journal=balance, tek debit/reversal; yanlış kanıtta rollback |
| S09 | üç kaynak | RLS, doğrudan erişim revoke; izole journal FORCE RLS ve service_role revoke; TRUNCATE ve privileged owner ayrıca denetlenir |

Açık farklar: bağımsız katalog stok alanı ürün bazlıdır; variant SKU ve stok gerekir. Taslak order status yalnız created/cancelled; teslimat, iade, dijital entitlement ve ödeme öncesi sipariş niyeti için ayrı güvenli yaşam döngüsü gerekir. Fixture wallet gerçek EC değildir. Üç taslak da kurulum onayı olmadan yürütülemez. V0.3 ile birlikte 16 SQL kaynağının ilgili hükümleri kayıtlıdır; tam migration/runtime testi yapılmadı. Sonraki denetim: geçmiş dalların diff ve test envanteri.

## V0.5 — Geçmiş dalların ilk Git fark denetimi
27 ilgili dalın tamamı main 7c086133690e9037e0b6e83e1cb845c19720836c ile GitHub compare API üzerinden karşılaştırıldı. Hepsi diverged. Ahead/behind ortak ataya göre commit sayısıdır; işlevin main'de eksik olduğunu kanıtlamaz. Tam dal adları ve SHA kaynak envanterindedir.

| Dal kısa adı | Ahead | Behind |
|---|---:|---:|
| single-image-remove | 1 | 17 |
| single-image-replace | 1 | 16 |
| image-append | 1 | 18 |
| cover-gallery-sync | 1 | 7 |
| mobile-two-column | 1 | 6 |
| mobile-grid-v3 | 1 | 5 |
| dictionary-offset | 1 | 21 |
| target-selector-i18n | 1 | 12 |
| gallery-cinematic | 1 | 11 |
| portrait-frame | 1 | 10 |
| compact-controls | 1 | 9 |
| customer-gallery | 1 | 14 |
| image-order-cover | 1 | 15 |
| image-policy-nine-language | 1 | 24 |
| image-policy-integration | 2 | 26 |
| producer-portal-isolated | 51 | 57 |
| unified-label-fix | 1 | 22 |
| unified-flow | 1 | 23 |
| marketplace-v2-ec-experience | 38 | 4 |
| product-image-i18n | 3 | 29 |
| merchandise-cart-dialog | 5 | 558 |
| gallery-localized-destination | 1 | 13 |
| image-controls-root-cause | 1 | 8 |
| default-text | 1 | 19 |
| file-picker | 1 | 22 |
| localization | 1 | 20 |
| isolated-acceptance | 24 | 558 |

Öncelikli ek kaynaklar:
- producer-product-portal-v1-isolated: 17 değişen dosya; tests/producer-v1-{approval-gates,publication-gates,reviewer-gates,ui-static-check}.py, üç SQL fixture, workflow ve implementation contract. İçerik/test sonucu henüz doğrulanmadı.
- test/marketplace-v2-isolated-acceptance: 11 değişen dosya; tests/marketplace-v2-{core-acceptance,isolated-acceptance,local-jwt,postgres-infrastructure,security-boundary,two-buyer-rls}.py; üç SQL fixture ve iki workflow. İçerik/test sonucu henüz doğrulanmadı.
- merchandise-synthetic-cart-dialog-transition: merchandise.html, browser test ve workflow; 558 behind, kör merge yasak.
- marketplace-v2-ec-experience: 23 değişen dosya; dijital yayın/teslimat ve birleşik sepet kaynakları; 38 ahead/4 behind.
- Görsel/yerelleştirme dalları: tekil silme/değiştirme/append, file picker, kapak, sıra, iki sütun, mobil grid, portrait badge, compact controls, müşteri galerisi, hedef reyon ve sözlük düzeltmeleri. Fonksiyon düzeyinde main/preview eşlemesi henüz açık.

Sonraki kapı: iki izole test dalındaki fixture/test sözleşmelerini okuyup kabul matrisiyle eşleştir; ardından görsel davranışların main/preview karşılaştırması. Dal fark denetimi tamamlandı, içerik denetimi tamamlanmadı. Uygulama kodu ve test ortamı değiştirilmedi.

## V0.6 — Geçmiş Python kabul testleri
10 test dosyasının assert/denial/PASS hükümleri incelendi; çalıştırılmadı. Kaynaklar: producer-product-portal-v1-isolated 46ee3d862a3d060ffc354e5a0fc2440a0e7e5e9d; marketplace-v2-isolated-acceptance 0a0ca37fa7f44c859df027ce98f632d255d0d230.

| ID | tests/ kaynak (.py) | Kabul senaryosu |
|---|---|---|
| T01 | producer-v1-approval-gates | pending/forged seller, self approval, foreign asset reddi; approved seller izin; suspension product/asset blok |
| T02 | producer-v1-publication-gates | bağımsız Marketplace/Merchandise onayları birlikte; curator bypass reddi; content revision+1, iki onay invalidation, revision rollback reddi, yeniden bağımsız onay, suspension ikisini blok |
| T03 | producer-v1-reviewer-gates | reviewer rolü, self review reddi, audited decisions, repeat denial, suspension |
| T04 | producer-v1-ui-static-check | gerekli kontrol ID, synthetic/noindex, JS syntax; eski fixture storage/network yasağı yeni kalıcı demo ile aynı kapsam değil |
| T05 | marketplace-v2-core-acceptance | iki buyer/connection son stok tek kazanan, stock/journal/balance; repeat cancel, refund, void, foreign cancel reddi ve değişmeyen kayıtlar |
| T06 | marketplace-v2-isolated-acceptance | disposable DB preflight, protected DSN/API reddi, installed schema şartı, iki connection race, private RPC HTTP denial |
| T07 | marketplace-v2-local-jwt | localhost only, iki gerçek local Auth user, signed JWT, missing/forged/modified denial, PostgREST checkout/replay, foreign cancel, owner refund, overspend denial, journal/clearing/reservation |
| T08 | marketplace-v2-postgres-infrastructure | disposable PG17, iki bağımsız session last-unit row lock |
| T09 | marketplace-v2-security-boundary | browser roles schema/wallet/raw RPC denial, executor NOLOGIN NOBYPASSRLS, 8 FORCE RLS; gerçek JWT parity iddiası yok |
| T10 | marketplace-v2-two-buyer-rls | iki fixture identity yalnız kendi wallet/order/lines/reservation/journal/clearing; kimlik yoksa sıfır kayıt |

Yeni açık fark: preview tek target alanı ile bağımsız iki yayın onayını temsil etmiyor; target bazlı approval/publication state ve revision bağını koru. Eski statik test storage yasağı izole fixture kapsamına aittir, yeni persistent demo için uyarlanmış güvenlik testi gerekir. Local JWT test kodu gerçek production doğrulaması değildir. SQL fixture ve CI run kanıtları henüz incelenmedi. Sonraki: fixture ve workflow incelemesi, ardından preview/main görsel ve dil davranış eşlemesi. Test çalıştırılmadı, uygulama kodu değişmedi.

## V0.7 — Denetim kapanışı ve uygulama sırası
Altı SQL fixture ve üç CI workflow ilgili hükümleri incelendi. Producer fixture: FORCE RLS, approved seller insert, reviewer/curator ayrı yetki, caller revision değişikliği yasak, target bazlı publication. V2 fixture: sekiz tablo, izole wallet/journal/clearing, checkout/cancel, replay ve stock/balance guards; local API wrapper auth kimliği, raw schema erişimi kapalı. CI: disposable PostgreSQL 17 ve local Supabase JWT testleri. Bu turda CI çalıştırılmadı; eski run sonuçları doğrulanmadı.

Kullanıcı talebi: denetim döngüye dönüşmeyecek. Geniş kaynak taraması burada kapanır; açık fonksiyon eşlemesi ve test kanıtı ilgili uygulama paketi sırasında çözülür. Bu kapanış tüm işlevlerin eşleştiği iddiası değildir.

| Sıra | Uygulama paketi | Kabul kapısı |
|---|---|---|
| 1 | V4.7.5 izole stok ve sipariş motoru, varyant kimliği | son birim, çok varyant, replay, stok/bakiye rollback, mevcut sepet regresyonu |
| 2 | İzole EC debit/refund ve rezervasyon | tek iade, journal mutabakatı, expiry fail closed, gerçek EC yok |
| 3 | Üretici/ürün/reyon bağımsız onayları ve görsel davranışları | revision, suspension, role, 6 görsel, cover, remove/replace/append, mevcut başarılı testler |
| 4 | Dijital teslimat ve fiziksel sipariş takip | hak/lisans, entitlement, teslimat, iptal/iade |
| 5 | Ortak EC satın alma arayüzü ve sağlayıcı sınırı | dört referans para birimi, verified webhook tasarımı, Academy/Media reuse, gerçek para kapalı |
| 6 | Dokuz dil, storefront, portal/standalone ve mobil regresyon | canonical locale, RTL, Chrome/Safari, mevcut görsel kimlik |
| 7 | İzole backend kabul ve nihai teslim | fixture/CI yeniden çalıştırma, güvenlik, açık üretim onayı |

Her paket: tek değişiklik→test→commit; başarısız testte kök neden. Echoes-5 main, Admin V3, backup, Oracle, gerçek EC ve ödeme korunur. İlk paket için mevcut preview kodu okunarak yalnız gerekli modül geliştirilir; geniş denetim tekrarlanmaz.


## Mandatory acceptance additions — 2026-12-03
- GALLERY-06: Producer intake supports cover plus five additional images; storefront detail must show all approved actual images (1–6), preserve cover/order, swipe and enlargement, retain draft/history on unpublish. No fabricated images. Cover/order changes preserve approval; actual content changes require review. End-to-end browser acceptance pending.
- GEO-PHYSICAL-01: Initial physical delivery country allowlist TR, US, CA, ZA, MA, IE, GB (duplicate Morocco removed; GB interpreted as UK, confirm if England-only intended). Product-level approved delivery destinations, explicit customer destination, storefront availability, cart revalidation and checkout enforcement; no inference from UI language. Digital products exempt from physical logistics restrictions, subject to existing rights/territory rules. No shipping rates or actual logistics availability assumed. Implementation and acceptance pending.
- Both gates mandatory before final acceptance; no production writes or live payment authorization.
