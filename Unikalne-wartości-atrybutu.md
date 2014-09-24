## Usługa pobierania unikalnych wartości atrybutu 
### Założenia

Serwis pozwala na pobieranie unikalnych wartości wskazanego atrybutu. Serwis przydatny we wszelkiego rodzaju wyszukiwarkach danych. 

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/attributes/getValues.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parametrami:

+ `LeyerId` - identyfikator warstwy w konkretnym profilu lub w całym GPT
+ `attributeIdValues` - identyfikator tekstowy atrybutu z warstwy [string], dla którego mają zostać zwrócone wyniki
+ `attributeIdFiltr` - identyfikator tekstowy atrybutu z warstwy [string], dla którego mają zawężać listę unikalnych wartości dla atrybutu attributeIdValues



Przykładowe żądanie:
[.../rest/service/find/attributes/getValues.json?LeyerId=66045&attributeId=NAZWA](http://msip.kalisz.pl/app-gpt-configurator/rest/service/find/attributes/getValues.json?LeyerId=66045&attributeId=NAZWA)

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