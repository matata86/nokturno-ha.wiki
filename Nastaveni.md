# Nastavení

Všechna pole jsou v **Nastavení → Zařízení a služby → Nokturno → Konfigurovat** (stejný formulář vyplňuješ i při prvním přidání integrace). Nic není povinné — vyplň jen zdroje, které skutečně používáš; zbytek klidně nech prázdný. Formulář je česky, slovensky i anglicky podle jazyka Home Assistantu, hesla se zadávají skrytě a ukládají se odděleně od předvoleb.

Vlastní úložiště je hlavní funkce integrace, viz [Vlastní úložiště](#vlastní-úložiště) níž. Podrobný popis, **co jednotlivé volitelné zdroje z internetu (WebShare, Sosáč, Luna, HellSpy, Sledujteto, FastShare, CZtor, Přehraj.to) dělají a co dávají navíc** — obzvlášť Luna — je v [wiki Kodi doplňku, sekce Zdroje a nastavení](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni), platí beze změny i tady. Tahle stránka popisuje jen konkrétní **pole formuláře** v HA.

## Vlastní úložiště

Až tři složky s vlastními soubory na WebDAV (NAS, Nextcloud, server) — od verze **3.1.1**. Pro každé úložiště (1–3) jsou čtyři pole:

| Pole | K čemu |
|---|---|
| **Úložiště N — adresa složky (WebDAV)** | např. `https://nas.example.cz:5006/video/` nebo `https://cloud.example.cz/remote.php/dav/files/jmeno/Video/`. Prázdné = úložiště vypnuté. |
| **Úložiště N — uživatel** / **heslo** | přihlášení k úložišti (HTTP Basic); bez hesla nech prázdné |
| **Úložiště N — název u streamů** | např. `NAS` — ukáže se v kartě na zeleném štítku u streamu |

Úložiště musí být dosažitelné **z Home Assistantu** (HA soubory prochází a přehrávačům je předává). Jak soubory pojmenovat, aby se k titulům přiřadily (rok u filmu, `S01E02` u dílu, složka s originálním názvem), je podrobně ve [wiki Kodi doplňku → Vlastní úložiště](https://github.com/matata86/plugin.video.nokturno/wiki/Vlastni-uloziste) — platí beze změny i tady.

## Volitelné zdroje z internetu

## Účty a zdroje

![Nastavení — účty](images/nastaveni-1-ucty.png)

| Pole | K čemu |
|---|---|
| **WebShare — e-mail** / **heslo (nebo uložený hash)** | Přihlášení k WebShare — přímé hledání a přehrávání. Heslo může být obyčejné, nebo 40znakový "salted hash" (stejný formát jako WebShare doplněk pro Stremio). |
| **Streamuj.tv — uživatel (pro Sosáč)** / **heslo** | Přehrávač Sosáče — katalogy samotné jsou veřejné, tohle je potřeba jen pro skutečné přehrání streamů ze Sosáče. |
| **Sledujteto — e-mail** / **heslo (přehrávání jen s Premium)** | Přihlášení k Sledujteto (od 3.0.0) — hledá se s každým účtem, přehrát jde jen s Premium. Rozlišení a zvuk posílá přímo jejich API. Podrobně viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni#sledujteto). |
| **FastShare — uživatel** / **heslo (přehrání z kreditu nebo neomezeného tarifu)** | Přihlášení k FastShare (od 5.1.0) — hledá se i bez účtu, přehrání jde z kreditu (podle přenesených dat) nebo s neomezeným stahováním. Mimo Kodi (mobil, jiný přehrávač, stažení do HA) jde soubor přes Home Assistant, protože potřebuje cookie z přihlášení. Zvuk se z hlavičky čte jen s neomezeným stahováním. Podrobně viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni#fastshare). |
| **CZtor** (přepínač) | Sedmý zdroj (od 6.0.0), placený katalog cztor.com. Po zapnutí se otevře krok s párováním, viz [CZtor](#cztor). |
| **Přehraj.to** (přepínač) | Osmý zdroj (od 7.1.0). Zapnutý ve výchozím stavu, funguje i bez účtu. |
| **Přehraj.to — e-mail / heslo (nepovinné)** | Premium účet přehraj.to. Bez něj je vidět jen první strana výsledků a přehrává se překódovaný soubor v 1080p; s účtem se stránkuje a stahuje původní soubor včetně 4K. Přehraj.to počítá každé přihlášení jako zařízení, proto se integrace přihlašuje jen jednou za pár hodin. |
| **Luna — adresa serveru** / **token** | Adresa (`http://IP:7126`) a přístupový token/adresa doplňku Luny — stejný princip jako v Kodi (setup stránka `http://IP-Luny:7126/setup`). Podrobně viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni#luna-absolute-cinema). |
| **Synchronizace s Kodi** (sekce) | **Klíč pro Kodi v domácí síti** (`sync_key`) — zadává se v Kodi doplňku v *Nastavení → Synchronizace*. **Kód skupiny** (od 6.6.0) — `NKT-XXXX-XXXX-XXXX-XXXX` z prvního Kodi (*Založit skupinu*); Home Assistant se tím stane členem skupiny a synchronizuje i s Kodi mimo domácí síť. Zvlášť jde vypnout zhlédnuto, Můj seznam a historii. Viz [Synchronizace s Kodi](Pouzivani#synchronizace-s-kodi). |
| **TMDB — API klíč** (nepovinné, jen bez Luny — pro české tituly a popisy) | Vlastní zdarma klíč z themoviedb.org. Bez Luny je hlavním zdrojem českých popisů/obsazení; **má přednost i před Lunou**, pokud je vyplněný (Luna pak zůstává jen zdrojem streamů). Návod na založení klíče je v [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni#vlastní-databáze-filmů-a-seriálů-tmdb). |

Bez jediného vyplněného zdroje výše katalog a hledání titulů pořád fungují — jen anglicky přes Cinemetu (poslední článek řetězce databáze filmů). Skutečné přehrání ale vždy potřebuje aspoň jeden zdroj streamů.

## CZtor

Zapni přepínač **CZtor** v nastavení integrace. Bez spárování se otevře krok s PINem:

1. Na `cztor.com/activate` (přihlášený k účtu) si vyžádej PIN — zařízení se na webu CZtoru jmenuje „Nokturno (Home Assistant)“.
2. PIN opiš do formuláře a dej Odeslat.
3. Nepotvrzený PIN hlásí chybu (nejdřív ho potvrď na webu), vypršelý PIN je potřeba vyžádat nový. Odškrtnutím přepínače se CZtor vypne a formulář se uloží bez párování.

Heslo integrace nikdy nevidí, uloží se jen tokeny (`.storage/nokturno/cztor_session.json`). Zda je účet spárovaný, ukáže [`sensor.nokturno_stav_zdroju`](Pouzivani#stav-zdrojů).

## Přehrávání

![Nastavení — přehrávání](images/nastaveni-2-prehravani.png)

- **Výchozí přehrávač (Kodi)** — entita `media_player`, do které se pouští streamy (výběr z entit integrace Kodi v HA).
- **Preferovaný jazyk zvuku** — `—` (bez preference) / CZ / SK / EN / HU (maďarština, od 5.5.0) — podle čeho se řadí a filtruje.
- **Preferovat prostorový zvuk (5.1 a víc)**.
- **Skrýt SD streamy**.
- **Max. datový tok** (Mb/s, 0 = bez omezení).
- **Řazení streamů** — `source` (podle zdroje) / `quality` (nejlepší kvalita první) / `size_desc` (největší soubory první, výchozí) / `size_asc`.

## Stahování, VPN a oznámení

![Nastavení — stahování](images/nastaveni-3-stahovani.png)

- **Složka pro stahování** — např. `/media/nokturno`, kam se ukládají stažené soubory. Přerušené stahování (restart HA, výpadek) naváže od místa, kde skončilo; zdroj, který přestane posílat data, se po 2 minutách ticha vzdá a jde zkusit znovu.
- **Adresa mimo domácí síť (Tailscale/VPN)** — pro odkazy do mobilu: pokud posíláš odkaz na stažený soubor mimo domácí síť, potřebuje HA vědět, na jaké externí adrese je dosažitelný.
- **Oznámení o stažení a nových dílech** (např. `notify.mobile_app_telefon`; prázdné = oznámení jen v HA) — kam se posílají notifikace o dokončeném stahování, novém dílu sledovaného seriálu, nebo dostupnosti titulu ze seznamu k zhlédnutí.
- **Trakt.tv — Client ID / Client Secret** (z [trakt.tv/oauth/applications](https://trakt.tv/oauth/applications)) — propojení vlastní Trakt aplikací; po vyplnění se spustí párování přes službu `nokturno.trakt_auth`.

## Torrenty (Prowlarr, qBittorrent)

![Nastavení — torrenty](images/nastaveni-4-torrenty.png)

Torrenty jsou **poslední záchrana** — použijí se, jen když žádný stream (WebShare/Sosáč/Luna/HellSpy/Sledujteto/FastShare) nic nenajde.

- **Prowlarr — adresa** a **API klíč** — pro hledání torrentů (tlačítko "Hledat torrenty" u titulu bez streamů).
- **qBittorrent — adresa**, **jméno** (jen když web UI vyžaduje přihlášení) a **heslo** — kam se torrenty odesílají ke stažení.
- **Hledat i na HellSpy** — přepínač, jestli se má HellSpy zapojit do hledání streamů.
- **Upozornit N dní před koncem předplatného WebShare** (0 = vypnuto) — posuvník, kolik dní předem hlásit blížící se konec VIP.
- **Posílat anonymní statistiky** — anonymní, agregovaná telemetrie (od 3.0.0 i které zdroje máš zapnuté, bez účtů) (žádné přihlašovací údaje, žádná IP, žádný obsah hledání) — jde vypnout tímhle přepínačem.

Pokračuj na [Používání](Pouzivani).
