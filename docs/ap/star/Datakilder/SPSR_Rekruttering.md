# SPSR_Rekruttering

Dette dokumentet beskriver innholdet i Tableau-datakilden SPSR_Rekruttering.

- [SPSR_Rekruttering](<https://rapport-dv.educloud.no/#/datasources/195197>)

## Generelt

Datakilden er bygd opp rundt faktatabellen fak_studieprogramstudent. Datakilden kombinerer studieretter på ulike nivåer, slik at man kan se hvilke underliggende nivåer en student har med seg inn i en bachelor, master eller doktorgrad.

Følgende kombinasjoner av studienivåer er satt sammen:

- Fra AR til B3, B4, M5 og PR (fra årsstudier inn i bachelor, 5-årig master og profesjonsstudier)
- Fra B3/B4 til M2, ME og MX (fra bachelor inn i master)
- Fra B3, B4, M2, MX, ME, M5, PR til FU (fra bachelor, master og profesjonsstudier inn i forskerutdanning)

## Datakilde detaljer

De fleste feltene i datakilden har enten FRA eller TIL som en suffiks. feltene med FRA suffiks angir felter som angår nivået man kom fra, mens suffiksen TIL angir nivået man går til.

## STAR rapporter som bruker datakilden

- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Kronologi**: IF [SEM_ID_FRA] < [SEM_ID_TIL] THEN 'Fra lavere til høyere nivå'
ELSEIF [SEM_ID_FRA] = [SEM_ID_TIL] THEN 'Overgang i samme semester'
ELSEIF [SEM_ID_FRA] > [SEM_ID_TIL] THEN 'Fra høyere til lavere nivå'
ELSEIF ISNULL([SEM_ID_FRA]) THEN 'Lavere nivå mangler' END
- **Har kvalifikasjoner FRA**: IF NOT ISNULL([KVALKODE_FRA]) THEN 'J' ELSE 'N' END
- **Har kvalifikasjoner TIL**: IF NOT ISNULL([KVALKODE_TIL]) THEN 'J' ELSE 'N' END
- **Antall Studenter**: COUNTD([PERSONLOPENR])
- **Studenter med kvalifikasjon FRA**: COUNTD(IF [Har kvalifikasjon FRA] = 'J' THEN [PERSONLOPENR] END)
- **Studenter med kvalifikasjon TIL**: COUNTD(IF [Har kvalifikasjon TIL] = 'J' THEN [PERSONLOPENR] END)

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_studieprogramstudent.

- fak_studieprogramstudent

### Dimensjonstabeller

- dim_studieniva
- dim_sted
- dim_person
- dim_studieprogram
- dim_studieretning
