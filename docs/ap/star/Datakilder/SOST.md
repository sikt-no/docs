# SOST

Dette dokumentet beskriver innholdet i Tableau-datakilden SOST.

- [SOST](<https://rapport-dv.educloud.no/#/datasources/195201>)

## Generelt

Datakilden er bygd rundt faktatabellen fak_sost_soknalt. Tabellen viser hvilke søkere som har søkt på hvilke studier til hvilke tid (år/semester). Denne datakilden gir oversikt over de fire mest sentrale tabellene i SO-databasen: sost_soeker, sost_studium, sost_tid og sost_soknalt. Datakilden er satt opp for å kunne få innsikt inn i søker og opptakstall før sperrefrist er blitt hevet.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Andel gitt tilbud**: ```[Søkere tilbud]/[Søkere]```
- **Antall søkere**: ```COUNTD([REGNR])```
- **Antall studier**: ```COUNTD([STUDIEKODE])```
- **Førstevalg pr plasser**: ```sum([Søknader førstevalg])/sum([Planlagte studieplasser])```
- **Møtt førstevalg**: ```COUNTD(IF [PRIORITET] = 1 AND [MOETT] = 'J' THEN [REGNR] END)```
- **Planlagte studieplasser**: ```{ FIXED [TID],[LAERESTEDNR],[STUDIETYPENR] : MIN([PLASSER])}```
- **Realkomp. søkere**: ```COUNTD(if [REALKRYSS] = 'J' THEN [REGNR] END)```
- **Realkomp. søkere kvalifisert**: ```COUNTD(IF [REALKRYSS] = 'J' AND [KVALIFISERT] = 'J' THEN [REGNR] END)```
- **Realkomp. søkere møtt**: ```COUNTD(IF [REALKRYSS] = 'J' AND [MOETT] = 'J' THEN [REGNR] END)```
- **Realkomp.-vurdert**: ```COUNTD(if [REALKOMPBEHANDLET] = 'J' THEN [REGNR] END)```
- **Søkere**: ```COUNTD([REGNR])```
- **Søkere behandlet**: ```COUNTD(IF [BEHANDLET] = 'J' THEN [REGNR] END)```
- **Søkere førstevalg kvalifisert**: ```COUNTD(IF [PRIORITET] = 1 AND [KVALIFISERT] = 'J' THEN [REGNR] END)```
- **Søkere kvalifisert**: ```COUNTD(IF [KVALIFISERT] = 'J' THEN [REGNR] END)```
- **Søkere kvalifisert uten tilbud**: ```COUNTD(if [KVALIF_UTEN_TILBUD] = 'J' THEN [REGNR] END)```
- **Søkere kvalifistert uten tilbud i utd.området**: ```COUNTD(IF [KVALIF_UTEN_TILBUD_UTDOMR]  = 'J' THEN [REGNR] END)```
- **Søkere kvalifisert uten tilbud på lærestedet**: ```COUNTD(IF [KVALIF_UTEN_TILBUD_LAERESTED] = 'J' THEN [REGNR] END)```
- **Søkere møtt**: ```COUNTD(IF [MOETT] = 'J' THEN [REGNR] END)```
- **Søkere tilbud**: ```COUNTD(IF [TILBUD] = 'J' THEN [REGNR] END)```
- **Søkere tilbud førstevalg**: ```COUNTD(IF [PRIORITET] = 1 AND [TILBUD] = 'J' THEN [REGNR] END)```
- **Søkere tilbud ja-svar**: ```COUNTD(IF [SVAR] = 'J' THEN [REGNR] END)```
- **Søkere ubehandlet**: ```[Søkere] - [Søkere behandlet]```
- **Søkere ukvalifisert**: ```[Søkere behandlet] - [Søkere kvalifisert]```
- **Søknader**: ```[Number of Records]```
- **Søknader behandlet**: ```IF [BEHANDLET] = 'J' THEN [Number of Records] END```
- **Søknader førstevalg**: ```IF [PRIORITET] = 1 THEN [Number of Records] END```
- **Søknader kvalifisert**: ```IF [KVALIFISERT] = 'J' THEN [Number of Records] END```
- **Søknader møtt**: ```IF [MOETT] = 'J' THEN [Number of Records] END```
- **Søknader prioritet 2**: ```IF [PRIORITET] = 2 THEN [Number of Records] END```
- **Søknader prioritet 3**: ```IF [PRIORITET] = 3 THEN [Number of Records] END```
- **Søknader prioritet 4**: ```IF [PRIORITET] = 4 THEN [Number of Records] END```
- **Søknader prioritet 5**: ```IF [PRIORITET] = 5 THEN [Number of Records] END```
- **Søknader prioritet 6**: ```IF [PRIORITET] = 6 THEN [Number of Records] END```
- **Søknader prioritet 7-10**: ```IF [PRIORITET] >= 7 and [PRIORITET] <= 10 THEN [Number of Records] END```
- **Søknader tilbud**: ```IF [TILBUD] = 'J' THEN [Number of Records] END```
- **Søknader tilbud ja-svar**: ```IF [SVAR] = 'J' THEN [Number of Records] END```
- **Søknader ubehandlet**: ```IF [BEHANDLET] != 'J' THEN [Number of Records] END```
- **Søknader ukvalifisert**: ```IF [BEHANDLET] = 'J' AND [KVALIFISERT] != 'J' THEN [Number of Records] END```
- **Søknadsalt/person**: ```sum([Søknadsalternativer])/[Søkere]```
- **Søknadsalternativer**: ```[Number of Records]```
- **Utsendte tilbud**: ```IF [TILBUD] = 'J' THEN [Number of Records] END```

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_sost_soknalt

- fak_sost_soknalt

### Dimensjonstabeller

- dim_opptakstudieprogram
- dim_opptakstudieprogramtermin
- dim_sost_soeker
- dim_sost_studium
- dim_sost_tid
- dim_sted
- dim_studieprogram
