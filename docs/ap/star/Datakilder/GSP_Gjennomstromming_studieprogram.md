# GSP_Gjennomstromming_studieprogram

Dette dokumentet beskriver innholdet i Tableau-datakilden GSP_Gjennomstromming_studieprogram.

- [GSP_Gjennomstromming_studieprogram](<https://rapport-dv.educloud.no/#/datasources/195554>)

## Generelt

Datakilden er bygd opp rundt faktatabellen FAK_GJENNOMSTR_STUDPROG. Denne datakilden beskriver gjennomstrømmingsdata på studieprogramnivå. En del data oppstår på emnenivå, men kan summeres opp til studieprogramnivå og settes sammen med resten av elementene der. Flere av dimensjonene her går igjen i flere kilder.

## Datakilde detaljer

Primærnøkkelen til tabellen er satt sammen av institusjon/person/år/termin/studieprogram. Så hver rad i datakilden er en entydig kombinasjon av de 5 feltene.

### Dim_alder

Det er to versjoner av Dim_alder i datakilden: dim_alder og dim_alder_opptak. Dim_alder viser til alderinformasjon om nåværende alder, mens dim_alder_opptak gir alderinformasjon ved opptak som er når man fikk studierett på programmet.

### Dim_semester

Det er fem versjoner av Dim_semester i datakilden: dim_semester, dim_semester_gyldig_til,  dim_semester_kull, dim_semester_nsdrapp, dim_semester_start. Dim semester gir tidspunkt for selve aktivitetene. Dim_semester_gyldig_til gir siste semesteret som registerkortet er gyldig. Dim_semester_kull gir tidspunktet for siste kull man har tilhørighet til. Dim_semester_nsdrapp gir tidspunktet for NSD-rapportering (som kan være senere enn selve aktiviteten). Dim_semester_start gir tidspunktet for opptak/start av studieretten (altså studiekullet).

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Normert gruppekalender**: ```IF [SEMNR_KALENDER] <= [SEMESTER_NORMERT] THEN 'Normert' ELSEIF [SEMNR_KALENDER] <= [SEMESTER_NORMERT] +1 THEN 'Pluss 1 sem' ELSEIF [SEMNR_KALENDER] <= [SEMESTER_NORMERT] +2  THEN 'Pluss 2 sem' ELSE 'Pluss 3 eller mer' END```
- **Andel ERASMUS-studenter**: ```[Antall ERASMUS-utvekslinger]/[Antall registrerte studenter]```
- **Antall ERASMUS-utvekslinger**: ```COUNTD(
IF ((CONTAINS([UTVUT_UTVPROGRAMKODE],'ERA') OR CONTAINS([UTVUT_UTVPROGRAMKODE],'LLP'))
AND [UTVUT_VARIGHET_I_DAGER] >= 90) THEN [PERSONLOPENR] END)```
- **Antall registrerte studenter**: ```COUNTD(IF [FYLT_RKO] = 'J' THEN [PERSONLOPENR] END)```
- **Antall_studenter**: ```countd([PERSONLOPENR])```

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_gjennomstr_studprog.

- fak_gjennomstr_studprog
- fak_gjennomstr_studprog_ind

### Dimensjonstabeller

- dim_alder
  - dim_alder_opptak
- dim_campus
- dim_grad
- dim_institusjon
- dim_kvalifikasjon
- dim_land
- dim_nuskoder
- dim_person
- dim_semester
  - dim_semester_gyldig_til
  - dim_semester_kull
  - dim_semester_nsdrapp
  - dim_semester_start
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_studieretning
