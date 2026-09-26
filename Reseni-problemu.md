# Řešení problémů

Návody k nejčastějším problémům jsou v **[nápovědě Nokturna](https://matata86.github.io/nokturno-napoveda/)**. Tady najdeš odkaz ke každému problému. Když nic nepomůže, napiš do [facebookové skupiny Nokturno](https://www.facebook.com/groups/nokturno).

Problémy se zdroji (chybějící jazyk zvuku, nabídnutý jiný titul, anglické popisy) platí stejně jako v Kodi — viz [Řešení problémů v Kodi](https://github.com/matata86/plugin.video.nokturno/wiki/Reseni-problemu). Stav zdrojů ukazuje senzor [Stav zdrojů](Sluzby-a-senzory#stav-zdrojů).

## Integrace hlásí „vyžaduje opravu"

WebShare odmítl přihlášení. Jak ho opravit: [Zdroj hlásí „nesedí jméno nebo heslo“](https://matata86.github.io/nokturno-napoveda/cs/prihlaseni).

## HACS nenabízí novou verzi

Jak aktualizaci vynutit: [Jak zjistit verzi a aktualizovat](https://matata86.github.io/nokturno-napoveda/cs/aktualizace).

## "Pokračovat ve sledování" je prázdné, i když mám rozkoukaný film

Karta si pamatuje poslední známý stav a ukazuje ho, i když Kodi zrovna neběží. Když je prázdné i tak, zkontroluj, že integrace Kodi v Home Assistantu zařízení vidí: entita `media_player.kodi_…` musí existovat a aspoň jednou být dostupná.

## Karta nereaguje na kliknutí / vypadá zaseklá

Zkus službu `nokturno.clear_cache` (*Nástroje pro vývojáře → Akce*). Po aktualizaci integrace obnov stránku úplně (Ctrl+Shift+R), prohlížeč si drží starou verzi karty.

## Notifikace nechodí

- V [Nastavení](Nastaveni#stahování-a-odkazy) musí být v poli **Oznámení o stažení a nových dílech** platná služba `notify.` (třeba `notify.mobile_app_telefon`). Prázdné pole pošle oznámení jen do Home Assistantu, ne do mobilu.
- Nové díly se kontrolují každých 6 hodin, hlídané tituly jednou denně. Oznámení tedy přijde až při nejbližší kontrole.
- Hned zkontrolovat jde službou `nokturno.check_series` (nové díly) nebo `nokturno.trakt_watchlist` (hlídané tituly).

## Odkaz do mobilu nefunguje mimo domácí síť

Vyplň **Adresu mimo domácí síť** v [Nastavení](Nastaveni#stahování-a-odkazy). Bez ní odkaz vede na adresu v domácí síti, která mimo ni neodpoví.

## Přehrání v Kodi nic nedělá

- Ve **Výchozích přehrávačích (Kodi)** musí být zařízení, kde je nainstalovaný [doplněk Nokturno pro Kodi](https://github.com/matata86/plugin.video.nokturno). Integrace přehrává přes `plugin://plugin.video.nokturno/…`.
- Entita Kodi v Home Assistantu musí být dostupná. V Kodi musí být zapnuté ovládání přes webový server (*Nastavení → Služby → Ovládání*).
- Když se přehrání spustí, ale v Kodi se nic neděje, pošli nám log z Kodi, viz [Potřebuju poslat podklady k chybě](#potřebuju-poslat-podklady-k-chybě).

## Synchronizace s Kodi nefunguje

- **Kodi v domácí síti:** klíč musí být stejný v integraci (*Klíč pro Kodi v domácí síti*) i v Kodi (*Nastavení → Synchronizace*, kde je navíc adresa Home Assistantu). V Kodi musí být synchronizace zapnutá přepínačem a *Středisko synchronizace* musí být *Home Assistant*.
- **Kodi kdekoli:** v poli *Kód skupiny* musí být tentýž kód `NKT-XXXX-XXXX-XXXX-XXXX`, který ukázalo první Kodi po **Založit skupinu / otevřít připojení**. Prázdné pole znamená, že Home Assistant do skupiny nevstupuje.

## Stav zdrojů hlásí nespárovaný CZtor

V nastavení integrace zapni **Používat CZtor** a spáruj zařízení PINem na `cztor.com/activate`, viz [Nastavení](Nastaveni#cztor). Vypršelý PIN si vyžádej znovu.

## Notifikace o novém dílu nepřišla, i když seriál vyšel

Kontrola hlásí jen díly, které už mají datum vydání a stream. Díl bez data vydání se nehlídá, dokud se datum neobjeví.

## Senzory se jmenují jinak než v návodu

Názvy senzorů se překládají podle jazyka Home Assistantu. Starší instalace si ponechávají původní `entity_id` (třeba `sensor.nokturno_k_zhlednuti`). Skutečné `entity_id` najdeš v *Nastavení → Zařízení a služby → Entity*, viz [Služby a senzory](Sluzby-a-senzory).

## Potřebuju poslat podklady k chybě

U integrace **⋮ → Stáhnout diagnostiku**. Hesla, účty a klíče se do souboru nedostanou. Jde-li o přehrávání v Kodi, pošli i log z Kodi: [Jak poslat log](https://matata86.github.io/nokturno-napoveda/cs/poslat-log).

## Nic z tohohle nepomohlo

Kam napsat: [Kde hledat pomoc](https://matata86.github.io/nokturno-napoveda/cs/kde-hledat-pomoc).
