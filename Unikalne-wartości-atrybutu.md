## Usługa pobierania unikalnych wartości atrybutu 
### Założenia

Serwis pozwala na pobieranie unikalnych wartości wskazanego atrybutu. Serwis przydatny we wszelkiego rodzaju wyszukiwarkach danych. 

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/attributes/unique.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP POST' następującymi parametrami:

+ `leyerId` - identyfikator warstwy w konkretnym profilu lub w całym GPT
+ `attributeId` - , dla którego mają zostać zwrócone wyniki
+ `conditions` - tablica zawierająca identyfikatory tekstowe atrybutu z warstwy [string], dla których mają być zawężone wyniki


Element `conditions` powinien zawierać następujące elementy:
+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `value` - wartość atrybutu który spowoduje zawężenie listy wyników. Jeśli wartość zostanie podana ze znakiem % zostanie użyty operator like jeśli natomiast wartość będzie bez znaku % to użyty zostanie operator =

Przykładowe żądanie:
[.../rest/service/find/attributes/unique.json?
```json
{
    "layerId": "301728",
	"attributeId" : "NAZWA",
	"conditions": [
			{
                "attributeId": "NUMER",
                "value": "%Mickie%"
            }
        ]
    }
```


### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:


+ `success` - flaga oznaczająca, że żądanie powiodło się [boolean]
+ `count` - liczba wartości słownika [int]
+ `values` - tablica zawierająca wartości słownika
+ `message` - ewentualna przyczyna błędu

Element `values` powinien zawierać następujące elementy:
+ `value` - *kolejne pozycje słownika*

Przykład poprawnej odpowiedzi:

```json
    {
       "success": true,
       "count":2
       "values":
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