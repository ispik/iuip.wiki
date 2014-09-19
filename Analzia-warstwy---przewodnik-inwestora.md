Analzia warstwy - przewodnik inwestora - specyfikacjia
================================

## Usługa analizy warstwy
### Założenia

Usługa analizy warstwy zwraca skonfigurowaną warstwę do dalszych analiz łacznie z atrybutami

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/layerAnalize/searchConfig.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parametrami:

+ `layerAnalizeId` - [string] identyfikator konfiguracji warstwy


Przykładowe żądanie:
[.../rest/service/layerAnalize/searchConfig.json?layerAnalizeId=66045](http://msip.kalisz.pl/app-gpt-configurator/rest/service/layerAnalize/searchConfig.json?layerAnalizeId=66045)

### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `description`- *opis nadany analizie warstwy* 
+ `leyerId`- *identyfikator warstwy* 
+ `attributes` - *tablica zawierająca informacje o atrybutach wybranych do analizy warstwy*

Element `attributes` powienien zawierać następujące elementy:

+ `id` - *identyfikator atrybutu [int]*
+ `attributeId` - *identyfikator tekstowy atrybutu [string]*
+ `nativeIsdpId` - *identyfikator źródła danych atrybutu[string]*
+ `type` - *typ atrybutu [int]*
+ `uniqueValue` - *true/false - informacja czy dla atrybutu jest zdefiniowany słownik wartości*

Parametr `uniqueValue` w momecie gdy przybierze postać true należy odpytać się kolejnym żądaniem o wartości słownika.

Przykład poprawnej odpowiedzi:

```json
    {
       "description": "Oferty inwestycyjne",
       "layerId": 65544,
       "attributes":
       [
           {
               "id": 65514,
               "attributeId": "POW_HA_LIC",
               "nativeIsdpId": "Powierzchnia [ha]",
               "type": "DOUBLE",
               "uniqueValue": false
           },
           {
               "id": 65542,
               "attributeId": "S_C",
               "nativeIsdpId": "Sieć ciepłownicza",
               "type": "STRING",
               "uniqueValue": true
           }
       ]
    }

```

### Założenia żądnia o słowniki atrybutów

Usługa żądania o słowniki pzowoala na otzrymanie listy dopuszczalnych wartości dla atrybutu

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/getAttributeDistinct.json`*


### Żądnie o słowniki atrybutu

Atrybuty posiadające zdefiniwoane słowniki "uniqueValue": true należy odpytać o wartosci tych słowników

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parametrami:

+ `layerAttributeId` - [int] identyfikator atrybutu


Przykładowe żądanie:
[.../rest/service/find/getAttributeDistinct.json?layerAttributeId=65541](http://msip.kalisz.pl/app-gpt-configurator/rest/service/find/getAttributeDistinct.json?layerAttributeId=65541)


### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success`= "true" - *flaga oznaczająca, że żądanie powiodło się [boolean]*
+ `diztinctResults` - *tablica zawierająca wartosci słownika*
+ `message": "OK"` - *niewiadomo dlaczego powtórzenie że wszystko jest OK*

Element `diztinctResults` powienien zawierać następujące elementy:
+ `value` - *koeljne pozycje słownika*

Przykład poprawnej odpowiedzi:

```json
    {
       "success": true,
       "diztinctResults":
       [
           {
               "value": "TAK"
           },
           {
               "value": "NIE"
           }
       ],
       "message": "OK"
    }
```


