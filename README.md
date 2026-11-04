# Healing coach — landingspagina

Statische landingspagina in het Nederlands voor een healing coach in de regio Groningen. De pagina stelt de coach voor, toont het aanbod, de werkwijze, ervaringen en veelgestelde vragen, en laat bezoekers een gratis kennismaking aanvragen.

Dit is een eerste versie. Namen, prijzen, citaten en contactgegevens zijn nog placeholders. De site is gewone HTML en CSS: geen framework en geen buildstap.

## Bestanden

| Bestand | Rol |
| --- | --- |
| `index.html` | De pagina |
| `styles.css` | Opmaak |
| `vercel.json` | Alleen `cleanUrls` (geen build, geen framework) |

Het contactformulier heeft geen backend. Versturen opent het mailprogramma van de bezoeker (`mailto:`).

## Lokaal bekijken

Open `index.html` rechtstreeks in de browser.

Of start een eenvoudige statische server vanuit deze map:

```bash
python3 -m http.server 8000
```

Ga daarna naar [http://localhost:8000](http://localhost:8000).

## Deploy

De site hoort op Vercel als statische site. Koppel de repository; er is geen framework en geen build. Laat het build command leeg en laat de output directory op de repositoryroot staan. `index.html` wordt de homepage.

`vercel.json` zet alleen schone URL's aan (`cleanUrls`), zodat een later toegevoegde pagina zoals `privacy.html` bereikbaar is als `/privacy`.

## Ontwerpafspraken

Houd deze afspraken intact bij volgende aanpassingen:

- Geen paarse gradients. Het palet is crème, salie en klei.
- Geen rij van drie identieke kaarten. Het aanbod is asymmetrisch: één hoofdvorm, twee kleinere varianten.
- Geen stockfoto's. De fotoplekken zijn gekleurde vormen tot er eigen foto's zijn.

## Nog in te vullen

### Naam, praktijk en teksten

- [ ] `[Naam coach]` — paginatitel, logo, aria-label, fotobijschrift, kop “Over mij”, footer en copyright
- [ ] `[plaatsnaam]` — fotobijschrift, intro, aanbod, footer en praktijkadres
- [ ] `[Straat + huisnummer]` — praktijkadres
- [ ] `[aantal]` jaar ervaring
- [ ] `[opleiding]`
- [ ] `[beroepsvereniging]`
- [ ] `[methode 1]` en `[methode 2]`
- [ ] `[Korte persoonlijke introductie. Bijvoorbeeld:]` — vervang de hele introductiealinea (de zin erna is voorbeeldtekst)
- [ ] Foto coach en foto praktijk — vervang de vorm-placeholders door eigen foto's (geen stock)

### Prijzen (nu voorbeeldprijzen)

- [ ] Traject ‘Thuiskomen’: € 395, gemarkeerd als voorbeeldprijs
- [ ] Losse healingsessie: € 85, gemarkeerd als voorbeeldprijs
- [ ] `[voorwaarde]` bij te laat afzeggen (FAQ, gemarkeerd als voorbeeld)

### Ervaringen (nu voorbeeldteksten)

Vervang de drie citaten door echte ervaringen, met toestemming, en vul de namen in.

- [ ] “Na maanden van piekeren kon ik eindelijk weer doorslapen…” — `[Naam]`, `[woonplaats]`
- [ ] “Rustig, warm en heel praktisch.” — `[Naam]`
- [ ] “Ik was sceptisch, maar ging lichter naar huis dan ik kwam.” — `[Naam]`, `[woonplaats]`

### FAQ-teksten

- [ ] `[Uitleg van de methode.]`
- [ ] `[Aanvullen: vergoeding afhankelijk van aanvullende verzekering en aansluiting bij beroepsvereniging.]`

### Contact, KvK en juridisch

- [ ] E-mailadres `[info@voorbeeld.nl]` én de link `mailto:info@voorbeeld.nl` (staat ook als `action` van het formulier)
- [ ] Telefoon `[06 – 00 00 00 00]` én de link `tel:+31600000000`
- [ ] KvK `[nummer]`
- [ ] Privacyverklaring — de link wijst nu naar `#`
- [ ] Algemene voorwaarden — de link wijst nu naar `#`
- [ ] Meta description — nu de algemene zin: “Healingsessies en persoonlijke begeleiding in de regio Groningen. Plan een gratis kennismaking.”
