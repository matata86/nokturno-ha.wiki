# Používání

## Karta na dashboardu

![Karta Nokturno](images/karta-hlavni.png)

Karta má záložky **Domů**, **Knihovna** a **Stažené**. Na úvodní obrazovce shora dolů:

- **Vyhledávací pole** s tlačítkem **Hledat** — jedno hledání pro filmy i seriály napříč všemi nastavenými zdroji.
- **Historie posledních 10 hledání** (chipy pod polem) — klepnutím se hledání spustí znovu, křížkem se historie smaže.
- **Pokračovat ve sledování** — rozkoukané filmy a rozkoukané seriály (dlaždice s plakátem). Zůstává vidět i chvíli po vypnutí obou Kodi — poslední známý stav se cachuje, takže karta nezůstane prázdná jen proto, že zrovna žádné Kodi neodpovědělo.
- **Můj seznam** (od 5.2.5) — oblíbené tituly sdílené s Kodi; přidáš ho tlačítkem v hlavičce detailu, u položky v **Hlídané** jde titul jedním klepnutím přesunout do Mého seznamu (přestane se hlídat).
- **Hlídané** (dříve „K zhlédnutí“) — vlastní seznam ("chci vidět") i propojený Trakt.tv watchlist. Titul, který zatím nikde není (**"zatím ne"**), se automaticky hlídá na pozadí — jakmile se objeví první stream, nebo později přibude další zdroj, přijde notifikace.
- **Sledované seriály** — seriály, u kterých je zapnuté sledování nových dílů; ikonky vpravo přepínají sledování a otevírají poslední díl.
- **Stažené** — soubory stažené do Home Assistantu, s tlačítky přehrát / poslat do mobilu / smazat.

## Hledání a výsledky

Po zadání dotazu a klepnutí na **Hledat** (tlačítko během hledání ukazuje procenta postupu) se zobrazí mřížka plakátů:

![Výsledky hledání](images/karta-vysledky.png)

Pokud dotaz najde jak filmy, tak seriály, nabídnou se přepínačem obě kategorie zvlášť. Otevřením titulu (poster ukáže procenta při načítání streamů) se přejde na detail:

![Detail titulu se streamy](images/karta-detail-streamy.png)

- Nahoře plakát/pozadí titulu a popis.
- Ikona záložky vpravo nahoře přidá/odebere titul ze seznamu **K zhlédnutí**.
- **Hledat torrenty** — tlačítko pro dohledání přes Prowlarr, jen na vyžádání (viz [Nastavení](Nastaveni#torrenty-prowlarr-qbittorrent)).
- Ikona zeměkoule u streamu = hraje i mimo domácí síť.
- Barevný štítek u každého streamu (HellSpy, WebShare, Sosáč, Luna, Sledujteto, FastShare, Přehraj.to) říká zdroj; u streamu jsou tlačítka **přehrát v Kodi**, **poslat do mobilu**, **stáhnout**, **zkopírovat odkaz**.

### Když automatické hledání nestačí

Dole v seznamu streamů (ať už je prázdný, nebo něco najde) je tlačítko **Zkusit fulltext na WebShare, HellSpy, Sledujteto a FastShare**:

![Tlačítko Zkusit fulltext](images/karta-streamy-fulltext.png)

Spustí uvolněnější hledání, které najde i soubory s neobvyklým názvem, jaké běžný přísný filtr odmítne jako "podobný, ale jiný titul". Takové výsledky mají u sebe ikonku otazníku — jde o neověřenou shodu, posouzení názvu souboru nech na sobě (viz [Řešení problémů](Reseni-problemu)).

## Soubory z vlastního úložiště

Když máš v [Nastavení](Nastaveni#vlastní-úložiště) vyplněné úložiště, soubory, které k titulu patří, jsou v detailu **mezi streamy vždy první**, se **zeleným štítkem** s názvem úložiště. Dál se s nimi pracuje stejně jako s ostatními streamy:

- **Přehrát v Kodi** — Kodi dostane přímý odkaz na soubor i s heslem k úložišti (v hlavičce). Doplněk v Kodi úložiště nastavené mít nemusí.
- **Přehrát na jiném přehrávači** (TV, Chromecast, prohlížeč), **Poslat do mobilu** a **Kopírovat odkaz** — soubor jde přes Home Assistant: přehrávač dostane dočasný podepsaný odkaz na `/api/nokturno/storage/…` (platí 12 h, do mobilu 24 h), HA soubor stáhne z úložiště a pošle dál, přetáčení funguje. Heslo k úložišti z HA neodejde.
- **Stáhnout** — stáhne soubor z úložiště do složky pro stahování (přes stejný podepsaný odkaz, platí 48 h).

Nový soubor se v úložišti objeví nejpozději do hodiny (dashboard Nokturna ho umí ohlásit hned — viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Vlastni-uloziste#kdy-doplněk-uvidí-nový-soubor)).

## Sledované seriály

Ikona oka u seriálu zapne/vypne sledování nových dílů. Na pozadí běží kontrola každých 6 hodin — nový díl se ohlásí, až **má i stream** (ne jen že byl odvysílaný). Díl bez data vydání se počítá za neodvysílaný (od 6.2.9), takže se nehledají díly, které se teprve natáčejí. Chybí-li ve zdrojích díly uprostřed sezóny, kontrola zkusí i nejnovější sezónu (od 5.4.1), takže notifikace vždy znamená "jde se rovnou dívat", ne jen "vyšlo".

## K zhlédnutí (watchlist)

Kombinuje vlastní ruční seznam a (je-li propojený) Trakt.tv watchlist. Kontrola dostupnosti běží jednou denně (`nokturno.trakt_watchlist`, dá se spustit i ručně) a hlásí:

- **poprvé nalezený stream** u titulu, který dřív žádný neměl,
- **přibylo víc zdrojů** u titulu, který streamy už měl — třeba se objevila lepší kvalita nebo další jazyk.

## Stahování a odkazy do mobilu

Tlačítko stáhnout u streamu stáhne soubor (i s titulky) do složky nastavené v [Nastavení](Nastaveni#stahování-vpn-a-oznámení). Tlačítko "poslat do mobilu" pošle odkaz přes vybranou `notify` službu — mimo domácí síť funguje díky nastavené VPN/Tailscale adrese.

## Stav zdrojů

`sensor.nokturno_stav_zdroju` (od 6.3.2) ukazuje, které zdroje potřebují zásah: vypršelé předplatné WebShare, účet bez VIP, pauza HellSpy po HTTP 429, Luna, která neběží, Sledujteto bez Premium, došlý kredit FastShare, nespárovaný CZtor, pauza Přehraj.to po HTTP 429, nedostupné úložiště. Hodnota je počet takových zdrojů, **0 = vše v pořádku**, takže se na to dá pověsit automatizace jedním porovnáním. V atributech je u každého zdroje úroveň (`ok`/`warn`/`fail`), kód příčiny a čísla. Senzor se neptá po síti, čte uložený stav obnovovaný každých 6 hodin.

## Služby jen pro správce

`nokturno.delete_file` a `nokturno.share_file` (od 6.1.6) smí spustit jen správce Home Assistantu; volání z automatizace nebo skriptu (bez uživatele) projde dál. Přehrání a stažení streamu z karty jede podle adresy streamu, na který jsi klikl, ne podle pořadí — přehraje se vždy vybraný soubor.

## Synchronizace s Kodi

Zhlédnuto, rozkoukaná pozice (i konkrétní čas), **Můj seznam** a historie hledání se sdílí obousměrně s Kodi doplňkem. Vedou k tomu dvě cesty, které jde používat současně (Nastavení integrace → sekce *Synchronizace s Kodi*):

- **Kodi v domácí síti** — přímo přes `sync_key` (Kodi: *Nastavení → Synchronizace → Středisko: Home Assistant*).
- **Kodi kdekoli** (od 6.6.0) — přes skupinu na dashboardu Nokturna: první Kodi skupinu založí a ukáže kód `NKT-XXXX-XXXX-XXXX-XXXX`, ten zadáš do pole *Kód skupiny*. Home Assistant se stane dalším členem skupiny a přebírá změny i od Kodi mimo domácí síť. Data jsou zašifrovaná a server je nepřečte.

Co se sdílí, jde vypnout zvlášť (zhlédnuto, Můj seznam, historie). Běží na pozadí, žádná ruční akce není potřeba.

Pokračuj na [Řešení problémů](Reseni-problemu), pokud něco nefunguje podle očekávání.
