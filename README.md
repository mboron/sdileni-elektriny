## O aplikaci

Desktopová hobby aplikace pro všechny fanoušky FVE a sdílení elektřiny v České republice. 

Slouží pro vizualizaci a analýzu dat exportovaných z portálu EDC.

---

## Instalace

Aplikaci si můžete stáhnout v sekci [Releases](https://github.com/mboron/sdileni-elektriny/releases).

### Windows

1. Ze sekce **Releases** stáhněte soubor `sdileni_elektriny_*_windows.zip`.
2. Rozbalte archiv do libovolné složky.
3. Spusťte soubor `sdileni_elektriny.exe`.

> Aplikace nevyžaduje instalaci – stačí spustit přímo z rozbalené složky.

> Antivirový program (Avast, AVG, apod.) může chtít aplikaci otestovat při jejím prvním spuštění.

### macOS

1. Ze sekce **Releases** stáhněte soubor `sdileni_elektriny_*_macos.app.zip`.
2. Rozbalte stažený archiv – vznikne soubor `sdileni_elektriny.app`.
3. Přesuňte aplikaci do složky **Aplikace** (volitelné, ale doporučené).
4. Při prvním spuštění může macOS zobrazit upozornění, že aplikace pochází od neidentifikovaného vývojáře. V takovém případě:
    - Otevřete **Nastavení systému** → **Soukromí a zabezpečení**.
    - V sekci **Zabezpečení** klikněte na **Přesto otevřít**.

---

## Soukromí a bezpečnost dat

Aplikace **neodesílá žádná data na internet**. Veškerá importovaná data i informace o odběrných místech jsou ukládány výhradně lokálně do databáze SQLite v zařízení uživatele. 

Aplikace používá připojení k internetu pouze v těchto případech:
- stahování dat z portálu EDC,
- ověřování dostupnosti nové verze aplikace na GitHubu.

---

## Funkce

- **Import dat** – Import CSV souborů exportovaných z portálu EDC do lokální SQLite databáze. Aplikace automaticky opravuje formátovací odlišnosti v exportu EDC (mezery v názvech sloupců, desetinná čárka místo tečky).
- **Stažení dat z EDC portálu** – Automatické přihlášení k portálu EDC, vyžádání a stažení exportu za zvolené období a jeho rovnou naimportování do databáze – bez nutnosti ručně exportovat a vybírat CSV soubor.
- **Správa míst** – Přiřazení EAN čísel (odběrných i výrobních míst) k pojmenovaným lokalitám.
- **Přehled dat** – Procházení importovaných dat s filtry a přehlednou tabulkou.
- **Analýza spotřeby** – Přehledy spotřeby elektrické energie pro vybraná odběrná místa a časová období (den / týden / měsíc / rok):
  - Celková spotřeba, spotřeba ze sítě a sdílená elektřina
  - Koláčový graf rozdělení spotřeby
  - Sloupcový graf časového průběhu spotřeby
  - Graf průměrného příkonu (W) – periodický i denní profil (96× 15min intervalů)
- **Analýza výroby** – Přehledy výroby elektrické energie pro vybraná výrobní místa a časová období:
  - Celková výroba, sdílená elektřina a prodej do sítě
  - Koláčový a sloupcový graf průběhu výroby
  - Srovnávací analýza výroby a spotřeby (přebytek, nedostatek, soběstačnost)
- **Nastavení** – Uživatelská nastavení aplikace
- **Export dat** – Export databáze pro zálohu nebo přenos

---

## Jak dostat data z EDC do aplikace

Data lze do aplikace dostat dvěma způsoby: **automatickým stažením přímo z portálu EDC** (doporučeno – rychlejší a bez nutnosti ručně exportovat a stahovat CSV), nebo **ručním exportem a importem CSV souboru**.

### A. Automatické stažení dat z portálu EDC

#### 1. Nastavte přístup k portálu EDC

1. V levém menu vyberte obrazovku **Nastavení** a sekci **EDC portál**.
2. Vyplňte **Uživatelské jméno** a **Heslo**, kterými se přihlašujete na [portál EDC](https://portal.edc-cr.cz).
3. Vyplňte **Skupinu sdílení** – přesný název skupiny sdílení (SSE), ze které se mají data stahovat.
4. Zvolte režim **Rozsah dat pro import**:
   - **Automaticky (od posledních dat)** – aplikace sama navrhne období od posledního importovaného data až po nejnovější dostupné.
   - **Ruční výběr** – období si při každém stažení zvolíte sami na obrazovce Import.
5. Klikněte na **Uložit**. Volitelně můžete použít tlačítko **Test připojení** k ověření zadaných přihlašovacích údajů.

> **Bezpečnost:** Heslo se neukládá do databáze aplikace ani do logů, ale výhradně do zabezpečeného úložiště operačního systému (Keychain na macOS, Credential Manager na Windows).

#### 2. Stáhněte a naimportujte data

1. V levém menu vyberte obrazovku **Import**.
2. V kartě **Stáhnout data z EDC portálu** zkontrolujte navržené období (v režimu *Ruční výběr* zadejte datum od/do sami) a případně zvolte **Typ dat** (Denní / Měsíční hodnoty).
3. Klikněte na **Stáhnout a importovat**.
4. Aplikace postupně: přihlásí se k portálu EDC, vyžádá export dat, počká na vygenerování reportu, stáhne soubor a naimportuje jej do lokální databáze – průběh každého kroku je zobrazen.
5. Po dokončení se zobrazí potvrzovací zpráva se souhrnem importovaných záznamů, případně chybová zpráva s možností akce **Zkusit znovu**.

> **Poznámka:** Portál EDC umožňuje jen jedno aktivní přihlášení najednou, aplikace se proto po dokončení stažení z portálu vždy automaticky odhlásí.

> **Poznámka k časovému limitu:** Pokud vyprší čas při čekání na vygenerování reportu, tlačítko **Zkusit znovu** nevyžádá nový export, ale pokusí se stáhnout výsledek téhož již rozpracovaného reportu – report totiž na portálu dál generuje bez ohledu na aplikaci. Nový export lze vyžádat až po restartu aplikace.

### B. Ruční export a import CSV souboru

#### 1. Přihlaste se na portál EDC

Přejděte na [portál EDC](https://www.edc-cr.cz) a přihlaste se ke svému účtu.

#### 2. Exportujte data sdílení elektřiny

1. V menu portálu přejděte do sekce **SPRÁVA DAT** → **Zobrazení a export dat**.
2. Zvolte Skupinu sdílení a požadované časové období (doporučujeme exportovat po měsících).
3. Zvolte tento typ zobrazení: Zobrazení dat pro jednotlivé výrobní a odběrná EAN.
4. Zaškrtněte volbu "Naměřená data" i "Výsledky vyhodnocení".
5. Jako typ dat nejlépe vyberte "Aktuální k datu" a nechte vybrané dnešní datum.
6. Spusťte export a stáhněte výsledný soubor ve formátu **CSV**.
7. Zkontrolujte, že jsou v exportu zahrnuty **všechna vaše odběrná i výrobní místa (EAN)**.

> **Důležité nastavení exportu:** Správné nastavení exportu je zobrazeno na snímku obrazovky v aplikaci na obrazovce *Import dat* (sekce „Jak připravit data o sdílení elektřiny pro import"). Dodržte toto nastavení, aby šla data správně importovat.

#### 3. Importujte data do aplikace

1. Otevřete aplikaci **Sdílení elektřiny**.
2. V levém menu vyberte obrazovku **Import**.
3. Klikněte na tlačítko **Vyberte soubor** a vyberte stažený CSV soubor.
4. Zkontrolujte zobrazený název souboru.
5. Klikněte na **Importovat data**.
6. Aplikace soubor automaticky zpracuje, opraví formátovací odlišnosti EDC exportu a uloží data do lokální databáze.
7. Po úspěšném importu se zobrazí potvrzovací zpráva.

> **Poznámka:** Pokud pro daný časový interval již data existují, budou aktualizována (ne zduplikována). Import lze opakovat i pro stejné období.

### C. Nastavte odběrná a výrobní místa

Aby aplikace mohla správně zobrazovat analýzy, je nutné přiřadit EAN čísla k pojmenovaným místům.

1. V levém menu vyberte obrazovku **Místa**.
2. Klikněte na **Přidat místo** a zadejte název (např. „Dům", „Chata").
3. U každého místa přiřaďte příslušná EAN čísla:
   - **Odběrné EAN** – čísla odběrných míst (spotřeba elektřiny)
   - **Výrobní EAN** – čísla výrobních míst (výroba elektřiny z FVE)
4. Uložte změny.

> **Poznámka:** EAN čísla jsou součástí importovaných dat. Pokud jste již data importovali, najdete dostupná EAN čísla v přehledu dat.

### D. Prohlédněte si data

Po úspěšném importu přejděte na obrazovky **Analýza spotřeby** nebo **Analýza výroby** a vyberte místo a časové období, které chcete zobrazit.

## Sdílení elektřiny

Pravidla sdílení elektřiny jsou popsána na: https://www.edc-cr.cz/pro-verejnost/nase-temata/sdileni-elektriny/

## Podpora vývoje

Pokud Vám tato aplikace přijde užitečná a chtěli byste podpořit její vývoj, můžete zvážit příspěvek na: https://ko-fi.com/michalboron

## Licence

Software je poskytován zdarma pro osobní i komerční použití.

Není dovoleno:
• software dále prodávat, pronajímat ani sublicencovat,
• využívat logo, název aplikace ani jméno autora k propagaci vlastních služeb nebo produktů.

Autor nenese žádnou odpovědnost za škody vzniklé používáním tohoto softwaru.

Webové stránky aplikace najdete na https://www.boronit.cz/sdileni-elektriny/

## Historie verzí

### v1.2.0
- Nové funkce:
    - Automatické upozorňování na nové verze programu
 
- Změny:
    - Licence uvolněna i pro komernční použití

- Změny:
  - Uvolnění licence i pro komerční použití

### v1.1.0
- Nové funkce:
  - Možnost automaticky stahovat data z EDC portálu

- Vylepšení:
  - Optimalizace rychlosti vykreslování grafů
  - Aktualizace použitých knihoven

### v1.0.1

- Vylepšení:
  - Možnost vybrat více míst při analýze spotřeby

- Opravy:
  - Oprava výpočtu sdílené elektřiny
  - Oprava popisků grafů
  - Oprava záhlaví tabulky na obrazovce Data
  - Oprava překladů obrazovky Data
  - Oprava obrázku na obrazovce Import

### v1.0.0
- Prvotní verze s podporou Windows 64 a MacOS.
