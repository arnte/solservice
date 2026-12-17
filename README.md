# ☀️ Arntes solservice

En enkel webapp som viser hvor mye dagslys det er der du er – laget for mobil først.

👉 **Prøv den her: [arnte.github.io/solservice](https://arnte.github.io/solservice/)**

## Funksjoner

- **Dagslys** for valgt sted og dato (tt:mm:ss), med soloppgang og solnedgang
- **Endring siden i går** (mm:ss)
- **Endring siden solverv** – fra vintersolverv til sommersolverv vises økningen siden vintersolverv, og fra sommersolverv til neste vintersolverv vises nedgangen siden sommersolverv
- **Sola gjennom døgnet** – graf over solas høyde, med Odas tegning der sola står nå. Dra i grafen for å flytte sola til et annet klokkeslett. X-aksen viser 12 timer når dagen er kortere enn 12 timer, ellers hele døgnet
- **Mer om dagen** (utvidbar) – demring, skumring, når sola står høyest, lys inkludert tusmørke, endring siden solverv og dager siden like lyst
- **Merkedager** – banner når dagslyset passerer en ny halvtime, ved solsnu og ved vårjevndøgn
- **Datovelger** med piler for forrige og neste dag, og «Tilbake til i dag»
- **Del solmeldingen** – lager et 1080×1920 px PNG-bilde med gjennomsiktig bakgrunn. På mobil åpnes delingsmenyen (f.eks. Instagram), på PC lastes bildet ned
- **Sol-grafikk** av Arnte, tegnet av Oda 10 år <3 – også brukt som faneikon og hjemskjerm-ikon

## Sted

- Appen bruker **posisjonen der du er** automatisk. Første gang vises en lasteindikator mens posisjonen hentes
- Trykk på **stedsknappen øverst til høyre** for å søke etter et annet sted, med forslag mens du skriver (som på yr.no)
- Et sted du har søkt opp, huskes til du velger **«Bruk min posisjon»** igjen
- Avslår du posisjon, kan du fortsatt søke etter sted

## Nøyaktighet

Beregningene bruker [NOAA Solar Calculator](https://gml.noaa.gov/grad/solcalc/)-algoritmen og er nøyaktige til omtrent ±30 sekunder sammenlignet med timeanddate.com for norske breddegrader. Tidene vises i nettleserens tidssone.

## Bruk

Åpne [arnte.github.io/solservice](https://arnte.github.io/solservice/) i nettleseren. Siden kan legges til på hjemskjermen på iPhone og Android.

Vil du kjøre den selv, legg `index.html` og `face.png` i samme mappe og publiser dem, f.eks. med GitHub Pages. Posisjon krever at siden ligger på https.

## Teknisk

- Ren HTML/CSS/JavaScript i én fil – ingen avhengigheter, ingen build-steg
- All solberegning skjer lokalt i nettleseren
- Stedssøk via [Photon](https://photon.komoot.io/) (OpenStreetMap-data)
- Stedsnavn for posisjonen din via [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/)
- Stedssøk og stedsnavn trenger nett; selve beregningene gjør det ikke
- Valgt sted lagres i nettleseren (localStorage)

## Kreditering

- Solberegning: [NOAA Solar Calculator](https://gml.noaa.gov/grad/solcalc/)
- Stedsdata: © [OpenStreetMap](https://www.openstreetmap.org/copyright)-bidragsytere, via Photon og Nominatim
- Sol-grafikk: tegnet av Oda
- Instagram: [@arntessolservice](https://www.instagram.com/arntessolservice/)
- Takk til Ola Erlien Dalløkken for hjelp med redesign
