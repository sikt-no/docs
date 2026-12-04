# PHD_DRGRAD

Dette dokumentet beskriver innholdet i Tableau-datakilden PHD_DRGRAD.

- [PHD_DRGRAD](<https://rapport-dv.educloud.no/#/datasources/195555>)

## Generelt

Denne datakilden er ment for gjennomstrømmingsanlyse for PHD-programmer, som er studieprogrammer med studienivå FU(forskerutdanning). Dette er skilt ut fra andre programmer av to grunner:

- Aktuelle data ligger i andre FS-tabeller enn for andre programmer.
- Rapporteringsbehovet er ganske ulike andre programmer.

## Datakilde Detaljer

Primærtabellen brukt som datagrunnlag er STUDIEPROGRAMSTUDENT, som inneholder studieretten. Datakilden inneholder derfor kun data for PHD-studenter som har en studierett.

For å gi et komplett bilde av studentene fra 2003 og videre (>=2003 er brukt som tidsfilter for de fleste tabellene), er det tatt med studieretter lenger tilbake i tid. Man vil dermed kunne se tidsrekker som strekker seg tilbake til 1990. Mens fullstendige data bare finnes fra og med 2003.

### Dim_semester

Dim semester er knyttet opp tre ganger i datakilden: dim_semester, dim_semester_opptaksgrunnlag og dim_semester_start. Dim_semester er basert på studieretten. Dette tidsintervallet oppfattes som PHD-studentens aktive periode, altså fra studierettens startår/termin til studierettens sluttdato, eller alternativt datoen for gradoppnåelse. Dim_semester_start er basert på startår/termin. Dim_semester_opptaksgrunnlag er baser på semesteret for opptaksgrunnlaget.

### Dim_sted

Dim_sted er knyttet opp seks ganger i datakilden:

- **Dim_sted_arbeidsgiver**:  Arbeidsgivers sted (hentet fra DRKAND_ARBEIDSFORHOLD)
- **Dim_sted_arbeidsplass**: Arbeidsplass (hentet fra DRKAND_ARBEIDSFORHOLD)
- **Dim_sted_finanskilde**: Finansieringskilde (hentet fra DRKAND_ARBEIDSFORHOLD)
- **Dim_sted_opptaksgrunnlag**: Opptaksgrunnlag.
- **Dim_sted_sps**: Studieretten
- **Dim_sted_studieprogram**: Studieprogram.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Alder pr dato**:
```IF [FODSELSAR] > 1900 THEN YEAR(TODAY()) - [FODSELSAR] END```
- **Alder ved opptak**: ```IF YEAR([DATO_STUDIERETT_TILDELT]) > 1990 AND [FODSELSAR] > 1900 THEN YEAR([DATO_STUDIERETT_TILDELT]) - [FODSELSAR] END```
- **Beregnet slutt passert**: ```IF([DATO_BEREGNET_SLUTT] < TODAY()) THEN '1 Ja'
ELSEIF ([DATO_BEREGNET_SLUTT] >= TODAY()) THEN '2 Nei'
ELSEIF (ISNULL([DATO_BEREGNET_SLUTT])) THEN '3 Beregnet slutt mangler' END```
- **Grad ved annen institusjon**: ```If [STATUS_GRADGIVENDE_INST1] = 'J' or
[STATUS_GRADGIVENDE_INST2] = 'J' or
[STATUS_GRADGIVENDE_INST3] = 'J' or
[STATUS_GRADGIVENDE_INST4] = 'J' then 'J' else 'N'``` END
- **Har komite**: ```IF ISNULL([KJONN_LEDER])
AND ISNULL([KJONN_FORSTE_OPP])
AND ISNULL([KJONN_ANDRE_OPP])
AND ISNULL([KJONN_TREDJE_OPP])
THEN 'Nei' ELSE 'Ja' END```
- **Har veileder**: ```IF ISNULL([KJONN_VEILEDER]) THEN 'Nei' ELSE 'Ja' END```
- **Hjemland kontinent**: ```IF ([LANDNR_HJEMLAND])<200 THEN 'Europe'
ELSEIF ([LANDNR_HJEMLAND]) <400 THEN 'Africa'
ELSEIF ([LANDNR_HJEMLAND]) <600 THEN 'Asia'
ELSEIF ([LANDNR_HJEMLAND]) <800 THEN 'Americas'
ELSEIF ([LANDNR_HJEMLAND]) <900 THEN 'Osceania'
else NULL end```
- **% aktive**: ```[Antall studenter]/[Totalt antall studenter]```
- **% frafall hittil**: ```[Frafall]/[Totalt antall studenter]```
- **% kvalifikasjoner hittil**: ```RUNNING_SUM(SUM([ANTALL_KVALIFIKASJONER]))/[Totalt antall studenter]```
- **Antall personer**: ```COUNTD([PERSONLOPENR])```
- **Antall studenter**: ```COUNTD(IIF([STUDENTSTATKODE] !='TRUKKET',[PERSONLOPENR],NULL))```
- **Frafall**: ```IF([Totalt antall studenter] - ZN([Antall studenter]) - LOOKUP(ZN(RUNNING_SUM(SUM([ANTALL_KVALIFIKASJONER]))), -1)) > 0
THEN [Totalt antall studenter] - ZN([Antall studenter]) - LOOKUP(ZN(RUNNING_SUM(SUM([ANTALL_KVALIFIKASJONER]))), -1)
ELSE 0 END```
- **Totalt antall studenter**: ```TOTAL([Antall studenter])```

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er fak_drgrad.

- fak_drgrad
- fak_drgrad_semester

### Dimensjonstabeller

- dim_person
- dim_semester
  - dim_semester_opptaksgrunnlag
  - dim_semester_start
- dim_sted_arbeidsgiver
  - dim_sted_arbeidsplass
  - dim_sted_finanskilde
  - dim_sted_opptaksgrunnlag
  - dim_sted_sps
  - dim_sted_studieprogram
- dim_institusjon_finanskilde
  - dim_institusjon_samarbeid_1
  - dim_institusjon_samarbeid_2
  - dim_institusjon_samarbeid_3
  - dim_institusjon_samarbeid_4
- dim_studieprogram
- dim_studieniva
- dim_grad
- dim_gradkodeliste
- dim_studieretning
- dim_fag_drkand_fag
  - dim_fag_opptaksgrunnlag
