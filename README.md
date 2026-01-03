# E-mailová šablona "PetPal Passport"

Tento repozitář obsahuje HTML e-mailovou šablonu pro upozornění na platnost očkování, navrženou pro projekt PetPal Passport.

## Struktura souborů

- `index.html`
  - Slouží jako **HTML náhled** e-mailu. Můžete jej otevřít v jakémkoliv webovém prohlížeči a okamžitě vidět vizuální podobu šablony.

- `outlook-template.emltpl`
  - Je **šablona pro Microsoft Outlook (pro Mac)**, odvozená z `index.html`. Formát `.emltpl` umožňuje snadné vytváření nových e-mailů přímo z této šablony v Outlooku.

## Jak použít šablonu v Microsoft Outlook

1. Otevřete aplikaci **Microsoft Outlook** na vašem Macu.
2. V horním menu zvolte **File** -> **New** -> **Email From Template...**.
3. V dialogovém okně vyberte soubor `outlook-template.emltpl` a potvrďte.
4. Outlook vytvoří nový e-mail, který bude přesně odpovídat vzhledu šablony. Nyní můžete upravit obsah a odeslat jej.

## Jak upravit a uložit šablonu v Microsoft Outlook

Pokud chcete provést změny přímo v šabloně a uložit ji jako novou verzi:

1. Otevřete šablonu v Outlooku pomocí **File** -> **New** -> **Email From Template...** a vyberte `outlook-template.emltpl`.
2. Proveďte požadované úpravy v těle e-mailu (změňte text, datum, jména atd.).
3. Pro uložení jako nová šablona:
   - Zvolte **File** -> **Save As Template...** (nebo **Save As...** a vyberte formát `.emltpl`)
   - Zadejte nový název souboru (např. `outlook-template-upravena.emltpl`)
   - Vyberte umístění, kam chcete šablonu uložit
   - Klikněte na **Save**

**Poznámka:** Změny v předmětu a odesílateli (hlavičky `Subject:` a `From:`) není možné provést přímo v Outlooku. Tyto části lze upravit pouze v textovém editoru otevřením souboru `.emltpl`.

## Technický popis šablony

Šablona je vytvořena s důrazem na maximální kompatibilitu napříč e-mailovými klienty, zejména s ohledem na Microsoft Outlook, který pro vykreslování HTML používá renderovací engine z Microsoft Word.

- **Formát**: Soubor `.emltpl` je v podstatě textový soubor ve formátu MIME.
- **Kódování obsahu**: Tělo e-mailu používá `Content-Transfer-Encoding: quoted-printable`, což zajišťuje správné zobrazení znaků s diakritikou. Znaková sada je `UTF-8`.
- **Předmět (Subject)**: Předmět e-mailu je kódován pomocí **Base64** v souladu s RFC 2047 (`=?utf-8?B?...?=`). To je klíčové pro správné zobrazení diakritiky v předmětu ve všech klientech.
- **Struktura**: Layout je postaven na **tabulkách (`<table>`)**, nikoliv na moderních CSS vlastnostech jako Flexbox nebo Grid, protože tabulkový layout má nejlepší podporu v e-mailových klientech.
- **Styly**: Veškeré CSS styly jsou **inline**, tzn. jsou vloženy přímo do `style` atributu HTML tagů.

## Úprava dynamických částí šablony

Přímo v souboru `outlook-template.emltpl` jsou vloženy speciální HTML komentáře, které označují místa určená k úpravě. Tyto komentáře nejsou v e-mailu viditelné.

**Označení vypadá takto:**
`<!-- TEMPLATE: Popis pole -->` ... obsah k úpravě ... `<!-- /TEMPLATE -->`

### Seznam upravitelných polí:

- `<!-- TEMPLATE: EMAIL_SUBJECT -->`
  - **Co upravit**: Zakódovaný text v hlavičce `Subject:`. Pro vygenerování správného Base64 textu můžete použít online nástroje nebo Python skript.
- `<!-- TEMPLATE: EMAIL_FROM -->`
  - **Co upravit**: Jméno a e-mailová adresa v hlavičce `From:`.
- `<!-- TEMPLATE: VACCINATION_NAME -->`
  - **Co upravit**: Název očkování v hlavním textu (např. `Vzteklina`).
- `<!-- TEMPLATE: PET_NAME -->`
  - **Co upravit**: Jméno mazlíčka (např. `Max`).
- `<!-- TEMPLATE: DAYS_COUNT -->`
  - **Co upravit**: Počet dní do vypršení platnosti (např. `7 dní`).
- `<!-- TEMPLATE: EXPIRY_DATE -->`
  - **Co upravit**: Konkrétní datum v orámovaném boxu (např. `1. 2. 2025`).
- `<!-- TEMPLATE: CONTACT_EMAIL -->`
  - **Co upravit**: `mailto:` odkaz v tlačítku "Kontaktujte nás".

