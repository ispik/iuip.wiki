## Usługa pobierania unikalnych wartości atrybutu 
### Założenia

Serwis pozwala na pobieranie unikalnych wartości wskazanego atrybutu. Serwis przydatny we wszelkiego rodzaju wyszukiwarkach danych. 

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/attributes/getValues.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP POST następującymi parametrami:

+ `LeyerId` - identyfikator warstwy w konkretnym profilu lub w całym GPT
+ `attributeIdValues` - , dla którego mają zostać zwrócone wyniki
+ `attributeIdFiltr` - tablica zawierajaca identyfikatory tekstowe atrybutu z warstwy [string], dla których mają byćzawężone wyniki


Element `attributeIdFiltr` powinien zawierać następujące elementy:
+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `operand` - operator do zastosowania przy zapytaniu dozwolone wartości: like
+ `type` - typ bazodanowy atrybutu

Przykładowe żądanie:
[.../rest/service/find/attributes/getValues.json?
```json
{
    "layerId": "301728",
	"attributeIdValues" : "NAZWA",
	"attributeIdFiltr": [
			{
                "attributeId": "NUMER",
                "operationCode": "like",
                "operand": "%Mickie%",
                "type": "string"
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

Element `diztinctResults` powinien zawierać następujące elementy:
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