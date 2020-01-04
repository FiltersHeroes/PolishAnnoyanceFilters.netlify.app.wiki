Zestaw danych: [FilterLists.toml](https://github.com/PolishFiltersTeam/PolishAnnoyanceFilters.netlify.com/blob/master/data/FilterLists.toml)

| Własność          | Opis                                                                              | Wymagane
|-------------------|-----------------------------------------------------------------------------------|---------
|`title`            |Nazwa listy.                                                                       | X
|`desc`             |Opis listy (można używać Markdown).                                                | X
|`subscribe`        |Adres URL do listy.                                                                | X
|`adblocker`        |Kompatybilność z adblockerami. Możliwe wartości to `ABP` (AB, ABP, uBO, NA i AG), `uBO` (uBO i NA), `NA`, `AG`, `hosts` (wszystkie programy obsługujące hosts włącznie z Pi-hole) i `Ph` (tylko Pi-hole).          | X
|`issues`           |Adres URL do zgłoszeń na GitHubie, GitLabie lub BitBucketcie.                      |
|`chat`             |Adres URL do czatu, np. Discord.                                                   |
|`mail`             |Adres e-mail.                                                                      |
|`form`             |Adres URL do formularza.                                                           |
|`donate`           |Adres URL do wsparcia pieniężnego.                                                 |
|`home`             |Adres URL do strony głównej.                                                       |
|`modules`          |Adres URL do modułów.                                                              |
|`requiredLocation` |Adres URL do wymaganego zasobu.                                                    |
|`requiredTitle`    |Nazwa wymaganego zasobu.                                                           |
|`requiredType`     |Typ linku wymaganego zasobu  (jeśli zasób nie jest listą filtrów, to wtedy wpisujemy `normal`, w przeciwnym wypadku należy pominąć).                                           |
|`requiredLocation2`|Adres URL do drugiego wymaganego zasobu.                                           |
|`requiredTitle2`   |Nazwa drugiego wymaganego zasobu.                                                  |
|`requiredType2`    |Typ linku drugiego wymaganego zasobu (jeśli zasób nie jest listą filtrów, to wtedy wpisujemy `normal`, w przeciwnym wypadku należy pominąć).                                   |
|`requiredLocation3`|Adres URL do trzeciego wymaganego zasobu.                                          |
|`requiredTitle3`   |Nazwa trzeciego wymaganego zasobu.                                                 |
|`requiredType3`    |Typ linku trzeciego wymaganego zasobu  (jeśli zasób nie jest listą filtrów, to wtedy wpisujemy `normal`, w przeciwnym wypadku należy pominąć).                                 |
|`requiredLocation4`|Adres URL do czwartego wymaganego zasobu.                                          |
|`requiredTitle4`   |Nazwa czwartego wymaganego zasobu.                                                 |
|`requiredType4`    |Typ linku czwartego wymaganego zasobu (jeśli zasób nie jest listą filtrów, to wtedy wpisujemy `normal`, w przeciwnym wypadku należy pominąć).                                  |
|`category`         |Kategorie list oddzielone przecinkiem (aktualnie dostępne opcje to: `bezpieczeństwo`, `reklamy`, `anty-adblock`, `społecznościowe`, `ciasteczka`, `irytujące`, `RSS`, `sponsorowane`, `e-handel`, `prywatność`).                      |
|`lang`             |Język stron zawartych na liście (aktualnie jest tylko `pl` dla polskich).            |
|`uBO_supp`         |Adres URL do listy uzupełniającej dla uBlocka Origin.                              |
|`AG_supp`          |Adres URL do listy uzupełniającej dla AdGuarda.                                    |      
|`supp`             |Adres URL do listy uzupełniającej dla uBO i AG.                                    |                                    