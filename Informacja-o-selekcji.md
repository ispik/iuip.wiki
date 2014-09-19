## Usługa informacji o selekcji

### Założenia

Usługa informacji o selekcji zwraca informację o warstwach oraz obiektach, na których ustanowiona jest selekcja.

Usługa będzie dostępna po adresem:  
*`/rest/service/find/selection/selectionInfo.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parameterami:

+ `layers` - [string] lista identyfikatorów warstw (serverId) rozdzielonych znakiem ','
+ `empty` - [boolean] flaga wskazująca czy odpowiedź powinna zawierać również informacje o warstwach, które nie zawierają obiektów z ustanowioną selekcją (domyślnie `false`)

Obydwa parametry są opcjonalne.

Brak parametru `layers` lub jego pusta wartość oznacza, że w odpowiedzi powinny znaleść się informacje o wszystkich warstwach, do których użytkownik ma uprawnienia.

Brak parametru `empty` (a właściwie domyślna wartość `false`) oznacza, że w odpowiedzi mają znaleźć się tylko te warstwy z listy warstw wskazanych przez parametr `layers`, które zawierają co najmniej jeden obiekt z ustanowioną selekcją.

Przykładowe żądanie:
[.../rest/service/selection/selectionInfo.json?`layers`=2134,3321,1171&`empty`=true](http://kalisz-dale.ispik.pl:8080/gpt4/rest/service/selection/selectionInfo.json?layers=2134,3321,1171&empty=true)

### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success`= "true" - *flaga oznaczająca, że żądanie powiodło się [boolean]*
+ `results` - *tablica zawierająca informacje o obiektach z ustanowioną selekcją z podziałem na poszczególne warstwy*

Element `results` może zostac pominięty, jeśli wszystkie wskazane warstwy nie zawierają żadnych obiektów z ustanowioną selekcją, a parametr `empty` ma wartość `true`, w przeciwnym wypadku powienien zawierać następujące elementy:

+ `layerId` - *identyfikator warstwy (serverId) [long]*
+ `layer` - *identyfikator warstwy w konfiguratorze [string]*
+ `layerName` - *nazwa warstwy [string]*
+ `count` - *ilość obiektów z ustanowioną selekcją na warstwie [int]*
+ `bbox` - *współrzędne obszaru zawierającego obiekty z ustanowioną selekcją na warstwie*
+ `fids` - *tablica identyfikatorów obiektów (fid) z ustanowioną selekcją na warstwie*

Parametr `bbox` zawiera współrzędne w układzie współrzędnym, w którym wykonana była selekcja, w następującej kolejności [top, left, bottom, right].

Przykład poprawnej odpowiedzi:

```json
{
    "success": true,
    "results": [
        {
            "layerId": "2134",
            "layer": "obk_kul_gal",
            "layerName": "Galerie",
            "bbox": [6504627.746020733, 5734789.643118557, 6506459.321550822, 5736373.646460531],
            "count": 2,
            "fids": [urn:uuid:f9787202-eaed-4773-9682-1f49027363be, urn:uuid:e27e97b7-934d-49b3-9fba-a2253b459d66]
        }
    ]
}
```

Przykład poprawnej odpowiedzi zawierjącej warstwy bez ustanowionej selekcji (parametr `empty`=true:

```json
{
    "success": true,
    "results": [
        // warstwa nie zawierająca obiektów z ustanowioną selekcją
        {
            "layerId": "3321",
            "layer": "obk_zabytki",
            "layerName": "Zabytki",
            "count": 0,
        },
        // warstwa zawierająca obiekty z ustanowioną selekcją
        {
            "layerId": "2134",
            "layer": "obk_kul_gal",
            "layerName": "Galerie",
            "bbox": [6504627.746020733, 5734789.643118557, 6506459.321550822, 5736373.646460531],
            "count": 2,
            "fids": [urn:uuid:f9787202-eaed-4773-9682-1f49027363be, urn:uuid:e27e97b7-934d-49b3-9fba-a2253b459d66]
     	  }
     }
    ]
}
```

Przykład 'błędnej' odpowiedzi (tzn. z komunikatem o błędzie)

+ `error` = true - *flaga oznaczająca, że żądanie nie powiodło się [boolean]*
+ `message` - *informacja na temat tego dlaczego żądanie nie powiodło się [string]*

```json
{
    "error": "true",
    "message": "Błąd pobrania informacji o selekcji"
}
```


