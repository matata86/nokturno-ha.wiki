# Používání

## Karta na dashboardu

![Karta Nokturno](images/karta-hlavni.png)

Shora dolů:

- **Vyhledávací pole** s tlačítkem **Hledat** — jedno hledání pro filmy i seriály napříč všemi nastavenými zdroji.
- **Historie posledních 10 hledání** (chipy pod polem) — klepnutím se hledání spustí znovu, křížkem se historie smaže.
- **Pokračovat ve sledování** — rozkoukané filmy a rozkoukané seriály (dlaždice s plakátem). Zůstává vidět i chvíli po vypnutí obou Kodi — poslední známý stav se cachuje, takže karta nezůstane prázdná jen proto, že zrovna žádné Kodi neodpovědělo.
- **K zhlédnutí** — vlastní seznam ("chci vidět") i propojený Trakt.tv watchlist. Titul, který zatím nikde není (**"zatím ne"**), se automaticky hlídá na pozadí — jakmile se objeví první stream, nebo později přibude další zdroj, přijde notifikace.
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
- Barevný štítek u každého streamu (HellSpy, WebShare, Sosáč, Luna, Sledujteto) říká zdroj; u streamu jsou tlačítka **přehrát v Kodi**, **poslat do mobilu**, **stáhnout**, **zkopírovat odkaz**.

### Když automatické hledání nestačí

Dole v seznamu streamů (ať už je prázdný, nebo něco najde) je tlačítko **Zkusit fulltext na WebShare, HellSpy a Sledujteto**:

![Tlačítko Zkusit fulltext](images/karta-streamy-fulltext.png)

Spustí uvolněnější hledání, které najde i soubory s neobvyklým názvem, jaké běžný přísný filtr odmítne jako "podobný, ale jiný titul". Takové výsledky mají u sebe ikonku otazníku — jde o neověřenou shodu, posouzení názvu souboru nech na sobě (viz [Řešení problémů](Reseni-problemu)).

## Sledované seriály

Ikona oka u seriálu zapne/vypne sledování nových dílů. Na pozadí běží kontrola každých 6 hodin — nový díl se ohlásí, až **má i stream** (ne jen že byl odvysílaný), takže notifikace vždy znamená "jde se rovnou dívat", ne jen "vyšlo".

## K zhlédnutí (watchlist)

Kombinuje vlastní ruční seznam a (je-li propojený) Trakt.tv watchlist. Kontrola dostupnosti běží jednou denně (`nokturno.trakt_watchlist`, dá se spustit i ručně) a hlásí:

- **poprvé nalezený stream** u titulu, který dřív žádný neměl,
- **přibylo víc zdrojů** u titulu, který streamy už měl — třeba se objevila lepší kvalita nebo další jazyk.

## Stahování a odkazy do mobilu

Tlačítko stáhnout u streamu stáhne soubor (i s titulky) do složky nastavené v [Nastavení](Nastaveni#stahování-vpn-a-oznámení). Tlačítko "poslat do mobilu" pošle odkaz přes vybranou `notify` službu — mimo domácí síť funguje díky nastavené VPN/Tailscale adrese.

## Synchronizace s Kodi

Zhlédnuto, rozkoukaná pozice (i konkrétní čas) a **Můj seznam** se sdílí obousměrně mezi HA integrací a Kodi doplňkem přes stejný `sync_key` (viz [Nastavení](Nastaveni#účty-a-zdroje)). Běží na pozadí, žádná ruční akce není potřeba.

Pokračuj na [Řešení problémů](Reseni-problemu), pokud něco nefunguje podle očekávání.
