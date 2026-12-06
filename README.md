# Skærmdeling

Én HTML-fil. Du åbner siden, trykker **Start deling**, vælger skærm/vindue/fane,
og får et link. Den du sender linket til ser din skærm live, så længe du deler.

Billedet går **peer-to-peer** (WebRTC) direkte mellem de to browsere — det passerer
ikke nogen server.

## Sådan kommer den online

Siden skal ligge på en **https-adresse**, ellers vil browseren ikke give adgang til
skærmen, og modtageren kan ikke åbne et link. Vælg én:

**GitHub Pages** (gratis, permanent URL)
1. Opret et repo, læg `index.html` i roden, push.
2. Settings → Pages → Source: `main` / `root`.
3. Siden ligger på `https://<brugernavn>.github.io/<repo>/`.

**Cloudflare Pages / Netlify** — træk mappen ind på deres "deploy"-side.

**Lokalt + tunnel** (hvis den ikke skal ligge offentligt)
```
python -m http.server 8000
cloudflared tunnel --url http://localhost:8000
```
Cloudflared printer en midlertidig https-adresse du kan dele.

## Sådan bruges den

Linket er **fast**. Du sender det én gang, og det virker hver gang du deler.

| Dig | Modtageren |
|---|---|
| Åbn siden — dit faste link står øverst | Åbner linket, kan gemme det |
| Kopiér det og send det (kun første gang) | Lader fanen stå åben |
| Tryk **Start deling**, vælg skærm | Billedet dukker op af sig selv |
| Tryk **Stop deling** | Går tilbage til at vente |
| Start igen senere | Fanger billedet igen uden genindlæsning |

Flere kan åbne det samme link samtidig.

### Om det faste link

Rum-id'et er 16 tilfældige tegn og ligger i din browsers `localStorage` —
ikke i kildekoden, som jo er offentlig. Linket er altså fast **uden** at
kunne gættes.

- Rydder du browserdata, laves et nyt id, og du skal sende linket igen.
- Deler du fra en anden maskine eller browser, får du et andet link.
- **Lav nyt link** skifter id'et med det samme, hvis det er havnet et forkert
  sted. Det gamle holder op med at virke.

## Det du skal vide

- **Åbn den i en rigtig browser.** Chrome, Edge eller Firefox — ikke i en
  indlejret browser-rude (forhåndsvisning i en app, webview, elektron-vindue).
  Indlejrede ruder kan ikke vise skærmvælgeren, og kaldet afvises med
  `NotAllowedError`, præcis samme fejl som når man selv trykker Annullér.
- **Flere skærme** håndteres af browserens egen vælger: fanen *Hele skærmen*
  viser hver skærm som sit eget miniaturebillede. Undervejs kan du skifte med
  "Del i stedet"-knappen i sharing-bjælken. Under eksempelbilledet står der
  hvilken flade og opløsning der faktisk deles.
- **Linket er hemmeligheden.** Alle med linket kan se din skærm, mens du deler.
  Id'et er tilfældigt og nyt hver gang du starter, så gamle links dør af sig selv —
  men der er ingen adgangskode. Del kun med dem du mener.
- **Lyd** følger kun med i Chrome og Edge, og kun hvis du deler en fane eller hele
  skærmen og krydser "Del lyd af" i dialogen. Firefox og Safari sender ikke systemlyd.
- **Signalering** (kun kontaktoplysninger, ikke billedet) går via PeerJS'
  gratis offentlige broker, `0.peerjs.com`. Skal det holdes helt internt,
  kan man køre `peerjs-server` selv og pege `new Peer(..., {host, port, path})` derhen.
- **Stramme netværk.** Uden en TURN-server fejler forbindelsen for et mindretal af
  netværkskombinationer (typisk firma-VPN og symmetrisk NAT). Der er et markeret
  sted øverst i scriptet til at indsætte TURN-oplysninger.
- **Delingen er ikke krypteret ud over WebRTC's egen DTLS-SRTP.** Den er altså
  krypteret undervejs, men der er ingen autentificering af hvem der ser med.

## Afhængigheder

- [PeerJS 1.5.4](https://peerjs.com) (MIT), hentes fra unpkg-CDN i `<head>`.
  Skal den virke uden internet-CDN, så hent `peerjs.min.js` ned ved siden af filen
  og ret `src` til det lokale filnavn.
