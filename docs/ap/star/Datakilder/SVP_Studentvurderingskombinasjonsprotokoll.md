# SVP_Studentvurderingskombinasjonsprotokoll

Dette dokumentet beskriver innholdet i Tableau-datakilden SVP_Studentvurderingskombinasjonsprotokoll.

- [SVP_Studentvurderingskombinasjonsprotokoll](<https://rapport-dv.educloud.no/#/datasources/195185>)

## Generelt

Denne kilden har FS-tabell STUDENTVURDKOMBPROTOKOLL som primær kilde. Datakilden inneholder kun heleksamner (når VURDORDNINGKODE != null).

## Datakilde detaljer

Primærnøkkelen for datakilden er Institusjon/person/emne/vurderingskombinasjon/vurderingstid.

Denne datakilden er også utvidet til å innkludere NVB-data, hvor den tar med data fra det siste vitnemålet til studenter. Dette kommer i form av resultatkoder som viser J/N, og resultattall som gir poengverdier.

### Dim_alder

Det er to versjoner av Dim_alder i datakilden: dim_alder og dim_alder_freg. Dim_alder er alderen i det aktuelle semesteret. Dim_alder_freg er alder ved første gangs registrering, som er første forekomst i REGISTERKORT.

### Dim_semester

Det er to versjoner av Dim_semester i datakilden: dim_semester og dim_semester_nsdrapp. Dim_semester er knyttet til når eksamen ble avlagt. Dim_semester_nsdrapp er knyttet til rapporteringstidspunktet i DBH.

### Dim_sted

det er to versjoner av Dim_sted i datakilden: dim_sted_emne og dim_sted_studieprogram. Dim_sted_emne er basert på emnets stedtilknytning for studieansvar (reglement). Dim_sted_studieprogram er basert på stedtilknytning for opprinnelig studieprogram.

### Dim_studieniva

Det er to versjoner av Dim_studieniva i datakilden: dim_studieniva_emne og dim_studieniva_studieprogram. Dim_studieniva_emne er basert på emnets studienivå. Dim_studieniva_studieprogram er basert på studienivået til opprinnelig studieprogram.

## STAR rapporter som bruker datakilden

- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Bestått**: ```if [VURDRESSTATKODE] = 'B' then 'true' else 'false' end```
- **Opptak fra teknisk fagskole**: ```IF
CONTAINS("GTK,TEK,TFS", [STUDENTGRUNNLAGKODE])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_GENSTUDKOMP])
OR
CONTAINS("GTK,TEK,TFS", [KVALGRUNNLAGKODE_TEKNISK_FAGSK])
THEN 'True' ELSE 'False' END```
- **Antall kandidater**: ```COUNTD(str([PERSONLOPENR]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE])```
- **Antall kandidater bestått strøket**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' or [VURDRESSTATKODE] = 'B' THEN str([PERSONLOPENR]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Antall kandidater strøket**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' THEN str([PERSONLOPENR]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Antall studenter**: ```COUNTD([PERSONLOPENR])```
- **Antall studenter bestått strøket**: ```COUNTD(IF(CONTAINS("B,S",[VURDRESSTATKODE])) THEN [PERSONLOPENR] END)```
- **Antall studenter strøket**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' THEN [PERSONLOPENR] END)```
- **Bestått kandidater**: ```COUNTD(IF [VURDRESSTATKODE] = 'B'  THEN str([PERSONLOPENR]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Møtt til eksamen**: ```COUNTD(IF(CONTAINS("B,S,A",[VURDRESSTATKODE])) THEN [PERSONLOPENR] END)```
- **Snittkarakter**: ```SUM([KARAKTERTALL_DV]*IIF([VURDRESSTATKODE] = 'B' AND NOT ISNULL([KARAKTERTALL_DV]),1,0))
/SUM([Number of Records]*IIF([VURDRESSTATKODE] = 'B' AND NOT ISNULL([KARAKTERTALL_DV]),1,0))```
- **Strykprosent**: ```[Antall studenter strøket]/[Antall studenter bestått strøket]```
- **Strykprosent kandidater**: ```[Antall kandidater strøket]/[Antall kandidater bestått strøket]```

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er fak_studentvurdkombprotokoll.

- fak_studentvurdkombprotokoll
- fak_vgdok_unik_sistevm_v
- fak_gjennomstr_studprog_ind

### Dimensjonstabeller

- dim_emne
- dim_fag
- dim_alder
  - dim_alder_freg
- dim_person
- dim_semester
  - dim_semester_nsdrapp
- dim_sted_emne
  - dim_sted_studieprogram
- dim_studieniva_emne
  - dim_studieniva_studieprogram
- dim_studieprogram
- dim_studieretning
- dim_tallkarakter
- dim_vurderingskombinasjon
- dim_vurderingsordning
- dim_vurdkombenhet
- dim_vurdresstatus
- dim_campus
