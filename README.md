# Matrilo web sitesi

Matrilo uygulamasının Türkçe ve İngilizce destek, gizlilik ve kullanım koşulları sayfaları. Düz HTML ve tek bir `style.css`; derleme adımı yok.

Yayın: Settings → Pages → `main`, `/ (root)`. Adres: https://brksp.github.io/matrilo-website/

- Gizlilik metni uygulamanın yaptığını birebir anlatmalı. Uygulamaya yeni bir veri akışı girerse iki dildeki `privacy.html` ve tarihi güncellenir.
- Destek sayfasındaki düğme adları uygulamanın `Localizable.xcstrings` dosyasından gelir.
- Uygulama ve App Store Connect bu adresleri kullanır, dosya adlarını değiştirmeyin.

## Alan adına taşımak

Sayfalar arası bağlantılar göreli olduğu için dosyalar değişmeden başka bir adreste çalışır.

- GitHub Pages'te kalıp alan adı eklemek: Settings → Pages → Custom domain. GitHub eski `github.io` adresini yeni alan adına yönlendirir.
- Başka bir yere (ör. Cloudflare Pages) taşımak: dosyaları orada yayınlayın, `privacy.html` içindeki "Bu web sitesi" bölümünü güncelleyin ve uygulamanın eski sürümleri için bu siteyi açık bırakın.
