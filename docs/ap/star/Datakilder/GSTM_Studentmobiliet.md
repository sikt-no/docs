# GSTM_Studentmobilitet

Dette dokumentet beskriver innholdet i Tableau-datakilden GSTM_Studentmobilitet.

- [GSTM_Studentmobilitet](<https://rapport-dv.educloud.no/#/datasources/195299>)

## Generelt

Denne datakilden viser kun intern mobilitet, som er studenter som bytter studieprogram innenfor en institusjon. Datakilden er bygd ut av [GST_Gjennomstromming_student](../Datakilder/GST_Gjennomstromming_student.md) datakilden. Datakilden er begrenset med følgende:

- Studenter som er registrert med et hovedprogram og har betalt semesteravgift (STATUS_REG_OK = 'J' og STATUS_BET_OK = 'J').
- Studenter som ikke har oppnådd en kvalifikasjon på dette hovedprogrammet.
- Årstall fra og med 2003.

For studenter som matcher beskrivelsen over så hentes det tilsvarende data fra 2 semester senere. Hvis det ikke finnes data fra dette semesteret vil studenten likevel være med i utvalget, men det vil da mangle verdier i TIL-feltene.

## Datakilde detaljer

Feltene i datakilden er gitt suffiks FRA eller TIL for å markere hvilket av de to semestrene det er sankk om. Felter uten suffiks er FRA-felter.

Studentmobilitet defineres gjerne som at man bytter studieprogram innenfor samme nivå. For å begrense populasjonen til det som er relevant/interessant er det lagt til noen boolske variabler som kan brukes som filtre:

- Behold studienivå = True: Betyr at begge studieprogram tilhører samme studienivå (NSDNIVAKODE).
- Byttet fakultet = True: Betyr at fra- og til-fakultet er ulike (fakultet er kombinasjonen av tosifret kode og navn).
- Byttet studieprogram = True: Betyr at fra- og til-studieprogram er ulike (STUDIEPROGRAMKODE_RAPPORTERING).
- Frafalt = True: Betyr at TIL-variablene er tomme (NULL). Det innebærer at studenten ikke er registrert på noe program 2 semestre etter FRA-semesteret.

## STAR rapporter som bruker datakilden

- [Studieprogramledere](../Rapporter/Studieprogramledere.md)

## Opprettede kalkulasjoner

- **Behold studienivå**: ```IIF([NSDNIVAKODE_FRA] = [NSDNIVAKODE_TIL], TRUE, FALSE)```
- **Byttet fakultet**: ```IIF([FAKULTET_FRA] != [FAKULTET_TIL], TRUE, FALSE)```
- **Byttet studieprogram**: ```IIF([STUDIEPROGRAMKODE_FRA] != [STUDIEPROGRAMKODE_TIL],TRUE,FALSE)```
- **Frafalt**: ```IIF(ISNULL([INSTITUSJONSNR_EIER_TIL]),TRUE,FALSE)```
- **Antall studenter**: ```COUNTD([PERSONLOPENR])```

## Underliggende tabeller

### Faktatabeller

Hovedtabellen er fak_gjennomstr_student.

- fak_gjennomstr_student
- fak_gjennomstr_studprog_ind

### Dimensjonstabeller

- dim_studieprogram
- dim_studieniva
- dim_sted
- dim_person
- dim_alder
- dim_campus
- dim_semester
- dim_studieretning
