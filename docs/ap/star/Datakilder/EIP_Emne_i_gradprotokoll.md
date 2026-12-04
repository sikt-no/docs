# EIP_Emne_i_gradprotokoll

Dette dokumentet beskriver innholdet i Tableau-datakilden EIP_Emne_i_gradprotokoll.

- [EIP_Emne_i_gradprotokoll](<https://rapport-dv.educloud.no/#/datasources/195552>)

## Generelt

Datakilden er bygd rundt faktatabellen FAK_EMNE_I_GRADPROT. Primærnøkkelen her er Institusjon/person/dato for gradoppnåelse/grad/emne. Tabellen viser hvilke emner som inngår i en oppnådd grad/kvalifikasjon. Dette gir mulighet til å undersøke hva fag som studenter velger når de fritt kan velge emner i et program.

## Datakilde detaljer

### Dim_semester

Generelt så blir semesterdimensjonen knyttet opp basert på DATO-feltet i EMNE_I_GRADPROT. Datoer i januar plasseres i foregående HØST-semester og datoer i juli/august plasseres i foregående VÅR-semester.

Det er tre versjoner av Dim_semester i datakilden: dim_semester, dim_semester_kull og dim_semester_start. Dim_semester er knyttet til semesteret for emne. Dim_semester_kull er knyttet til kvalifikasjonens kulltermin. Dim_semester_start er knyttet til kvalifikasjonens starttermin.

### Dim_sted

Det er to versjoner av Dim_sted i datakilden: dim_sted_emne og dim_sted_studieprogram. Dim_sted_emne er basert på reglements-rollen, altså det stedet som er studieansvarlig, og som mottar bevilgningene knyttet til avlagte studiepoeng. Dim_sted_studieprogram er knyttet til stedets studieprogram.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

Under ligger en liste over kalkulasjoner som er opprettet for datakilden i Tableau.

- **60-poengsenheter**: ```VEKTINGSTALL_REDUSERT/60```

- **Antall_studenter**: ```COUNTD(PERSONLOPENR)```, antall unike personløpenummer, sikrer at studenter bare telles en gang.

- **BEST_SPOENG**: ```iif(VEKTINGSTALL_SEMESTER = 0,0,VEKTINGSTALL_REDUSERT*30/VEKTINGSTALL_SEMESTER)```, regner om vekttall til standard studiepoeng, dvs, 30 poeng pr semester.

## Underliggende tabeller

### Faktabeller

Hovedtabell er fak_emne_i_gradprot.

- fak_emne_i_gradprot

### Dimensjonstabeller

- dim_alder
- dim_emne
- dim_grad
- dim_kvalifikasjon
- dim_person
- dim_semester
  - dim_semester_kull
  - dim_semester_start
- dim_sted_emne
  - dim_sted_studieprogram
- dim_studieniva
- dim_studieprogram
- dim_studieretning
