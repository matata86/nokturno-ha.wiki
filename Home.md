# Nokturno pro Home Assistant – wiki

Integrace a karta **Nokturno** pro Home Assistant. Je to především přehrávač **vlastního úložiště** (WebDAV – NAS, Nextcloud, server). Volitelně umí hledat i u vyhledávačů třetích stran (WebShare, Sosáč, Luna, HellSpy, Sledujteto, FastShare, CZtor, Přehraj.to). Titul pustí v Kodi nebo na jiném přehrávači, stáhne ho i s titulky do Home Assistantu, pošle odkaz do mobilu a hlídá nové díly seriálů i filmy, které zatím nikde nejsou.

![Výsledky hledání v kartě](images/karta-vysledky.png)

## Stránky

- **[Instalace](Instalace)** – HACS, přidání integrace, karta na dashboard, propojení s Kodi, aktualizace
- **[Nastavení](Nastaveni)** – všechny sekce formuláře integrace
- **[Používání](Pouzivani)** – karta, hledání, přehrání, Hlídané, Můj seznam, stahování, synchronizace s Kodi
- **[Služby a senzory](Sluzby-a-senzory)** – senzory pro automatizace a služby integrace
- **[Řešení problémů](Reseni-problemu)** – časté dotazy

## V kostce

- **Vlastní úložiště** – až tři WebDAV složky. Soubory, které k titulu patří, jsou mezi streamy první a pustí se v Kodi i na jiném přehrávači. Viz [Nastavení](Nastaveni#vlastní-úložiště) a [Používání](Pouzivani#soubory-z-vlastního-úložiště).
- **Karta na dashboardu** – hledání, výběr streamu, přehrání, stažení a poslání do mobilu bez dálkového ovladače.
- **Stahování do Home Assistantu** i s titulky a **odkazy do mobilu**.
- **Hlídané** – kontrola nových dílů hlídaných seriálů (každých 6 hodin) a dostupnosti hlídaných titulů (jednou denně, i z watchlistu Trakt.tv). Oznámení přijde, až se dá opravdu dívat. Kontrola je společná s Kodi, takže se na každém zařízení neopakuje. Podrobně v nápovědě: [Hlídané](https://matata86.github.io/nokturno-napoveda/cs/hlidane).
- **Stav zdrojů** – senzor, který hlásí, který zdroj potřebuje zásah; hodí se na automatizaci.
- **Synchronizace s Kodi** – zhlédnuté, rozkoukané, Můj seznam, historie hledání a Hlídané, doma přes klíč a kdekoli přes skupinu.
- **Česky, slovensky i anglicky** podle jazyka Home Assistantu.

Integrace sdílí zdroje i logiku s [doplňkem Nokturno pro Kodi](https://github.com/matata86/plugin.video.nokturno). Co který zdroj dělá a co potřebuje, je podrobně ve [wiki doplňku, stránka Zdroje a účty](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-ucty) – platí i tady.

## Právní upozornění

Nokturno je především přehrávač a správce **vlastního úložiště** – obsahu, který si nahraješ a zpřístupníš (např. přes WebDAV). Vyhledávače třetích stran (WebShare, Sosáč, HellSpy, Sledujteto, FastShare, Přehraj.to, CZtor, Luna) jsou jen volitelná doplňková služba – integrace sama žádný obsah nehostuje. Plný text se ukáže v prvním kroku přidání integrace (souhlas je povinný) a je na <https://nokturno.stream/terms>.

## Pomoc

Návody k nejčastějším problémům jsou v **[nápovědě Nokturna](https://matata86.github.io/nokturno-napoveda/)**. Když nepomůže, zeptej se:

1. **[Facebooková skupina Nokturno](https://www.facebook.com/groups/nokturno)** – první místo, kde se ptát. Odpovídáme tam my i ostatní uživatelé.
2. [GitHub Issues](https://github.com/matata86/nokturno-ha/issues) – jen pro chyby v kódu integrace, ne pro dotazy k nastavení.

Když něco nefunguje, napiš do skupiny, co se stalo, a přidej výpis z *Nastavení → Systém → Protokoly* (hledej `nokturno`).

## Odkazy

- Repozitář: <https://github.com/matata86/nokturno-ha>
- Nokturno pro Kodi: <https://github.com/matata86/plugin.video.nokturno>
- Nokturno pro Stremio (i Nuvio): <https://github.com/matata86/nokturno-stremio>
- Doplňky pro Home Assistant (Luna, Sosáč proxy): <https://github.com/matata86/ha-addons>

---

☕ **Podpoř projekt:** [Ko-fi](https://ko-fi.com/matata86) · [PayPal](https://paypal.me/matata86) · Bitcoin `bc1qhjwt8xxmuym0xsd50yfpvjph00386uz73gqwlc`
