# SVPDEL_Studentvurderingskombinasjonsprotokoll_delemner

Dette dokumentet beskriver innholdet i Tableau-datakilden SVPDEL_Studentvurderingskombinasjonsprotokoll_delemner.

- [SVPDEL_Studentvurderingskombinasjonsprotokoll_delemner](<https://rapport-dv.educloud.no/#/datasources/195188/connections>)

## Generelt

Denne datakilden er en begrenset versjon av [SVP_Studentvurderingskombinasjonsprotokoll](../Datakilder/SVP_Studentvurderingskombinasjonsprotokoll.md). Datakilden har hovedfokus på å gi informasjon til vurderingsprosessen til eksamener. Datakilden filtrerer ut alle resultater som ikke er Bestått eller Ikke Bestått (VURDRESSTATKODE = B OR VURDRESSTATKODE = S).

## Datakilde detaljer

Datakilden gir muligheten til å finne ut Sensurtid for eksamener. Videre så har datakilden også informasjon om snittkarakter til studenter både i FS og i NVB.

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Masteroppgave**: ```[STUDIENIVAKODE]>499 AND [STATUS_ER_HOVEDOPPGAVE]='J' and [STUDIENIVAKODE]<600```
- **Sensurtid**: ```IF ISNULL([Antall dager fra eksamen til sensur]) THEN '1 Ukjent sensurvarighet'
ELSEIF [Antall dager fra eksamen til sensur] < 0 THEN '2 Sensur før eksamen'
ELSEIF [Antall dager fra eksamen til sensur] <= 21 THEN '3 Sensur innen 21 dager'
ELSEIF [Antall dager fra eksamen til sensur] <= 24 THEN '4 Sensur 1-3 dager forsinket'
ELSEIF [Antall dager fra eksamen til sensur] <= 28 THEN '5 Sensur 4-7 dager forsinket'
ELSEIF [Antall dager fra eksamen til sensur] <= 35 THEN '6 Sensur opp til 2 uker forsinket'
ELSEIF [Antall dager fra eksamen til sensur] <= 60 THEN '7 Sensur opp til 39 dager forsinket'
ELSE '8 Sensur etter 60 dager' END```
- **Sensurtid Master**: ```IF ISNULL([Antall dager fra eksamen til sensur]) THEN '1 Ukjent sensurvarighet'
ELSEIF [Antall dager fra eksamen til sensur] < 0 THEN '2 Sensur før eksamen'
ELSEIF [Antall dager fra eksamen til sensur] <=  [Masteroppgave sensurtid ] THEN '3 Sensur innen fristen'
ELSE '4 Sensur etter frist' END```
- **Antall dager fra eksamen til sensur**: ```IF YEAR([DATO_OPPRETTET]) <> 1900 THEN DATEDIFF('day',[DATO_EKSAMEN_INNLEVERING],[DATO_OPPRETTET]) END```
- **Antall studenter**: ```COUNTD([PERSONLOPENR])```
- **Eksamenskandidator**: ```COUNTD(STR([PERSONLOPENR]) + [EMNEKODE] + [VERSJONSKODE] + STR([ARSTALL])+ [TERMINKODE] + [VURDTIDKODE] + [VURDSTATUSKODE])```  

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er fak_svp_delemner.

- fak_svp_delemner

### Dimensjonstabeller

- dim_emne
- dim_person
- dim_semester
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_tallkarakter
- dim_vurderingskombinasjon
- dim_vurderingsform
- dim_vurderingstid
- dim_vurdkombenhet
- dim_vurdresstatus
