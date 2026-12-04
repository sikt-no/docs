# SPS_Studieprogramstudent

Dette dokumentet beskriver innholdet i Tableau-datakilden SPS_Studieprogramstudent.

- [SPS_Studieprogramstudent](<https://rapport-dv.educloud.no/#/datasources/195196>)

## Generelt

Denne kilden har FS-tabell STUDIEPROGRAMSTUDENT som primær kilde.

## Datakilde detaljer

Primærnøkkelen for datakilden er  institusjon/person/studieprogram/år/termin.

### Dim_alder

Det er to versjoner av Dim_alder i datakilden: dim_alder_freg og dim_alder_opptak. Dim_alder_freg er alder ved første gangs registrering, som er første forekomst i REGISTERKORT. Dim_alder_opptak er alder ved første opptak/tildeling av studierett.

## STAR rapporter som bruker datakilden

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_studieprogramstudent

- fak_studieprogramstudent

### Dimensjonstabeller

- dim_alder_freg
  - dim_alder_opptak
- dim_person
- dim_semester
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_studieretning
- dim_studierettstatus
