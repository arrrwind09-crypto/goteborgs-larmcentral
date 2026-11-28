# Göteborgs Larmcentral

Ett larmcentralsspel för Göteborgs stad. Det bygger på det riktiga vägnätet från OpenStreetMap, på riktiga stationer och anropssignaler och på Göteborgs stads flygfoto.

## Innehåll

| Fil | Vad |
|---|---|
| `index.html` | Hela spelet med inloggningen |
| `users.json` | Kontona (användarnamn och hashade lösenord, aldrig lösenorden i klartext) |
| `vec2.json` | Byggnader för kartan |
| `orto/` | Flygfoton och satellitbild (424 bilder, ca 77 MB) |
| `.nojekyll` | Gör att GitHub Pages serverar filerna som de är |

## Lägga upp på GitHub Pages

1. Skapa ett nytt repo på github.com, till exempel `goteborgs-larmcentral`.
2. Ladda upp innehållet i den här mappen. Med git:
   ```
   git init
   git add .
   git commit -m "Göteborgs Larmcentral"
   git branch -M main
   git remote add origin https://github.com/DITT-NAMN/goteborgs-larmcentral.git
   git push -u origin main
   ```
   Det går också att dra in filerna under **Add file → Upload files** på github.com. Webbgränssnittet tar högst 100 filer åt gången, så ladda upp `orto/` i omgångar.
3. Gå till **Settings → Pages**, välj **Deploy from a branch**, grenen `main` och mappen `/ (root)`, och spara.
4. Efter någon minut ligger spelet på `https://DITT-NAMN.github.io/goteborgs-larmcentral/`.

## Konton

- Kontot **Admin** finns från början. Byt gärna lösenordet första gången du loggar in.
- Man kan inte registrera sig själv. Administratören loggar in och klickar på **Konton** i sidhuvudet för att skapa konton, byta lösenord eller ta bort konton.
- Ändringar sparas först bara i administratörens webbläsare. För att de ska gälla för alla klickar du på **Ladda ner users.json** och laddar upp filen till repot, så att den ersätter den gamla.

## Om säkerheten

Inloggningen är en enkel spärr, inte ett riktigt skydd. GitHub Pages kan bara visa statiska filer och har ingen server som kan kontrollera inloggningar. Den som vill kan därför läsa spelets filer direkt, och med GitHub Free måste repot dessutom vara publikt för att Pages ska fungera. Lösenorden lagras bara som saltade PBKDF2-hashar, men använd inte lösenord som du använder någon annanstans.

## Källor

- Vägar och byggnader © OpenStreetMap-bidragsgivare (ODbL)
- Flygfoto: Göteborgs Stad (öppna data)
- Satellitbild: Sentinel-2 cloudless 2016 av EOX (CC BY 4.0)
- Alla personer, fordon och patienter i registren är påhittade.
