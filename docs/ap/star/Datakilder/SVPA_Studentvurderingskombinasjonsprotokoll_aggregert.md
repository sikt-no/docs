# SVPA_Studentvurderingskombinasjonsprotokoll_aggregert

Dette dokumentet beskriver innholdet i Tableau-datakilden SVPA_Studentvurderingskombinasjonsprotokoll_aggregert.

- [SVPA_Studentvurderingskombinasjonsprotokoll_aggregert](<https://rapport-dv.educloud.no/#/datasources/195192>)

## Generelt

Datakilden er en redusert versjon av [SVP_Studentvurderingskombinasjonsprotokoll](../Datakilder/SVP_Studentvurderingskombinasjonsprotokoll.md) som aggregerer vekk de fleste av detaljfeltene.

Det er også blitt lagt til følgende felter for finansiering som ligger i DBH:
FINANSKATKODE:

- Finansieringskategori A til F, hentet fra DBH
- BELOP: Grunnbeløp for finansiering, hentet fra DBH
- Finansieringsbeløp: Kalkulert felt som viser bevilgning fra KD etter følgende formel:
  - ```Antall helårsekvivalenter * Egenfinansieringsandel * Beløp * 2,5```, der
    - ```Helårsekvivalent = SPOENG_RED_TID/60```
    - ```Egenfinansieringsandel = PROSENTTAL_EGENFINANS/100```
    - Beløp: BELOP hentet fra DBH
    - Faktoren 2,5 brukes fordi BELOP utgjør 40% av totalbeløpet

## STAR rapporter som bruker datakilden

## Opprettede kalkulasjoner

- **Finansieringsbeløp**: ```[Helårsekvivalenter] *IFNULL([BELOP],0)* 2.5```
- **Helårsekvivalenter**: ```(IFNULL([SPOENG_RED_TID],0)/60) * (IFNULL([PROSENTTALL_EGENFINANS],0)/100)```

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_studentvurdkombprotokoll.

- fak_studentvurdkombprotokoll

### Dimensjonstabeller

- dim_semester
- dim_person
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_campus
- knv_program_finansiering_dbh
- knv_finansiering_dbh
