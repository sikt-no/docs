# EIPE_Emne_i_gradprotokoll_med_ekstern

Dette dokumentet beskriver innholdet i Tableau-datakilden EIPE_Emne_i_gradprotokoll_med_ekstern.

- [EIPE_Emne_i_gradprotokoll_med_ekstern](<https://rapport-dv.educloud.no/#/datasources/195556>)

## Generelt

Datakilden er bygd rundt faktatabellen FAK_EMNE_I_GRADPROT og er en utvidelse av [EIP_emne_i_gradprotokoll](<https://rapport-dv.educloud.no/#/datasources/195552>) datakilden. Denne datakilden beholder funksjonaliteten til EIP, men tar med studenter som kommer fra utenlandske institusjoner og har informasjon om studenter som kommer fra andre norske institusjoner. Informasjonen som er lagt til ligger i tabellene: Dim_institusjon og Fak_ekstres_i_gradprot.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

Under ligger en liste over kalkulasjoner som er opprettet for datakilden i Tableau.

- **Faknr og akronym emne**: ```STR([FAKNR_emne]) + " " + [FAK_AKRONYM_emne]```

- **Faknr og akronym studieprogram**: ```STR([FAKNR_studieprogram]) + " " + [FAK_AKRONYM_studieprogram]```

- **60-poengsenheter**: ```VEKTINGSTALL_REDUSERT/60```

- **Antall_studenter**: ```COUNTD(PERSONLOPENR)```, antall unike personløpenummer, sikrer at studenter bare telles en gang.

- **BEST_SPOENG**: ```iif(VEKTINGSTALL_SEMESTER = 0,0,VEKTINGSTALL_REDUSERT*30/VEKTINGSTALL_SEMESTER)```, regner om vekttall til standard studiepoeng, dvs, 30 poeng pr semester.

## Underliggende tabeller

### Faktabeller

Hovedtabell er fak_emne_i_gradprot.

- fak_emne_i_gradprot
- fak_ekstres_i_gradprot

### Dimensjonstabeller

- dim_alder
- dim_emne
- dim_grad
- dim_institusjon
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
