## Usługa do pobierania statystycznych informacji dla zadanej warstwy
### Opis

Założenie jest następujące: dane statystyczne określonej warstwy może być generowane na żądanie dla określonych 
fidów oraz dla całej selekcji na warstwie. W grę wchodzą następujące funkcje: sum, średnia, minimum oraz maksimum.

W przypadku pól typu integer oraz double dostępne są wszystkie wyżej wymienione funkcje.
W pozostałych przypadkach dostępne powinny być funkcje min oraz max (w przypadku pola string
min i max to pierwszy i ostatni element po sortowaniu, a więc leksykalnie najmniejszy i leksykalnie największy).
Nie będą wyznaczane statystyki dla atrybutów: geometrycznych, obrazków, dokumentów, inspireid.

Zakłada się, że usługa pobrania będzie dostępna pod adresem:  
 *`/rest/service/layerStatistics.json`*

### Żądanie - informacje statystyczne dla zadanej warstwy

Pobieranie informacji realizowane będzie za pomocą wysłania żądania `HTTP POST` z następującymi parametrami:

+ `layerId [long]` - *identyfikator warstwy (wymagane)*
+ `fids [string]` - *identyfikatory obiektów, brak oznacza całą selekcję (opcjonalne)*

Przykładowe żądanie:  
[.../rest/.../layerStatistics.json](http://localhost:8080/app-gpt-configurator/rest/service/layerStatistics.json)

BODY żądania:

```json
{
    "layerId": 12121,
    "fids": [
            "3453424242343243",
            "4523234234234332",
            "5555234234324324"	
    ]
}
```

### Odpowiedź - informacje statystyczne

W odpowiedzi na żądanie serwis powinien zwrócić dane statystyczne dla poszczególnych atrybutów.

+ `success [boolean]`= true - *flaga oznaczająca, że żądanie powiodło się*
+ `data` - *tablica zawierająca informacje statystyczne*

Element `data` powinien zawierać tablicę, w której umieszczone będą statystyki poszczególnych atrybutów.

Każdy poziom zawierać powinien następujące informacje:

+ `id [string]` - *identyfikator atrybutu (wymagane)*
+ `sum [long|string]` - *suma (opcjonalne)*
+ `avg [long|string]` - *średnia (opcjonalne)*
+ `min [long|string]` - *minimum (opcjonalne)*
+ `max [long|string]` - *maksimum (opcjonalne)*

Jeśli zwrócony zostanie wyłącznie identyfikator obiektu, oznacza to że nie ustawiono 
w żadnych wybranym obiekcie wartości tego atrybutu.

Przykład poprawnej odpowiedzi:  

```json
{
    "success": true,
    "data": [
        {
            "id": "GUID",
            "min": "c8f328b6-b0ba-bcb0-e040-007f010036a6",
            "max": "c8f328b7-120f-bcb0-e040-007f010036a6"
        },
        {
            "id": "Identyfikator",
            "min": "306101_1.0080.11/4",
            "max": "306101_1.0157.33/1"
        },
        {
            "id": "Obreb",
            "min": "080 Dobrzec",
            "max": "082 Os.Asnyka"
        },
        {
            "id": "TypJednostkiRejestrowej",
            "min": "G",
            "max": "G"
        },
        {
            "id": "NrJednostkiRejestrowej",
            "sum": 6350,
            "avg": 77.4390243902439,
            "min": 1,
            "max": 213
        },
        {
            "id": "KartaMapy"
        },
        {
            "id": "DodatekKartyMapy"
        },
        {
            "id": "Numer",
            "min": "11/4",
            "max": "80"
        },
        {
            "id": "PolePowierzchni",
            "sum": 166768,
            "avg": 2033.7560975609756,
            "min": 12,
            "max": 13071
        },
        {
            "id": "DataUplywuWladania"
        },
        {
            "id": "GUSIdentyfikatorRejonuStatystycznego"
        },
        {
            "id": "NumerObwoduSpisowegoGUS"
        },
        {
            "id": "NumerRejestruZabytkow"
        },
        {
            "id": "DataWyceny"
        },
        {
            "id": "Wartosc"
        },
        {
            "id": "DokladnoscPowierzchni",
            "min": "0.0001ha",
            "max": "0.0001ha"
        },
        {
            "id": "DataUtworzenia",
            "min": "1993-12-07",
            "max": "2008-05-12"
        },
        {
            "id": "DataWeryfikacji",
            "min": "1993-12-07",
            "max": "2012-05-29"
        },
        {
            "id": "SW_GW"
        },
        {
            "id": "SW_GZ"
        },
        {
            "id": "SW_IS_GW"
        },
        {
            "id": "SW_IS_TZ",
            "sum": 31,
            "avg": 1,
            "min": 1,
            "max": 1
        },
        {
            "id": "SW_IS_UD"
        },
        {
            "id": "SW_IS_UM"
        },
        {
            "id": "SW_IS_UW",
            "sum": 26,
            "avg": 1,
            "min": 1,
            "max": 1
        },
        {
            "id": "SW_IS_UZ",
            "sum": 2,
            "avg": 1,
            "min": 1,
            "max": 1
        },
        {
            "id": "SW_IS_WL",
            "sum": 82,
            "avg": 1,
            "min": 1,
            "max": 1
        },
        {
            "id": "SW_IS_WP"
        },
        {
            "id": "SW_KOD",
            "min": "WLg",
            "max": "WLs,UWrf"
        },
        {
            "id": "SW_KOD_OPIS",
            "min": "Własność: Gmina",
            "max": "Własność: Skarb Państwa; Użytkowanie wieczyste: Osoba prawna, Osoba fizyczna"
        },
        {
            "id": "SW_TZ",
            "min": "r",
            "max": "r"
        },
        {
            "id": "SW_UD"
        },
        {
            "id": "SW_UM"
        },
        {
            "id": "SW_UW",
            "min": "f",
            "max": "rf"
        },
        {
            "id": "SW_UZ",
            "min": "r",
            "max": "r"
        },
        {
            "id": "SW_WL",
            "min": "g",
            "max": "s"
        },
        {
            "id": "SW_WP"
        }
    ]
}
```

Przykład 'błędnej' odpowiedzi (tzn. z komunikatem o błędzie)

+ `success [boolean]` = false - *flaga oznaczająca, że żądanie nie powiodło się*
+ `message [string]` - *informacja na temat tego dlaczego żądanie nie powiodło się*

```json
{
    "success": false,
    "message": "Wykonania polecenia podsumowania nie powiodło się!"
}
```
