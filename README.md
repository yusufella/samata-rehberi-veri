# Şamata Rehberi — yama verisi

Şamata Rehberi uygulamasının her açılışta indirdiği oyun verisi. Uygulama bu sayede yeni yama
için App Store'a sürüm göndermeden güncel kalır.

| Yol | İçerik |
|---|---|
| `v1/bundle.json` | Şampiyonlar, eklentiler (resmi Türkçe adlar, kademe, bu yamanın havuzunda olup olmadığı, sade Türkçe açıklamalar, asistan etiketleri) ve editör seçimleri. `v1` veri biçiminin sürümüdür. |
| `icons/<id>.png` | Eklenti ikonları; uygulamada gömülü olmayan (sonradan eklenen) eklentiler için. |

Uygulama dosyayı jsDelivr CDN üzerinden okur:
`https://cdn.jsdelivr.net/gh/yusufella/samata-rehberi-veri@main/v1/bundle.json`

**Elle düzenlemeyin.** Bu depo, uygulama deposundaki `Veri güncelle` iş akışı tarafından her hafta
otomatik güncellenir; değişiklikler orada (`app/src/data/`) yapılır.

Şamata Rehberi was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by
Riot Games. Riot Games does not endorse or sponsor this project.
