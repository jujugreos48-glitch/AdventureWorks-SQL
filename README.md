# Försäljningsuppföljning – AdventureWorks2025

Öppna **AdventureWorks_analys.ipynb**. Notebooken innehåller G-analyser, resultatkontroller och VG-periodjämförelser, med tabeller, diagram och förklaringar.

## Förutsättningar
- SQL Server 2025 med AdventureWorks2025 återställd från kursens backup.
- Microsoft ODBC Driver 18 for SQL Server på datorn där Python körs.
- Python och VS Code med Python- och Jupyter-tilläggen, eller motsvarande Jupyter-miljö. Ursprungliga körningar gjordes med Python 3.13.16.

## Installera Pythonpaket
Kör i terminalen för den Pythonmiljö som används som notebookens kernel:

```bash
python -m pip install -r requirements.txt
```

## Ställ in anslutningen
I anslutningscellen anger du `server`, eventuell `port` och `auth`.
- Lokal standardinstans på Windows: `server = r"."`, `port = None`, `auth = "windows"`.
- För SQL-inloggning: välj `auth = "sql"` och ange `username`. Lösenord efterfrågas dolt när cellen körs.
- Databasen ska vara `AdventureWorks2025` och drivrutinen `ODBC Driver 18 for SQL Server`.
- Ange port separat från servernamnet.
- `trust_local_certificate = True` används här endast för egen lokal övningsserver med självsignerat certifikat. Använd `False` när certifikatet kan verifieras. Kryptering är påslagen.

## Körning
1. Välj rätt Python-kernel.
2. Starta om kerneln och kör alla celler uppifrån och ned (Restart Kernel / Run All).
3. Kontrollera ansluten databas, tabeller, diagram och att kontrollerna visar True.
4. Spara notebooken efter körningen så att resultaten finns kvar.

G-analyserna omfattar hela datumperioden. VG jämför januari 2024 med januari 2025 samt januari 2024 med januari 2026. Perioderna anges vid funktionsanropen. Startdatum ingår, slutdatum ingår inte.

Måttet är SUM(LineTotal), inklusive rabatter men utan skatt och frakt. Alla orderstatusar ingår. Ingen valuta antas.

## Filer och dataskydd
Repo: AdventureWorks_analys.ipynb, README.md och requirements.txt. Ladda inte upp backupfilen, lösenord eller andra privata projektfiler. Kontrollera även sparade utdata och eventuella felmeddelanden innan publicering.

## Kontroll av den redigerade versionen
Notebooken har ordnats om och dubblerade avsnitt har tagits bort. Sparade tabeller och diagram kommer från de tidigare körningarna mot den lokala databasen. Pythonkodens syntax har kontrollerats, men hela den omordnade notebooken behöver köras på nytt mot den lokala SQL Server-instansen före inlämning.
