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
- **Netværket afgør om det virker overhovedet.** Se afsnittet nedenfor.
- **Delingen er ikke krypteret ud over WebRTC's egen DTLS-SRTP.** Den er altså
  krypteret undervejs, men der er ingen autentificering af hvem der ser med.

## Netværk: hvornår virker det, og hvornår gør det ikke

Billedet går direkte mellem de to maskiner. Det kræver, at de kan nå hinanden —
og det kan de ikke altid.

Tryk **Tjek mit netværk** på afsender-siden. Den spørger to forskellige
STUN-servere om din offentlige adresse:

- **Samme port fra begge** → almindelig NAT. Direkte forbindelse virker.
- **Forskellig port fra hver** → *symmetrisk NAT*. Direkte forbindelse er
  umulig, uanset hvor siden er hostet. Det kræver en TURN-server, som relayer
  billedet. Uden den virker det kun på din egen maskine.

Symptomet på symmetrisk NAT uden TURN: modtageren står på "Leder efter
afsenderen" eller får beskeden om at forbindelsen ikke kan komme igennem,
mens det virker fint, hvis du åbner linket på den maskine der deler.

### Hvis der skal TURN til

Der er et markeret sted øverst i `index.html` til `iceServers`. En TURN-server
kræver enten et abonnement hos en udbyder eller en selvhostet `coturn`.

Vær opmærksom på, at med TURN løber billedet gennem udbyderens servere i
stedet for direkte. Mediet er krypteret undervejs (DTLS-SRTP), men det er
stadig et tredjepartsled. **I DR-sammenhæng er det et værktøjsvalg, der bør
forbi Koncernindkøb, og en databehandling, der bør forbi Jura — før det
bruges til andet end test.**

Den gratis "Open Relay"-TURN, som mange guides peger på, var ved sidste
afprøvning ikke til at nå på nogen port. Regn ikke med den.

## Afhængigheder

- [PeerJS 1.5.4](https://peerjs.com) (MIT), hentes fra unpkg-CDN i `<head>`.
  Skal den virke uden internet-CDN, så hent `peerjs.min.js` ned ved siden af filen
  og ret `src` til det lokale filnavn.
