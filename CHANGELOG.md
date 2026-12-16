# Ändringslogg

Versionsnummer: **stor.mellan.liten**. Stor = något fungerar på ett nytt sätt, mellan = ny funktion, liten = rättat fel.

## PLC-simulator

### 1.9.0 – 2026-12-16
- **Bygg 3D-scenen från I/O-listan med Claude.** I 3D-vyn finns knappen **✦ Bygg från I/O-listan**. Claude läser adresserna, symbolerna och kommentarerna och en valfri beskrivning av anläggningen, och bygger sedan ett utkast som visas direkt i scenen.
- Under tiden visar sidopanelen Claudes **antaganden**, vilka signaler som **inte kom med** och **frågor** om sådant som är oklart. Svara och bygg om tills det stämmer, och skriv själv vad du vill ändra. Rader som inte gick att tolka skickas automatiskt tillbaka till Claude.
- Scenen kopplas till FBD-programmet. Funktionen kräver inloggning på Claude.

### 1.8.0 – 2026-12-16
- **Markera med ruta lägger till.** Varje ny ruta lägger till fler block i markeringen, i stället för att ersätta den. Ett klick på en tom yta avmarkerar.
- **Stödlinjer när man drar.** Block flyttas i steg om 5 och fäster mot andra block. Rosa linjer visar när kanter eller mitten ligger i linje med ett annat block. En rosa markering visar när en ledning blir helt rak. Avståndsmärken (till exempel 44 | 44) visar när blocket ligger mitt emellan två andra. Det fungerar både för enskilda block och för markerade grupper.
- Rättat: korta förklaringar delades fel vid kolon, till exempel "En aktuator:".

### 1.7.0 – 2026-12-16
- **Enklare verktygsfält på en rad.** Kör, Ett varv, Nollställ och cykeltid ligger kvar framme. Resten är samlat i menyerna **Arkiv** (exempel, sparade program, spara/ladda, dela länk, ST-kod, rensa), **Visa** (blockstil, adresser, Factory I/O-läge, språk) och **Verktyg** (I/O-lista, gruppera, snygga till).
- **?-menyn** uppe till höger samlar Kom igång-guiden, **Hjälp om ett block eller en knapp**, **Kortkommandon** och **Skicka feedback**.
  - Med Hjälp om ett block eller en knapp klickar man på ett block, en del i listan eller en knapp och får en förklaring.
  - Skicka feedback ersätter de två knapparna Rapportera bugg och Önskemål.

### 1.6.0 – 2026-12-16
- **Grupper**: markera flera block och klicka på **Gruppera** (Ctrl+G). Du får namnge gruppen direkt, och den visas med en ram och en etikett överst.
- Dra i etiketten för att flytta hela gruppen. Klicka på etiketten för att byta namn.
- **Avgruppera** (samma knapp, eller Ctrl+Shift+G) löser upp gruppen, och blocken ligger kvar. Grupper sparas med programmet och fungerar med Ångra.

### 1.5.0 – 2026-12-16
- **I/O-lista**: en tabell över alla ingångar och utgångar i FBD med adress (X0, Y0, AI0), symbol, typ, kontakttyp, kommentar och aktuellt värde. Där kan man byta symbolnamn och skriva kommentarer, och Visa hoppar till blocket. Den ersätter I/O-översikten i sidopanelen.
- Varje sensor och aktuator har nu en fast **adress** och en **symbol** som man väljer själv. Knappen **Adresser**, eller rutan i I/O-listan, växlar mellan att visa adresser och symboler på blocken.
- Kortare instruktioner. Långa förklaringar i meddelanderaden och sidopanelen visar bara första meningen, och resten finns bakom en **?**-knapp som öppnar en ruta med hela förklaringen.

### 1.4.0 – 2026-12-16
- **Snygga till** utgår nu från hur du har placerat blocken i stället för att bygga om allt. Sensorer och aktuatorer tvingas inte längre till vänster och höger.
- Block som står ungefär ovanför varandra rättas upp i samma kolumn, och ordningen och avstånden du har valt behålls.
- Ledningar som nästan är raka blir helt raka, och block som ligger för tätt eller överlappar flyttas isär. Stora mellanrum trycks inte ihop.

### 1.3.0 – 2026-12-16
- Ny knapp **Snygga till** i FBD. Den ordnar blocken i kolumner från vänster till höger efter hur signalen går, med jämna mellanrum och så raka ledningar som möjligt.
- Först visas en förhandsvisning med de gamla platserna streckade. **Visa före** jämför, **Använd** (eller Enter) flyttar blocken och **Avbryt** (eller Esc) låter allt vara.
- Är flera block markerade ordnas bara de. Anteckningar följer med blocket de är kopplade till. Ångra fungerar som vanligt.

### 1.2.0 – 2026-12-16
- Shift-klick på ett block i FBD markerar alla dess kopplingar med ett blått sken. Själva ledningen behåller sin färg, så att man fortfarande ser om den är 0 eller 1. Shift-klicka på fler block för att markera deras kopplingar också. Klick utan Shift eller Esc släcker markeringen.

### 1.1.0 – 2026-12-15
- Knapparna **Rapportera bugg** och **Önskemål** öppnar formulären i GitHub Issues.
- Knappen **English/Svenska** byter språk på hela gränssnittet. Valet sparas i webbläsaren. Variabelnamnen i exemplen är fortfarande svenska.
- Guiden finns på engelska och nämner de nya knapparna.

### 1.0.0 – 2026-12-15
Första versionen i repot. Innehåller allt som byggts hittills:
- Ladder med kontakter, spolar, parallellgrenar, timers, räknare och ST-kod.
- Funktionsblock i kursstil och med IEC-symboler: AND2, OR2, XOR, NOT, RS, SR, RTRIG, FTRIG, TON, TOF, TP, räknare, jämförelser och aritmetik.
- Sensorer i grönt och aktuatorer i rött, gul text för 1 och vit för 0.
- Ctrl-klick för att koppla, markera med ruta, flytta grupper, oändlig yta, zoom, panorera med mellanslag.
- Anteckningar som kan kopplas till block, och genomskinliga ledningar bakom block.
- Factory I/O-läge som varnar för bakåtkopplingar.
- 3D-scen i stil med Factory I/O (bara för ägaren).
- Exempel (bara för ägaren), sparade program, dela med länk och en guide första gången.
- Ägarläge via hemlig länk.
