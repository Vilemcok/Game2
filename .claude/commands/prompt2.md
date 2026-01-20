# Dokumentuj Posledný Prompt

Tento príkaz dokumentuje posledný použitý prompt v sekcii "2. Zbierka Promptov" v súbore dokumentácie.

## Proces

1. **Detekcia Posledného Promptu**
   - Pokús sa zistiť posledný prompt z kontextu konverzácie Claude Code
   - Ukáž detekovaný prompt používateľovi
   - Spýtaj sa v slovenčine: "Toto je prompt, ktorý chceš zdokumentovať?"
   - Ponúkni možnosti: Áno / Nie
   - Ak prompt nemožno detekovať alebo používateľ odpovie "Nie", požiadaj o manuálne vloženie promptu

2. **Načítanie Dokumentačného Súboru**
   - Prečítaj súbor: `C:\Workspace_Vipo\zadanie-dokument\priloha-c-sablona.md`
   - Analyzuj sekciu "2. Zbierka Promptov"
   - Automaticky zisti číslo nasledujúceho promptu (Prompt #X)

3. **Interaktívne Zbieranie Údajov**

   Spýtaj sa PO JEDNOM na nasledujúce polia, VŽDY ponúkni predvolené možnosti + možnosť vlastného vstupu:

   **a) Názov promptu:**
   - Ponúkni krátky popis založený na detekovanom prompte
   - Umožni vlastný vstup

   **b) Nástroj:**
   - Ponúkni možnosti: Claude Code (Odporúčané) / ChatGPT / GitHub Copilot / Cursor / Iné
   - Umožni vlastný vstup

   **c) Kontext:**
   - Ponúkni typické možnosti pre .NET projekt:
     - Setup projektu
     - API implementácia
     - Databáza / Entity Framework
     - Testovanie
     - Docker konfigurácia
     - Dokumentácia
     - Debugging
     - Refaktoring
     - Iné
   - Umožni vlastný vstup

   **d) Výsledok:**
   - Ponúkni hodnotenie:
     - ✅ Fungoval perfektne (first try)
     - ⭐⭐⭐⭐ Dobré, potreboval malé úpravy
     - ⭐⭐⭐ OK, potreboval viac úprav
     - ⭐⭐ Slabé, musel som veľa prepísať
     - ❌ Nefungoval, musel som celé prepísať

   **e) Čo som musel upraviť / opraviť:**
   - Ponúkni možnosti:
     - Nič, fungoval perfektne
     - Drobné opravy syntaxe
     - Úpravy logiky
     - Prepísanie časti kódu
     - Kompletné prepísanie
     - Iné
   - Umožni vlastný vstup s detailným popisom

   **f) Poznámky / Learnings:**
   - Ponúkni možnosti:
     - Potreboval som byť viac špecifický v prompte
     - AI dobre rozumela kontextu projektu
     - Treba pridať viac detailov o použitých technológiach
     - Prompt bol príliš všeobecný
     - Dobrý príklad efektívneho promptu
     - Iné
   - Umožni vlastný vstup s poznatkami

4. **Vytvorenie Novej Entry**
   - Zostav novú položku promptu podľa formátu zo šablóny
   - Použite PRESNÝ formát ako je v súbore priloha-c-sablona.md
   - Format:
     ```
     ### Prompt #X: [Názov]

     **Nástroj:** [Nástroj]
     **Kontext:** [Kontext]

     **Prompt:**
     ```
     [Text promptu]
     ```

     **Výsledok:**
     [x] [Vybraté hodnotenie]

     **Čo som musel upraviť / opraviť:**
     ```
     [Popis úprav]
     ```

     **Poznámky / Learnings:**
     ```
     [Poznámky]
     ```
     ```

5. **Zobrazenie a Potvrdenie**
   - Ukáž používateľovi kompletne zostavenú sekciu
   - Spýtaj sa: "Je táto dokumentácia správna? Mám ju uložiť do súboru?"
   - Ponúkni možnosti: Áno / Nie, uprav / Zruš
   - Ak "Nie, uprav", umožni editáciu konkrétnych polí
   - Ak "Zruš", skonči bez uloženia

6. **Uloženie do Súboru**
   - PO potvrdení používateľom pridaj novú položku do sekcie "2. Zbierka Promptov"
   - Pridaj PRED ďalší prázdny Prompt template (Prompt #X+1)
   - NEPREPÍŠAJ existujúce položky
   - Zachovaj pôvodnú štruktúru a formátovanie
   - Použite Edit tool na precíznu úpravu

7. **Záverečná Správa**
   - Potvrď používateľovi: "Prompt #X bol úspešne zdokumentovaný!"
   - Ukáž cestu k súboru
   - Pripomeň, že príkaz môže byť znovu použitý kedykoľvek

## Dôležité Pravidlá

- **NIKDY nevymýšľaj obsah** - vždy sa spýtaj používateľa
- **NIKDY nemodifikuj existujúce položky** - len pridaj novú
- **VŽDY zachovaj formátovanie** zo šablóny priloha-c-sablona.md
- **VŽDY ponúkaj predvolené možnosti** + vlastný vstup
- **VŽDY sa pýtaj PO JEDNOM** poli naraz
- **VŽDY čakaj na potvrdenie** pred zápisom do súboru
- **Všetka komunikácia MUSÍ byť v slovenčine**
- **Automaticky zisti číslo** nasledujúceho promptu (nepýtaj sa)

## Príklad Použitia

```
Používateľ: /prompt2

Claude: Detekoval som tento prompt z kontextu:
"Create a new Claude Code command in .claude/commands/prompt2.md"

Toto je prompt, ktorý chceš zdokumentovať?
[ ] Áno
[ ] Nie

Používateľ: Áno

Claude: Náš ďalší prompt bude Prompt #3.

Aký je názov pre tento prompt?
[ ] Napísať vlastnú odpoveď
[ ] Vytvorenie dokumentačného príkazu (Odporúčané)

...
```

## Technické Poznámky

- Cieľový súbor: `C:\Workspace_Vipo\zadanie-dokument\priloha-c-sablona.md`
- Príkaz je opakovateľne použiteľný
- Automatická detekcia čísla promptu predchádza chybám
- Používa AskUserQuestion tool pre každé pole
