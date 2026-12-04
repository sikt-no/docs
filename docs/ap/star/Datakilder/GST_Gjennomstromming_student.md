# GST_Gjennomstromming_student

Dette dokumentet beskriver innholdet i Tableau-datakilden GST_Gjennomstromming_student.

- [GST_Gjennomstromming_student](<https://rapport-dv.educloud.no/#/datasources/195293>)

## Generelt

Denne datakilden er toppnivået av gjennomstrømmingsmodulen. Den inneholder gjennomstrømmingsinformasjon på studienivå, aggregert opp fra underliggende kilder. Den inneholder også hovedprogramsinformasjon som er dels hentet fra REGISTERKORT, og dels fra GSP datakilden.

## Datakilde detaljer

Datakilden er bygd opp rundt faktatabellen fak_gjennomstr_student. Primærnøkkelen for tabellen er institusjon/person/år/termin, så hver rad er en entydig kombinasjon av de fire feltene.

### Dim_alder

Det er to versjoner av dim_alder i datakilden: dim_alder og dim_alder_freg. Dim_alder er alderen i det aktuelle semesteret. Dim_alder_freg er alder ved første gangs registrering, som er første forekomst i REGISTERKORT.

### Dim_semester

Det er fem versjoner av dim_semester i datakilden: dim_semester, dim_semester_kull_hpr, dim_semester_kull_kval, dim_semester_start_hpr og dim_semester_start_kval.

- Dim_semester er knyttet til semesteret til aktiviteten.
- Dim_semester_kull_hpr er knyttet til hovedprogrammets kulltermin.
- Dim_semester_kull_kval er knyttet til kvalifikasjonens kulltermin.
- Dim_semester_start_hpr er knyttet til starttermin for hovedprogrammet, som er termin for opptak/tildeling av studierett. Ved flere studieretter på samme program er det første benyttet. Det settes bare starttermin hvis hovedprogrammet finnes på et eller flere av de etterfølgende registerkortene.
- Dim_semester_start_kval er knyttet til starttermin for kvalifikasjonen, dvs. termin for opptak/tildeling av studierett på kvalifikasjonens program.

### Dim_studieretning

Det er to versjoner av Dim_studieretning i datakilden: dim_studieretning_hpr og dim_studieretning_kval. Dim_studieretning_hpr er knyttet til hovedprogrammet. Dim_studieretning_kval er knyttet til kvalifikasjonens program.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Aktive**: ```countd([PERSONLOPENR])```
- **Andel_aktive**: ```[Aktive]/[Antall_startende]```
- **Andel_frafall**: ```[Frafall]/[Antall_startende]```
- **Andel_kvalifikasjoner**: ```RUNNING_SUM(sum([Kvalifikasjoner]))/[Antall_startende]```
- **Antall_startende**: ```TOTAL([Aktive])```
- **Frafall**: ```[Antall_startende] - zn([Aktive]) -zn(lookup(zn(running_SUM(SUM([Kvalifikasjoner]))),-1))```

## Underliggende tabeller

### Faktatabeller

Hovedprogram er fak_gjennomstr_student.

- fak_gjennomstr_student

### Dimensjonstabeller

- dim_alder
  - dim_alder_freg
- dim_campus
- dim_grad
- dim_kvalifikasjon
- dim_land
- dim_person
- dim_semester
  - dim_semester_kull_hpr
  - dim_semester_kull_kval
  - dim_semester_start_hpr
  - dim_semester_start_kval
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_studieretning_hpr
  - dim_studieretning_kval
