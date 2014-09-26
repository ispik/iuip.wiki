## Usługa narzędzia wyborczego
### Założenia

Narzędzie wyborcze pozwala na wyszukiwanie komisji wyborczej po adresie zameldowania i/lub po numerze PESEL. Może działać zarówno z poziomu mapy jak i z wywołania zewnętrznego.
Sposób działania narzędzia od strony klienta jest dwuetapowy, najpierw należy odpytać o konfigurację w kolejnym kroku wywołać wyszukiwanie

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/elect/searchConfig.json`*

## Opis konfiguracji interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parametrami:

+ `profileId` - [string] identyfikator profilu dla którego skonfigurowano narzędzie


Przykładowe żądanie:
[.../rest/service/elect/searchConfig.json?profileId=66045](http://msip.kalisz.pl/app-gpt-configurator/rest/service/elect/searchConfig.json?profileId=66045)

### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success [boolean]`= true - flaga oznaczająca, że żądanie powiodło się
+ `data` - konfiguracja wyszukiwarek wyborczych
+ `message` - ewentualna przyczyna błędu

Element `data` powinien zawierać następujące elementy:

+ `id` - identyfikator wyszukiwarki
+ `layerId` - [int] identyfikator warstwy po której będą wyszukiwane komisje
+ `description`- opis wyszukiwarki wprowadzony w konfiguratorze przez administratora
+ `attributes`- tablica zawierająca informacje o atrybutach wybranych do wyszukiwarki 

Element `attributes` powinien zawierać następujące elementy:

+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `nativeIsdpId` - identyfikator tekstowy atrybutu z warstwy prezentowany użytkownikowi [string]
+ `type` - typ bazodanowy atrybutu [string]
+ `description` - opis pola wprowadzony w konfiguracji atrybutu

Przykład poprawnej odpowiedzi:


```json
{
    "success": true,
    "message": "OK",
    "data": [
        {
            "id": 1,
            "layerId": 65514,
            "description": "wpisz swój adres zameldowania",
            "attributes": [
                {
                    "id": 65514,
                    "attributeId": "GMINA",
                    "nativeIsdpId": "Gmina",
                    "type": "STRING",
                    "description": "Wybierz gminę"
                },
                {
                    "id": 65534,
                    "attributeId": "MIEJSC",
                    "nativeIsdpId": "Miejscowość",
                    "type": "STRING",
                    "description": "Wybierz miejscowość"
                },
                {
                    "id": 65512,
                    "attributeId": "ULICA",
                    "nativeIsdpId": "Ulica",
                    "type": "STRING",
                    "description": "Wybierz ulicę"
                },
                {
                    "id": 65598,
                    "attributeId": "NR_BUD",
                    "nativeIsdpId": "Numer porządkowy",
                    "type": "STRING",
                    "description": "Wybierz numer budynku"
                }
            ]
        }
    ]
}	   
```	   



## Opis żądania wyszukiwania komisji

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP POST` z następującymi parametrami:

+ `layerId` - [int] identyfikator warstwy po której będą wyszukiwane komisje
+ `attributes` - tablica zawierająca informacje o wartościach atrybutów wprowadzonych w wyszukiwarce
+ `projection` -układ współrzędnych w jakim chcemy uzyskać odpowiedź

Element `attributes` powinien zawierać następujące elementy:

+ `id` - identyfikator numeryczny z konfiguracji
+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `value` - wartość atrybutu który spowoduje zawężenie listy wyników  [string]



Przykładowe żądanie:
[.../rest/service/elect/searchCommision.json?

```json
{
               "layerId": 65514,
               "projection": "EPSG:2177",
		"attributes":
			[
			   {
				   "id": 65514,
				   "attributeId": "GMINA",
				   "value": "Sosonowiec"
			   },
			   {
				   "id": 65534,
				   "attributeId": "MIEJSC",
				   "value": "Sosonowiec"
			   },
			   {
				   "id": 65512,
				   "attributeId": "ULICA",
				   "value": "Mickiewicza"
			   },
			   {
				   "id": 65598,
				   "attributeId": "NR_BUD",
				   "value": "1"
			   }
			]		
	}
```


### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane informacje o komisji wyborczej zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success [boolean]`= true - flaga oznaczająca, że żądanie powiodło się
+ `layerId` - tablica zawierająca informacje o wartościach atrybutów do wyszukiwania 
+ `count` - liczba wyników spełniających kryteria 
+ `scale` - skala jak ma być po zbliżeniu do komisji
+ `data` - tablica zawierająca informacje o obiektach komisji wyborczej spełniającej kryteria
+ `message` - ewentualna przyczyna błędu

Element `data` powinien zawierać następujące elementy:

+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `value` - identyfikator tekstowy atrybutu z warstwy [string]
+ `value` - wartość atrybutu który spowoduje zawężenie listy wyników  [string]


Przykład poprawnej odpowiedzi:


```json
{
       "success": true,
       "layerId": "12345",
       "count": 1,
       "scale": 1000,
       "message": "OK",
       "projection": "EPSG:2177",
       "data": [
        {
              "fid":"urn:uuid:f8e4765e-f669-4f57-e040-a8c03704355b",
              "centroid": {
                "x": 2011940.512451004,
                "y": 6757638.080365984
            },
              "bounds":
          {
                "minx": 6567499.44785041,
                "miny": 5582315.04758488,
                "maxx": 6567499.44785041,
                "maxy": 5582315.04758488
            }, 
          "attributes":
			[
			   {
                             "attributeId": "NR_KOM",
                             "value": 4,
                             "nativeIsdpId": "Komisja",
                             "type": "STRING",
                             "description": "Numer komisji"
                             }
                           ] 
                      }
                   ]
}
```
