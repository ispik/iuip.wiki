## Usługa narzędzia wyborczego
### Założenia

Narzędzie wyborcze pozwala na wyszukiwanie komisji wyborczej po adresie zameldowania i/lub po numerze PESEL. Może działać zarówno z poziomu mapy jak i z wywołania zewnętrznego 

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/Elect/searchConfig.json`*

## Opis interfejsu usługi

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP GET` z następującymi parametrami:

+ `ProfileId` - [string] identyfikator profilu dla którego skonfigurowano narzędzie


Przykładowe żądanie:
[.../rest/service/Elect/searchConfig.json?profileId=66045](http://msip.kalisz.pl/app-gpt-configurator/rest/service/Elect/searchConfig.json?profileId=66045)

### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success [boolean]`= true - *flaga oznaczająca, że żądanie powiodło się*
+ `addressElect` - *konfiguracja wyszukiwarki wyborczej po adresach*
+ `peselElect` - *konfiguracja wyszukiwarki wyborczej po adresach*

Element `addressElect` powienien zawierać następujące elementy:

+ `layerId` - *identyfikator warswty adresów z przypisaną komisją w porfilu lub w całym GPT *
+ `attributes`- *tablica zawierająca informacje o atrybutach wybranych do wyszukiwarki komisji wyborczej* 

Element `attributes` powienien zawierać następujące elementy:

+ `id` - *identyfikator numeryczny z konfiguracji*
+ `category` - *kategoria atrybutu dopyszczale wartości to: municipality, cities, street, streetnumber*
+ `attributeId` - *identyfikator tekstowy atrybutu z warstwy [string]*
+ `nativeIsdpId` - *identyfikator tekstowy atrybutu z warstwy prezentowany użytkwonikowi [string]*
+ `type` - *typ bazodanowy atrybutu [string]*
+ `description` - *opis pola wprowadzony w konfiguarcji atrybutu*

Element `peselElect` powienien zawierać następujące elementy:

+ `layerId` - *identyfikator warswty z danymi PESEL posiadającymi przypisaną komisję w porfilu lub w całym GPT *
+ `attributes`- *tablica zawierająca informacje o atrybutach wybranych do wyszukiwarki komisji wyborczej* 

Element `attributes` powienien zawierać następujące elementy:

+ `id` - *identyfikator numeryczny z konfiguracji*
+ `category` - *kategoria atrybutu dopyszczale wartości to: pesel*
+ `attributeId` - *identyfikator tekstowy atrybutu z warstwy [string]*
+ `nativeIsdpId` - *identyfikator tekstowy atrybutu z warstwy prezentowany użytkwonikowi [string]*
+ `type` - *typ bazodanowy atrybutu [string]*
+ `description` - *opis pola wprowadzony w konfiguarcji atrybutu*


Przykład poprawnej odpowiedzi:


```
{
       "success": true,
       "addressElect":
           {
               "layerId": 65514,
			   "attributes":
			[
			   {
				   "id": 65514,
				   "category" : "municipality",
				   "attributeId": "GMINA",
				   "nativeIsdpId": "Gmina",
				   "type": "STRING",
				   "description": "Wybierz gminę"
			   },
			   {
				   "id": 65534,
				   "category" : "cities",
				   "attributeId": "MIEJSC",
				   "nativeIsdpId": "Miejscowość",
				   "type": "STRING",
				   "description": "Wybierz miejscowość"
			   },
			   {
				   "id": 65512,
				   "category" : "street",
				   "attributeId": "ULICA",
				   "nativeIsdpId": "Ulica",
				   "type": "STRING",
				   "description": "Wybierz ulicę"
			   },
			   {
				   "id": 65598,
				   "category" : "streetnumber",
				   "attributeId": "NR_BUD",
				   "nativeIsdpId": "Numer porządkowy",
				   "type": "STRING",
				   "description": "Wybierz numer budynku"
			   }
			]
		},	
		   "peselElect":
			   {
				   "layerId": 65514,
				   "attributes":
				[
				   {
					   "id": 65523,
					   "category" : "pesel",
					   "attributeId": "PESEL",
					   "nativeIsdpId": "PESEL",
					   "type": "STRING",
					   "description": "Wpisz swój PESEL"
				   }
				] 
			}	
		
	}	   
```	   


