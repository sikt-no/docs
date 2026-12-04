# Dimensjoner i Datavarehus

Databasen er bygd opp med et stjerne skjema design med faktatabeller og dimensjonstabeller.

En total oversikt over tabellene og hva de inneholder ligger i [Kolonner](../Info/Kolonner.md).

## Faktatabeller

Faktatabeller er hovedtabellen som dimensjonstabellene blir joinet mot og er i flere tilfeller basert på tabeller i FS. Faktatabellen inneholder hovedsakelig numerisk og målbare data. De er brukt som kjernen i Datakildene som er tilgjengelige i Tableau som blir linket til relevante dimensjonstabeller og de definerer granulariteten som datakildene bruker.

## Dimensjonstabeller

Dimensjonstabeller brukes på tvers av flere datakilder og inneholder konkrete typer data. Dette er informasjon slik som alderinformasjon, semesterinformasjon og personinformasjon.
