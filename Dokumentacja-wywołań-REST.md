# GPT4: dokumentacja wywołań REST

Aplikacja GPT może być uruchamiana z parametrami określającymi jej początkowy stan. Ten dokument przedstawia interfejs REST służący do uruchamiania aplikacji z określonym stanem początkowym, a także wewnętrzny interfejs REST budujący opis konfiguracji aplikacji na potrzeby kodu JavaScript.

## Uruchamianie aplikacji

### Bezpośrednie otwieranie aplikacji

Bezpośrednie otwarcie aplikacji następuje za pomocą URL o postaci:

    http://host:port/gpt4/

W niektórych przypadkach GPT może być zainstalowane pod inną ścieżką (np. `/gpt4-dev`). Sytuacja taka jest przewidziana np. w opisanym dalej wywołaniu `select`, gdzie parametrem `gptpath` można określić docelową ścieżkę GPT jeżeli jest inna, niż standardowa.

Obsługiwane są następujące parametry żądania:

 * **profile** - identyfikator profilu, np. `profile=20948`. Jeżeli nie zostanie podany, używany jest profil domyślny określony w konfiguracji.
 * **projection** - projekcja, np. `projection=EPSG:2180`; Jeżeli nie zostanie podana, używana jest domyślna projekcja profilu, określona w konfiguracji.
 * **permalink** - identyfikator liczbowy permalinku, który ma zostać otwarty, np. `permalink=1234`;
 * **bbox** - prostokąt okalający fragment mapy, który ma zostać wyświetlony. Musi zostać podany w układzie współrzędnych określonym obowiązkowym parametrem **projection**. Jeżeli nie zostanie podany, mapa jest zbliżana na środek lub do ostatniego zapamiętanego przybliżenia.

### Wielokryterialne wyszukiwanie obiektów na warstwach

Istnieje możliwość otwarcia mapy w taki sposób, by zaznaczone zostały obiekty znajdujące się na dowolnych warstwach, wybrane według dowolnych kryteriów równościowych. Mapa będzie przy tym zbliżona tak, aby wyświetlać wszystkie zaznaczone obiekty.

Aby uruchomić aplikację w taki sposób, należy otworzyć URL o postaci:

    http://host:port/app-gpt-configurator/rest/service/select

Obsługiwane są następujące parametry żądania:

 * **profile** - identyfikator profilu, np. `profile=20948`;
 * **portal** - identyfikator portalu, np. `portal=1234`;
 * **projection** - projekcja, np. `projection=EPSG:2180`;
 * **criteria** - lista warstw oraz kryteriów wyszukiwania.
 * **gptpath** - opcjonalny, pozwala podać nazwę ścieżki wdrożenia GPT. Domyślnie, jeżeli nie zostanie podane nic, przyjmowany jest katalog `gpt4`.
 
Lista warstw oraz kryteriów wyszukiwania jest podawana w formacie `warstwa:kryteria;warstwa:kryteria`, gdzie po każdym identyfikatorze warstwy (liczbowy lub tekstowy GPT) następuje dwukropek oraz lista kryteriów. Poszczególne wpisy są rozdzielone **średnikami**.

Kryteria są określone w postaci listy `atrybut=wartość,atrybut=wartość`, rozdzielonej przecinkami. Obsługiwane są jedynie kryteria równościowe, tzn. atrybut musi być **równy** podanej wartości co do znaku. Nie są obsługiwane znaki wieloznaczne ani wyszukiwanie pełnotekstowe frazą.

Przykładowa lista warstw/kryteriów, wyszukująca wszystkie obiekty z warstwy `W1`, które mają atrybut `a` równy `1`, plus wszystkie obiekty z warstwy `W2`, które mają atrybut `b` równy `2` i jednocześnie atrybut `c` równy `3`:

    W1:a=1;W2:b=2,c=3

## Inne usługi

### layersAvailability

Usługa `layersAvailability` umożliwia pobranie (w formacie JSON) informacji o dostępności podanej projekcji w określonych warstwach dla zadanego profilu. Uruchomienie usługi następuje przez wygenerowanie zapytania `GET` pod adres URL:

    http://host:port/app-gpt-configurator/rest/service/layersAvailability.json

Obsługiwane są następujące parametry żądania:

 * **profile** - identyfikator profilu, np. `profile=20948`;
 * **projection** - projekcja, np. `projection=EPSG:2180`;
 * **layers** - lista rozdzielonych przecinkami identyfikatorów **liczbowych** warstw. Jeżeli może być pusta lub zawierać niepoprawne lub puste elementy (wszystkie elementy, które nie przekładają się na poprawną warstwę GPT są ignorowane i nie są umieszczane w wyniku).

Zwracana struktura JSON zawiera pola:

 - **success** - jeżeli `false`, wystąpił błąd;
 - **message** - opcjonalny komunikat błędu;
 - **results** - lista krotek zawierających pola `layerId` oraz `available`, określających dostępność podanej projekcji w konkretnych, poprawnie zlokalizowanych warstwach.

### layersDetailList

Usługa `layersDetailList` umożliwia pobranie (w formacie JSON) szczegółowych informacji o określonych warstwach. Uruchomienie usługi następuje przez wygenerowanie zapytania `POST` pod adres URL:

    http://host:port/app-gpt-configurator/rest/service/layersDetailList.json

Zapytanie musi zawierać następujące pola:

 - **profileId** - identyfikator profilu;
 - **projection** - projekcja;
 - **layers** - lista liczbowych identyfikatorów warstw GPT.

Zwracana jest struktora JSON zawierająca pola:

 - **success** - jeżeli `false`, wystąpił błąd;
 - **groupName** - nazwa grupy;
 - **results** - wynik zapytania w postaci listy struktur JSON zawierających dokładne informacje o poszczególnych warstwach.

## Interfejsy wewnętrzne

### Init

Podczas uruchamiania, część kliencka GPT domaga się od serwera IUIP/ISDP/GPT przekazania informacji o legendzie za pomocą wywołania `init.json`. Jest ono kierowane pod URL:

    http://host:port/app-gpt-configurator/rest/service/init.json

Obsługiwane są następujące parametry żądania:

 * **profile** - identyfikator profilu, np. `profile=20948`;
 * **portal** - identyfikator portalu, np. `portal=1234`;
 * **projection** - projekcja, np. `projection=EPSG:2180`;
 * **selection** - selekcja, określona w postaci `warstwa:fid,fid,...;warstwa:fid,...`;
 * **permalink** - identyfikator liczbowy permalinku, który ma zostać otwarty, np. `permalink=1234`;
 * **version** - wersja generowanego dokumentu `init.json`. W chwili obecnej obsługiwane są wersje `4.0.0` (stara, zawiera płaską listę warstw, grup i serwisów) oraz `5.0.0` (nowa, zawiera hierarchiczne drzewo legendy).
