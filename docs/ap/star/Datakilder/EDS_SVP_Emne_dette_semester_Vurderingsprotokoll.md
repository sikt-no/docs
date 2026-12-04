# EDS_SVP_Emne_dette_semester_Vurderingsprotokoll

Dette dokumentet beskriver innholdet i Tableau-datakilden EDS_SVP_Emne_dette_semester_Vurderingsprotokoll.

- [EDS_SVP_Emne_dette_semester_Vurderingsprotokoll](<https://rapport-dv.educloud.no/#/datasources/195166>)

## Generelt

Datakilden er bygd opp rundt faktatabellen FAK_EMNE_DETTE_SEMESTER. Datakilden er primært satt sammen av to andre datakilder: [EDS_Emne_dette_semester_vurderingsprotokoll](<https://rapport-dv.educloud.no/#/datasources/195156>) og [SVP_Studentvurderingskombinasjonsprotokoll](<https://rapport-dv.educloud.no/#/datasources/195185>). Emne_dette_semester forteller om hvilke emner som studenter er oppmeldt i. Dette knyttes opp mot Studentvurderingskombprotokoll som gir informasjon om eksamen/vurdering som studenter har på emner.

## Datakilde detaljer

Hver rad i datakilden tilsvarer en entydig kombinasjon av disse feltene (institusjon, person, semester og emne), som vil si en rad er et emne til en person på et institutt, ved et semester.

Radene i fak_emne_dette_semester er igjen koblet mot fak_studentvurdkombprotokoll vha. institusjonsnr_eier, institusjonsnr, PER_ID, SEM_ID, EMN_ID. Dette gir at det for en rad I fak_emne_dette_semester finnes ingen, en eller flere rader I fak_studentvurdkombprotokoll da det kan forekomme flere vurderingskombinasjoner.

### Dim_person

Det er to versjoner av Dim_person i datakilden: dim_person og dim_person_svp. Data i dim_person er knyttet til fak_emne_dette_semester, altså personinformasjon for de personene som finnes i denne tabellen. Data i dim_person_svp er knyttet til fak_studentvurdkombprotokoll, altså personinformasjon for de personene som finnes i denne tabellen. Alle personer du finner dim_person_svp vil også finnes i dim_person, men det er ikke omvendt.

### Dim_sted

Det er to versjoner av Dim_sted i datakilden: Dim_sted_emne og Dim_sted_studieprogram. Dim_sted_emne kommer fra emnets stedstilknytning for studieansvar. Dim_sted_studieprogram kommer fra stedstilknytting til opprinnelig studieprogram.

### Dim_studieniva

Det er to versjoner av Dim_studieniva i datakilden: Dim_studieniva_emne og Dim_studiniva_studieprogram.Dim_studieniva_emne er basert på emnets studienivå. Dim_studieniva_studieprogram er basert på studienivået til opprinnelig studieprogram

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

Under ligger en liste over kalkulasjoner som er opprettet for datakilden i Tableau.

- **Alder første gangs reg**: ```If [ALD_FREG_ID] = NULL then [ALD_FREG_ID (FAK_STUDENTVURDKOMBPROTOKOLL)] ELSE [ALD_FREG_ID] END```
- **Alder person**: ```If [Årstall mellomregning] = NULL then [ALD_ID] ELSE[Årstall mellomregning] END```
- **Studietype**: ```IF(CONTAINS([STUDIEPROGRAMKODE],'LAV')) AND NOT CONTAINS([STUDIENIVA_studieprogram], '800') AND NOT CONTAINS([STUDIENIVA_studieprogram], '850') THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'REALFAG')) THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'EXPH')) THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'TFHØY')) THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'TIKKURS')) THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'MAS')) AND NOT CONTAINS([STUDIEPROGRAMKODE], 'UTV' ) AND NOT CONTAINS([STUDIENIVA_studieprogram], '580' ) AND NOT CONTAINS([STUDIENIVA_studieprogram], '850' )THEN 'enkeltemne'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'UTV')) AND NOT CONTAINS([STUDIENIVA_studieprogram], '390' ) THEN 'utveksling'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'180')) THEN 'årsenhet'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'350')) THEN 'PPU'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'390')) AND CONTAINS([FAKULTET_studieprogram], '14') THEN 'bachelor HF'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'390')) AND NOT CONTAINS([FAKULTET_studieprogram], '14') THEN 'bachelor andre fakulteter'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'580')) OR (CONTAINS([STUDIENIVA_studieprogram],'570')) OR (CONTAINS([STUDIENIVA_studieprogram],'560')) THEN 'master'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'590')) OR (CONTAINS([STUDIENIVA_studieprogram],'790')) THEN 'langgrad'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'800')) OR (CONTAINS([STUDIENIVA_studieprogram],'850')) THEN 'videreutd.'ELSEIF (CONTAINS([STUDIEPROGRAMKODE],'D-KURS')) THEN 'enkeltemne phd-nivå'ELSEIF (CONTAINS([STUDIENIVA_studieprogram],'980')) THEN 'ph.d.'ELSE 'diverse' END```
- **Bestått kandidater**: ```COUNTD(IF [VURDRESSTATKODE] = 'B'  THEN str([PERSONLOPENR_SVP]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Bestått studenter**: ```COUNTD(IF(CONTAINS("B",[VURDRESSTATKODE])) THEN [PERSONLOPENR_SVP] END)```
- **Bestått/strøket kandidater**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' or [VURDRESSTATKODE] = 'B' THEN str([PERSONLOPENR_SVP]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Bestått/strøket studenter**: ```COUNTD(IF(CONTAINS("B,S",[VURDRESSTATKODE])) THEN [PERSONLOPENR_SVP] END)```
- **Eksamensklare**: ```COUNTD([PERSONLOPENR_SVP])```
- **Emnefrafall**: ```[Oppmeldte]-[Bestått studenter]```
- **Emnefrafall %**: ```[Emnefrafall]/[Oppmeldte]```
- **Ikke møtt**: ```COUNTD(IF(NOT CONTAINS("B,S,A",[VURDRESSTATKODE])) THEN [PERSONLOPENR_SVP] END)```
- **Kandidater**: ```COUNTD(str([PERSONLOPENR_SVP]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE])
- **Møtt**: COUNTD(IF(CONTAINS("B,S,A",[VURDRESSTATKODE])) THEN [PERSONLOPENR_SVP] END)```
- **Oppmeldte**: ```COUNTD([PERSONLOPENR])```
- **Snittkarakter**: ```SUM([KARAKTERTALL_DV]*IIF([VURDRESSTATKODE] = 'B' AND NOT ISNULL([KARAKTERTALL_DV]),1,0))/SUM([Number of Records]*IIF([VURDRESSTATKODE] = 'B' AND NOT ISNULL([KARAKTERTALL_DV]),1,0))```
- **Strøket kandidater**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' THEN str([PERSONLOPENR_SVP]) + [EMNEKODE] + str([ARSTALL]) + [TERMINKODE] + [VURDTIDKODE] END)```
- **Strøket studenter**: ```COUNTD(IF [VURDRESSTATKODE] = 'S' THEN [PERSONLOPENR_SVP] END)```
- **Strykprosent**: ```[Strøket studenter]/[Bestått/strøket studenter]```

## Underliggende tabeller

## Faktatabeller

Hovedtabell er fak_emne_dette_semester.

- fak_emne_dette_semester
- fak_gjennomstr_studprog_ind
- fak_studentvurdkombprotokoll

## Dimensjonstabeller

- dim_emne
- dim_person
  - dim_person_svp
- dim_semester
- dim_sted_emne
  - dim_sted_studieprogram
- dim_studieniva_emne
  - dim_studieniva_studieprogram
- dim_studieprogram
- dim_tallkarakter
