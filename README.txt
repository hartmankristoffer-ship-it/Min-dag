MIN DAG – INSTALLATION PÅ ANDROID

Det här paketet är en PWA (Progressive Web App).

1. Publicera innehållet i mappen på en statisk HTTPS-webbplats.
   Exempel: GitHub Pages, Netlify, Cloudflare Pages eller annan vanlig webbhosting.
2. Öppna den publicerade adressen i Chrome på Android.
3. Tryck på webbläsarens meny (⋮).
4. Välj "Installera app" eller "Lägg till på startskärmen".
5. Appen får ikonen "Min dag" och öppnas som en fristående app.

VIKTIGT OM DATA
- Dina dagboksdata och mål sparas lokalt på telefonen.
- Appen fungerar offline efter första besöket.
- Om du rensar webbplatsdata i Android/Chrome kan loggen försvinna.
- Använd därför Exportera backup ibland.

UPPDATERINGAR
Om appen ligger kvar på samma webbadress kan index.html, sw.js och övriga filer
ersättas med en ny version. Dina lokalt sparade data ligger kvar eftersom de
är knutna till samma webbplats/origin.

FILER
index.html
manifest.webmanifest
sw.js
icon-192.png
icon-512.png
