# Arbetssätt för Stumpes Lab

Ägare: Karolina (himlaklar). Skriv alltid på svenska.

## Grundregler
- **En artifact per kursdel.** Uppdatera alltid den befintliga artifacten. Skapa aldrig en ny artifact för en ändring.
- **Koden i repot är originalet.** Ändra filen i `kursdelar/<del>/index.html`, publicera den till kursdelens artifact och committa samma fil.
- **Varje ändring som publiceras får en version.** Höj versionen i CHANGELOG.md och i tabellen i README.md, committa och skapa en release på GitHub med taggen `<del>-vX.Y.Z` och titeln `<Del> X.Y.Z`. Taggar går inte att pusha från Claudes git, så releasen skapas på github.com/himlaklar/stumpes-lab/releases/new i Karolinas Chrome.
- **Release-texten sammanfattar allt sedan förra publicerade releasen.** Kontrollera vilka releaser som finns (api.github.com/repos/himlaklar/stumpes-lab/releases). Om versioner däremellan inte har publicerats ska release-texten ta med deras ändringar också, grupperade som Nytt, Ändrat och Rättat.
- **Ärenden hanteras i GitHub Issues.** Hänvisa till ärendet i commit-meddelandet (till exempel `Rättar #3`) och skriv i CHANGELOG vilka ärenden versionen löser.

## Kursdelar
| Del | Mapp | Artifact-slug | Länk |
|---|---|---|---|
| PLC-simulator | kursdelar/plc-simulator | a6f5516c-2e52-4417-b825-5ec8bf5c8901 | https://claude.ai/artifact/McmeMmbGRtyyqeRnj9atxx |

PLC-simulatorns artifact är publik. Vid publicering krävs `shared_live: "public"` och `artifact_title: "PLC-simulator Ladder, FBD och 3D"`.

## Ny kursdel
Skapa mappen `kursdelar/<namn>/`, publicera en ny artifact för den, lägg till den i tabellerna ovan och i README.md, och lägg till den som val i `.github/ISSUE_TEMPLATE/*.yml`.
