# Verze 1
## 1.0
**1.0.1** - Úplný začátek projektu, základní hlavní stránka a přihlášení
- Datum update: 09.11.2022
- Nahrání základního templatu stránky

**1.0.2** - Využití databáze MongoDB
- Datum update: 09.11.2022

**1.0.3** - Code cleaning
- Datum update: 11.11.2022
- Úprava kódu
- Zvolení formátovače

**1.0.4** - Přechod zpět na nerelační databázi
- Datum update: 12.11.2022
- Hosting nepodporuje MongoDB extension, musí se zpět na nerelační PMA

**1.0.5** - Validace vstupů od uživatele
- Datum update: 12.11.2022
- Nyní není možné se dostat do DB tak jednoduše
- Ochrana před SQL Injection

**1.0.6** - Oprava cest
- Datum update: 14.11.2022
- Zjednodušení přechodu z vývoje na server
- Oprava nefunkčních cest

**1.0.7** - Malé features
- Datum update: 15.11.2022

**1.0.8** - Vytvoření jednotlivého světa
- Datum update: 20.11.2022
- Vytvoření základního principu jednotlivého světa
- Možnost přidat nový svět


## 1.1 

**1.1.0** - Kompletně přidělaný jednotlivý svět
- Datum update: 03.12.2022
- Přidány permisse pro jednotlivé uživatele a ošetření do lezení do cizích světů
- Přidána možnost vytvořit a odebrat jednotlivou jednotku
- Přidána záložka bitev, kde momentálně je pouhý nadhled banneru, samotné generování není vytvořeno
- Přidáno info o světě, kde uživatel může vidět stručné info o světě
- Přidáno nastavení a možnost upravovat informace
- Opraveno spoustu bugů
- Opraveny cesty a využití requires

**1.1.1** - Ajax a Sweetalerty
- Datum update: 05.12.2022
- Přidány Sweetalerty, pěkné vypsání error hlášek
- Přidán Ajax, který dělá content dynamickým

**1.1.2** - Update přihlašování
- Datum update: 09.01.2023
- Upravení přihlašování, aby bylo více objektové
- Další update bude upravení redudantních sql příkazů

**1.1.3** - Struktura projektu
- Datum update: 13.01.2023
- Kompletní předělání struktury programu
- Správné rozsložkování a rozdělení templatů
- Oprava nefunkčních bugů
- Více OOP + přidání Singletonu pro konfiguraci a databázi
- Řešení redudentních SQL příkazů

**1.1.4** - Maximální počet světů
- Datum: 15.01.2023
- Přidán maximální počet světů, které si uživatel může vytvořit.

## 1.2

**1.2.0** - Bitvy
- Přidání způsobu souboje a generování bitev
- Přidání logování bitev
- Přidány stránky na generování bitev, zobrazení výsledků
- Zlepšení UX, nové chybové hlášky
- Lepší OOP a využití nového složkovacího způsobu
- Opraveno mnoho chyb

**1.2.1** - Restapi
- Přidáno kompletní restapi
- Všechny požadavky na stránce kromě loginu nyní míří na restapi. Login kvůli ochraně zůstává bez api
- Možnosti GET, POST, PUT a DELETE na:
  - Uživatele
  - Svět
  - Pravomoce (Jestli ji uživatel má, nebo nemá + přidání a odebrání)
  - Bojovníky

**1.2.2** - CSS
- Přidána responzivita
- Upravený vzhled
- 

** 1.2.3 ** - Restapi stránka
- Přidání nové stránky vysvětlující restapi