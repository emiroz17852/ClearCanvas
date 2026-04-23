# ClearCanvas ImageServer: Siyah (Dark) Tema Ekleme

Bu projede tema altyapısı zaten var ve tema adı `~/App_Themes/<TemaAdi>` klasöründen yükleniyor.

## 1) Yeni tema klasörünü oluştur

`Default` temasını baz alarak `Dark` klasörü oluştur:

```bash
cp -R ImageServer/Web/Application/App_Themes/Default ImageServer/Web/Application/App_Themes/Dark
```

## 2) Koyu renk CSS override ekle

`ImageServer/Web/Application/App_Themes/Dark/StyleSheets/Global.css` içine (dosyanın sonuna) aşağıdaki gibi override'lar ekle:

```css
html, body {
  background: #121212 !important;
  color: #e6e6e6 !important;
}

a, a:link, a:visited {
  color: #8ab4f8;
}

input, select, textarea {
  background-color: #1f1f1f !important;
  color: #f2f2f2 !important;
  border: 1px solid #3a3a3a !important;
}

/* Grid/başlık gibi açık alanları koyulaştır */
.GridView, .DataGrid, .MainContentPanel, .SearchPanel {
  background-color: #1a1a1a !important;
  color: #e6e6e6 !important;
}
```

> Not: ClearCanvas tema paketinde çok sayıda PNG/GIF arka plan resmi kullanır. Tam bir dark theme için `images/` altındaki açık renkli görsellerin de koyu versiyonlarıyla değiştirilmesi gerekir.

## 3) Temayı aktif et

Kodda fallback tema `Default` olarak tanımlıdır. `IThemeManager` extension yoksa bu değer kullanılır.

Dark temayı sistematik açmak için iki seçenek var:

- **Hızlı yol:** `Default` klasörünü dark olacak şekilde düzenlemek.
- **Temiz yol (önerilen):** `IThemeManager` implement edip kullanıcı/tenant/cookie bazlı olarak `"Dark"` veya `"Default"` döndürmek.

## 4) Temayı kodla seçmek (örnek)

Örnek `IThemeManager` implementasyonu:

```csharp
using System.Web.UI;
using ClearCanvas.Common;
using ClearCanvas.ImageServer.Web.Common;

[ExtensionOf(typeof(ThemeManagerExtensionPoint))]
public class SiteThemeManager : IThemeManager
{
    public string GetTheme(Page page)
    {
        // Örn: cookie / kullanıcı ayarı / querystring kontrolü
        return "Dark";
    }

    public string GetDefaultTheme()
    {
        return "Dark";
    }
}
```

Bu extension yüklendiğinde `ThemeManager.ApplyTheme(page)` çağrılarında `Dark` teması uygulanır.

## 5) DICOM Viewer'a (WebViewer) nasıl uygularım?

Bu repoda viewer entegrasyon endpoint'leri mevcut; tipik adresler:

- Standalone HTML5 viewer: `~/Pages/WebViewer/ViewHtml/Default.aspx`
- Embedded HTML5 viewer: `~/Pages/WebViewer/ViewHtml/EmbeddedDefault.aspx`
- Studies içinden entegre HTML5 viewer: `~/Pages/Studies/ViewHtml/Default.aspx`

Uygulama adımları:

1. **Viewer shell sayfasına dark class ekle**
   - Viewer master/shell tarafında `body` veya root container için `theme-dark` class'ı ver.
2. **Viewer CSS override dosyası oluştur**
   - Örn: `Pages/WebViewer/ViewHtml/Styles/theme-dark.css`
   - Canvas dışı UI öğeleri (toolbar, thumbnail panel, metadata panel, menüler) için koyu renkler tanımla.
3. **Mevcut viewer CSS sonrası yükle**
   - `theme-dark.css` mutlaka mevcut viewer stillerinden sonra include edilmeli.
4. **İkon/PNG varlıklarını koyu tema ile uyumlu hale getir**
   - Özellikle toolbar ikonları ve panel arka planları için açık renkli asset'leri değiştir.

Örnek CSS başlangıcı:

```css
body.theme-dark {
  background: #111;
  color: #e8e8e8;
}

body.theme-dark .toolbar,
body.theme-dark .leftPanel,
body.theme-dark .rightPanel,
body.theme-dark .thumbStrip {
  background-color: #1b1b1b;
  border-color: #333;
}

body.theme-dark .toolbar button {
  color: #f2f2f2;
  background: #262626;
  border: 1px solid #3b3b3b;
}
```

> Not: Bu kaynak ağacında `Pages/WebViewer/*` dosyaları görünmüyorsa, viewer modülü ayrı paket/repo olarak deploy ediliyor olabilir. Bu durumda aynı dark yaklaşımını viewer paketinde uygulamalısın.

## 6) Kademeli geçiş önerisi

1. Önce sadece CSS override ile başla (`Global.css` + viewer tarafı `theme-dark.css`).
2. En çok görünen sayfalar için (`Studies`, `Admin`, `WorkQueue`) ilgili CSS dosyalarını koyu tonlara çek.
3. Son aşamada `images/` altındaki açık arka planları koyu varlıklarla değiştir.

