# Echoes Marketplace · Merchandise · EC — Ana aktarım ve kabul matrisi

Sürüm 0.1 — 30 Kasım 2026. **Çalışma belgesi; nihai denetim veya satış onayı değildir.**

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
