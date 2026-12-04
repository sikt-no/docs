# GSTHK_Gjennomstromming_student_hovedprogram_og_kvalifikasjoner

Dette dokumentet beskriver innholdet i Tableau-datakilden GSTHK_Gjennomstromming_student_hovedprogram_og_kvalifikasjoner.

- [GSTHK_Gjennomstromming_student_hovedprogram_og_kvalifikasjoner](<https://rapport-dv.educloud.no/#/datasources/195300>)

## Generelt

Denne datakilden er en versjon av [GST_Gjennomstromming_student](../Datakilder/GST_Gjennomstromming_student.md) datakilden. Denne kilden utvider GST ved å hente kvalifikasjoner som også oppstår på andre program enn hovedprogrammet i registerkortet. Dette gjør at denne datakilden vil innkludere mye mer rader enn GST datakilden.

## Datakilde detaljer

Denne datakilden er også utvidet til å innkludere NVB-data, hvor den tar med data fra det siste vitnemålet til studenter. Dette kommer i form av resultatkoder som viser J/N, og resultattall som gir poengverdier.

## STAR rapporter som bruker datakilden

- [GST1 Gjennomstrømming hovedprogram-fullføring og frafall](../Rapporter/GST1%20Gjennomstrømming%20hovedprogram-fullføring%20og%20frafall.md)
- [GST2 Gjennomstrømming, fullføring og frafall - studieprogram og studienivå](../Rapporter/GST2%20Gjennomstrømming,%20fullføring%20og%20frafall%20-%20studieprogram%20og%20studienivå.md)
- [GST3 Andel kvalifikasjoner av antall startende](../Rapporter/GST3%20Andel%20kvalifikasjoner%20av%20antall%20startende.md)
- [GST5 Studiepoeng per student](../Rapporter/GST5%20Studiepoeng%20per%20student.md)
- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **ARTERMIN_INKR_i_dag**: ```IF (MONTH(TODAY()) < 7) THEN YEAR(TODAY()) ELSE YEAR(TODAY()) + 0.5 END```
- **Fjern tidlig start**: ```[SEM_ID] >= [SEM_ID_START]```
- **Fjern_fremtidige_semestre**: ```IF ([ARTERMIN_INKR] <= [ARTERMIN_INKR_i_dag]) THEN 'J' ELSE 'N' END```
- **Normert gruppekalender**: ```IF [SEMNR_KALENDER_HPR] <= [SEMESTER_NORMERT] THEN 'Normert' ELSEIF [SEMNR_KALENDER_HPR] <= [SEMESTER_NORMERT] +1 THEN 'Pluss 1 sem' ELSEIF [SEMNR_KALENDER_HPR] <= [SEMESTER_NORMERT] +2  THEN 'Pluss 2 sem' ELSE 'Pluss 3 eller mer' END```
- **Opptak fra teknisk fagskole**: ```IF
CONTAINS("GTK,TEK,TFS", [STUDENTGRUNNLAGKODE])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_GENSTUDKOMP])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_TEKNISK_FAGSK])
THEN 'True' ELSE 'False' END```
- **Aktive**: ```countd(IIF([HOVEDPROGRAM] = 'J',[PERSONLOPENR],NULL))```
- **Aktive over år**: ```0.5*countd(IIF([HOVEDPROGRAM] = 'J' AND [TERMINKODE]= 'VÅR',[PERSONLOPENR],NULL))+
0.5*countd(IIF([HOVEDPROGRAM] = 'J' AND [TERMINKODE]= 'HØST',[PERSONLOPENR],NULL))```
- **Andel_aktive**: ```[Aktive]/[Antall_startende]```
- **Andel_frafall**: ```[Frafall]/[Antall_startende]```
- **Andel_kvalifikasjoner**: ```IF ISNULL(COUNTD([PERSONLOPENR])) THEN NULL ELSE RUNNING_SUM(sum([Kvalifikasjoner]))/[Antall_startende] END```
- **Antall_startende**: ```IF ISNULL(COUNTD([PERSONLOPENR])) THEN NULL ELSE TOTAL([Aktive]) END```
- **Frafall**: ```IF ISNULL(COUNTD([PERSONLOPENR])) THEN NULL ELSE [Antall_startende] - zn([Aktive]) -zn(lookup(zn(running_SUM(SUM([Kvalifikasjoner]))),-1)) - SUM(IIF([HOVEDPROGRAM] = 'N',[Kvalifikasjoner],0)) END```

## Underliggende tabeller

## Tabeller

### Faktatabeller

Hovedtabellen er fak_gjennomstr_student.

- fak_gjennomstr_student
- sodm.fak_vgdok_unik_sistevm_v
- fak_gjennomstr_studprog_ind

### Dimensjonstabeller

- dim_emne
- dim_grad
- dim_person
- dim_semester
  - dim_semester_kull
  - dim_semester_start
- dim_sted
  - dim_sted_emne
  - dim_sted_studieprogram
- dim_studieniva
- dim_studieprogram
- dim_studieretning
- dim_alder
  - dim_alder_freg
  - dim_alder_opptak
- dim_institusjon_utr
- dim_campus
- dim_land
- dim_institusjon_innr
- dim_studieprogram_rapportering
