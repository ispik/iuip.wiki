## Usługa wyszukiwania tras
### Założenia

Usługa wyszukiwania tras oblicza trasę przechodzącą przez wszystkie wskazane 
współrzędne na wskazanej warstwie, zaczynającą się w pierwszym z wskazanych 
punktów oraz kończącą się w ostatnim z wskazanych punktów.

Pozostałe punktu należy traktować jako punkty pośrednie trasy.

Usługa wyszukiwania odczyta z konfiguracji usługi wyszukiwania czy dla wskazanej 
warstwy i profilu należy uwzględniać kierunkowość oraz listę nazw atrybutów, którch wartości 
należy dołączyć do opisu trasy.

*`TBD` - szczegóły sposobu odczytywania konfiguracji usługi wyszukiwania*

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/directions/directions.json`*

## Narzędzie wyszukiwania tras
### Założenia

Narzędzie wyszukiwania tras korzystać będzie z serwisu "basic search", do pobierania współrzędnych 
punktów trasy lub z dedykowanej kontrolki do pobierania współrzędnych z mapy. 

Do wyszukania trasy wymagane jest podanie co najmniej punktu początkowego i punktu końcowego trasy 
oraz wskaznie rodzaju trasy do wyszukiwania.

Konfiguracja narzędzia wyszukiwania będzie zawierała atrybut `options`, w którym to zawarta będzie tablica 
identyfikatorów rodzajów tras wraz z etykietą, dla każdego z typu trasy.

Przykładowa konfiguracja wygląda następująco:

```json
{
    "name": "search_route",
    "panel": "leftpanel",
    "text": "Wyznacz trasę",
    "description": "Wyznaczanie trasy",
    "options": {
        "searchRoutes": [
            {
                "description": "Samochód",
                "id": "2134"
            },
            {
                "description": "Pieszo",
                "id": "2135"
            },
            {
                "description": "Rower",
                "id": "2136"
        ]
    }
}
```

Opis opcji:

+ `description` - *Opis wyszukiwarki*

+ `id` - *ID z tabeli GPT_TOOL_SEARCH_ROUTE*



### Żądanie wyszukania trasy


Wyszukanie trasy realizowane będzie za pomocą wysłania żądania `HTTP GET` z następującymi parametrami:

+ `r` - *identyfikator warstwy (typu trasy) [long]*
+ `p` - *kod [projection] EPSG układu współrzędnych, w którym zapisane są współrzędne punktów [string]*, np.
+ `pa` - *lista współrzędnych punktów w formacie: x,y;[x1,y1];...;[xn,yn] [string]*
		Lista punktów musi zawierać co najmniej współrzędne 2 punktów.
		Pierwszy z punktów należy traktować jako punkt początkowy.
		Ostatni z punktów należy traktować jako punkt końcowy.
		Pozostałe punkty należy traktować jako punkty pośrednie.

Wszystkie parametry są obowiązkowe.

Przykładowe żądanie:
[.../rest/.../directions.json?`r`=2134&`p`=EPSG:4326&`pa`=18.22,51.11;18.33,51.13](http://kalisz-dale.ispik.pl:8080/gpt4/rest/service/find/directions/directions.json?r=213&p=EPSG:4326&pa=18.22,51.11;18.33,51.13)

Ze względów bezpieczeństwa dobrze byłoby przyjąć jakiś limit punktów, np. max. 10 punktów pośrednich.

### Odpowiedź na żądanie wyszukania trasy

W odpowiedzi na żądanie wyszukania trasy usługa wyszukiwania tras odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success`= "true" - *flaga oznaczająca, że wyszukanie trasy powiodło się [boolean]*
+ `projection` - *kod [EPSG] [epsg] układu współrzędnych, w którym zapisana jest wyszukana trasa, np. 'EPSG:4326' [string]*
+ `track` - *tablica zawierająca opis odcinków trasy*

Element `track` powienie zawierać następujące informacje:

+ `label` - *opis odcinka trasy [string]*
	Zależy od atrybutów wskazanych w konfiguracji usługi wyszukiwania tras np. 'Mickiewicza, Kalisz', 'A4', 'CH Plaza, Słoneczna 5 - Wieluń'
+ `geom` - *odcinek w formacie [WKT] [wkt] [string]* np. LINESTRING(18.23 50.45, 18.34 50.55)

Przykład poprawnej odpowiedzi:

```json
{
    "success": "true",
    "projection": "EPSG:4326",
	"track": [
        {
            "label": "Mickiewicza 1",
            "geom": "LINESTRING(18.23 50.45, 18.34 50.55)"
        },
        {
            "label": "A4",
            "geom": "LINESTRING(18.34 50.55, 17.34 50.35)"
        },
        {
            "label": "GIS w Kaliszu na finiszu!",
            "geom": "LINESTRING(17.34 50.35, 17.35 50.36)"
        }
	]
}
```

Przykład 'błędnej' odpowiedzi (tzn. z komunikatem o błędzie)

+ `error` = true - *flaga oznaczająca, że wyszukanie trasy nie powiodło się [boolean]*
+ `message` - *informacja na temat tego dlaczego wyszukiwanie trasy nie powiodło się [string]*

```json
{
	"error": "true",
	"message": "Ja tu widzę niezły burdel siostry!"
}
```

[epsg]: http://spatialreference.org/
[wkt]: http://en.wikipedia.org/wiki/Well-known_text
