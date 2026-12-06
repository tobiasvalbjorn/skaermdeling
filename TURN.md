# TURN: hvad der skal til, og hvad det koster

Notat til beslutning. Undersøgt 6. december 2026.

## Hvorfor det er nødvendigt

Målt på afsenderens netværk: to forskellige STUN-servere giver samme
offentlige IP, men **forskellig port**. Det er symmetrisk NAT. En direkte
peer-to-peer-forbindelse kan ikke etableres udefra, uanset hvor siden hostes.

Konsekvens uden TURN: delingen virker kun, hvis modtageren sidder på samme
maskine som afsenderen. Alt andet — telefon, anden PC, andet netværk —
hænger på "Leder efter afsenderen".

En TURN-server løser det ved at relaye trafikken gennem en server, som begge
parter kan nå.

## Hvad netværket kan nå (målt)

| Vært | Port | Når igennem |
|---|---|---|
| turn.cloudflare.com | 3478 | ja |
| turn.cloudflare.com | 5349 | ja |
| turn.cloudflare.com | 443 | ja |
| global.turn.twilio.com | 3478 | ja |
| global.turn.twilio.com | 443 | ja |
| staticauth.openrelay.metered.ca | 80 / 443 / 3478 | **nej** |

Netværket blokerer altså ikke TURN som sådan. Den gratis Open Relay-server,
som de fleste guides peger på, svarer bare ikke længere på nogen port — den
kan ikke bruges, og det bør ikke tages som tegn på at TURN ikke virker her.

## Muligheder

### 1. Cloudflare Realtime TURN — bedste tekniske pasform

- Pris: **$0,05 per GB** udgående. Gratis kun sammen med deres SFU, som vi
  ikke bruger.
- Porte: UDP 3478/443, TCP 3478/80, TLS 5349/443. Bred dækning af stramme
  firewalls.
- Anycast, globalt net. Kører ikke i Cloudflares Kina-net.
- Grænser per session: >50-100 Mbps, >5-10 kpps. Rigeligt til skærmdeling.

**Kræver en backend.** Cloudflare udsteder kortlivede brugernavne/kodeord,
som genereres server-side med en TURN-nøgle. Nøglen må ikke ligge i en
offentlig side. Deres egen anbefaling er en lille Cloudflare Worker, der
returnerer `iceServers` på fx `/turn-credentials`. Workers' gratis niveau
rækker rigeligt.

Arkitektur bliver: GitHub Pages serverer siden → siden henter credentials fra
en Worker → Worker kalder Cloudflares API med nøglen.

### 2. Twilio Network Traversal Service

Kan nås fra netværket. Veletableret, men betaling per GB og mærkbart dyrere
end Cloudflare. Verificér aktuel pris før valg. Samme behov for backend til
credentials.

### 3. Metered

20 GB gratis per måned med konto. Men deres gratis Open Relay er nede, hvilket
er et dårligt tegn for driftssikkerheden. Deres API-nøgle ville desuden ligge
i en offentlig side, medmindre der også her bygges en backend.

### 4. Selvhostet coturn

`coturn` på en VPS, ca. 4-5 EUR/md. Fuld kontrol, ingen tredjepart ud over
hosting-udbyderen.

**For DR er det her det reneste på compliance**, hvis den kan stå på DR's
egen infrastruktur: så forlader skærmindholdet aldrig huset. Til gengæld
kræver det drift, opdateringer og en offentligt tilgængelig adresse.

## Hvad det vil koste i praksis

Skærmdeling ligger typisk på 1-1,5 Mbit/s. Det er cirka **0,5-0,7 GB per
time** per modtager.

Hos Cloudflare: cirka **0,03 USD per time** per modtager. En time om dagen i
en måned er under 1 USD. Båndbredden er ikke det der afgør valget — det gør
compliance og drift.

## DR-forbehold

Med TURN løber skærmindholdet gennem udbyderens servere i stedet for direkte
mellem de to maskiner. Mediet er krypteret undervejs (DTLS-SRTP), og en
TURN-server kan ikke læse indholdet — den videresender pakker. Men det er
stadig et tredjepartsled, der ser metadata og trafikmønstre.

Derfor:

- **Værktøjsvalg og aftale → DR Koncernindkøb**, før det bruges til andet
  end test.
- **Databehandling → DR Jura**, særligt hvis der kan deles skærmindhold med
  personoplysninger eller fortroligt materiale.
- Alternativt: vælg selvhostet coturn på DR-infrastruktur, hvor spørgsmålet
  i vidt omfang bortfalder.

## Anbefaling

Til **test og demo**: Cloudflare Realtime TURN med en lille Worker. Hurtigst
at få op, dokumenteret, og netværket kan nå den.

Til **fast brug i DR**: afklar med Koncernindkøb og Jura først. Er svaret at
indholdet ikke må forlade huset, er selvhostet coturn vejen.

Til **"jeg skal bare lige vise min skærm til en kollega"**: brug Teams. Det
er allerede godkendt, har sine egne relays, og løser problemet uden at der
skal skaffes noget som helst.

## Kilder

- <https://developers.cloudflare.com/realtime/turn/>
- <https://developers.cloudflare.com/realtime/turn/generate-credentials/>
