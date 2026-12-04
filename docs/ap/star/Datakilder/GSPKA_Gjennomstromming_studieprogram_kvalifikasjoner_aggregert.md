# GSPKA_Gjennomstromming_studieprogram_kvalifikasjoner_aggregert

Dette dokumentet beskriver innholdet i Tableau-datakilden GSPKA_Gjennomstromming_studieprogram_kvalifikasjoner_aggregert.

- [GSPKA_Gjennomstromming_studieprogram_kvalifikasjoner_aggregert](<https://rapport-dv.educloud.no/#/datasources/195553>)

## Generelt

Denne datakilden er en redusert versjon av datakilden [GSP_Gjennomstromming_studieprogram](../Datakilder/GSP_Gjennomstromming_studieprogram.md). Datakilden er satt opp for å ha med kun felter som trengs for GSP-rapportene, og tar kun med rader hvor det ligger en kvalifikasjon i GSP kilden.

## Datakilde detaljer

For mer informasjon om kilden så henvises det til [GSP_Gjennomstromming_studieprogram](../Datakilder/GSP_Gjennomstromming_studieprogram.md).

Følgende er unike felter i denne datakilden:

- **ANTALL_KVALIFIKASJONER_M_UTV**: Dette er en delmengde av ANTALL_KVALIFIKASJONER. Den inneholder kun kvalifikasjoner der utvekslingsfaktoren er minst 0,5, dvs. studenten har en utveksling i løpet av studiet på minimum 3 måneder.
- **ANTALL_KVAL_M_UTV_UNDER_3_MND**: Dette er en delmengde av ANTALL_KVALIFIKASJONER. Den inneholder kun kvalifikasjoner der utvekslingsfaktoren er under 0,5, dvs. studenten har en utveksling i løpet av studiet på under 3 måneder.
- **ANTALL_KVALIFIKASJONER_M_UTV_SUM**: Er summen av de to.

Det er også to dimensjonstabeller som ikke eksisterer i GSP-datakilden: dim_utvekslingsprogram og dim_utvekslingstatus.

## STAR rapporter som bruker datakilden

- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

## Underliggende tabeller

### Faktatabeller

Hovedtabell er fak_gjennomstr_studprog.

- fak_gjennomstr_studprog
- fak_gjennomstr_studprog_ind

### Dimensjonstabeller

- dim_alder
- dim_campus
- dim_grad
- dim_institusjon
- dim_kvalifikasjon
- dim_land
- dim_person
- dim_semester
- dim_sted
- dim_studieniva
- dim_studieprogram
- dim_studieretning
- dim_utvekslingsprogram
- dim_utvekslingstatus
