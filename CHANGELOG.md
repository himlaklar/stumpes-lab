# Ändringslogg

Versionsnummer: **stor.mellan.liten**. Stor = något fungerar på ett nytt sätt, mellan = ny funktion, liten = rättat fel.

## PLC-simulator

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
