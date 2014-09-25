## Usługa narzędzia wyborczego
### Założenia

Narzędzie wyborcze pozwala na wyszukiwanie komisji wyborczej po adresie zameldowania i/lub po numerze PESEL. Może działać zarówno z poziomu mapy jak i z wywołania zewnętrznego.
Sposób działania narzedzia od strony klienta jest dwuetapowy, najpier należy odpytać o konfigurację, póżniej na tej podstawie wywołać wyszukiwanie

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/Elect/searchConfig.json`*

## Opis konfiguracji interfejsu usługi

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

Element `addressElect` powinien zawierać następujące elementy:

+ `layerId` - *identyfikator warstwy adresów z przypisaną komisją w profilu lub w całym GPT *
+ `attributes`- *tablica zawierająca informacje o atrybutach wybranych do wyszukiwarki komisji wyborczej* 

Element `attributes` powinien zawierać następujące elementy:

+ `id` - *identyfikator numeryczny z konfiguracji*
+ `category` - *kategoria atrybutu dopuszczalne wartości to: municipality, cities, street, streetnumber*
+ `attributeId` - *identyfikator tekstowy atrybutu z warstwy [string]*
+ `nativeIsdpId` - *identyfikator tekstowy atrybutu z warstwy prezentowany użytkownikowi [string]*
+ `type` - *typ bazodanowy atrybutu [string]*
+ `description` - *opis pola wprowadzony w konfiguracji atrybutu*

Element `peselElect` powinien zawierać następujące elementy:

+ `layerId` - *identyfikator warstwy z danymi PESEL posiadającymi przypisaną komisję w profilu lub w całym GPT *
+ `attributes`- *tablica zawierająca informacje o atrybutach wybranych do wyszukiwarki komisji wyborczej* 

Element `attributes` powinien zawierać następujące elementy:

+ `id` - *identyfikator numeryczny z konfiguracji*
+ `category` - *kategoria atrybutu dopuszczale wartości to: pesel*
+ `attributeId` - *identyfikator tekstowy atrybutu z warstwy [string]*
+ `nativeIsdpId` - *identyfikator tekstowy atrybutu z warstwy prezentowany użytkownikowi [string]*
+ `type` - *typ bazodanowy atrybutu [string]*
+ `description` - *opis pola wprowadzony w konfiguracji atrybutu*


Przykład poprawnej odpowiedzi:


json```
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



## Opis żadania wyszukiwania komisji

### Żądanie

Realizowane będzie poprzez wysłanie żądania `HTTP POST` z następującymi parametrami:

+ `addressElect` - tablica zawierająca informacje o wartościach atrybutów wprowadzonych w wyszukiwarce komisji wyborczej 
+ `peselElect` - tablica zawierająca informacje o wartościach atrybutów wprowadzonych w wyszukiwarce PESEL

Element `addressElect` powinien zawierać następujące elementy:

+ `layerId` - [int] identyfikator warstwy adresów z przypisaną komisją w profilu lub w całym GPT
+ `attributes`- *tablica zawierająca wartosci o atrybutach wybranych do wyszukiwarki komisji wyborczej* 

Element `attributes` powinien zawierać następujące elementy:

+ `id` - identyfikator numeryczny z konfiguracji
+ `category` - kategoria atrybutu dopuszczalne wartości to: municipality, cities, street, streetnumber
+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `operationCode` - typ bazodanowy atrybutu [string]


Element `peselElect` powinien zawierać następujące elementy:

+ `layerId` - [int] identyfikator warstwy adresów z przypisaną komisją w profilu lub w całym GPT
+ `attributes`- tablica zawierająca wartosci o atrybutach wybranych do wyszukiwarki PESEL 

Element `attributes` powinien zawierać następujące elementy:

+ `id` - identyfikator numeryczny z konfiguracji
+ `category` - kategoria atrybutu dopuszczalne wartości to: municipality, cities, street, streetnumber
+ `attributeId` - identyfikator tekstowy atrybutu z warstwy [string]
+ `operationCode` - typ bazodanowy atrybutu [string]



Przykładowe żądanie:
[.../rest/service/Elect/searchCommision.json?

json```
{
       "addressElect":
           {
               "layerId": 65514,
			   "attributes":
			[
			   {
				   "id": 65514,
				   "category" : "municipality",
				   "attributeId": "GMINA",
				   "operationCode": "like",
				   "operand": "Sosonowiec"
			   },
			   {
				   "id": 65534,
				   "category" : "cities",
				   "attributeId": "MIEJSC",
				   "operationCode": "like",
				   "operand": "Sosonowiec"
			   },
			   {
				   "id": 65512,
				   "category" : "street",
				   "attributeId": "ULICA",
				   "operationCode": "like",
				   "operand": "Mickiewicza"
			   },
			   {
				   "id": 65598,
				   "category" : "streetnumber",
				   "attributeId": "NR_BUD",
				   "operationCode": "like",
				   "operand": "1"
			   }
			]
		},	
		"peselElect":
           {
               "layerId": 65123,
			   "attributes":
			[
			   {
				   "id": 65323,
				   "category" : "pesel",
				   "attributeId": "PESEL",
				   "operationCode": "like",
				   "operand": "12345678911"
			   }
		]
		}		
	}
```


### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane informacje o komisji wyborczej zapisane w formacie `JSON` zawierające
następujące informacje:

+ `success [boolean]`= true - *flaga oznaczająca, że żądanie powiodło się*
+ `commisionElect` - *konfiguracja wyszukiwarki wyborczej po adresach*


Przykład poprawnej odpowiedzi:


```
{
       "success": true,
	   "layerId": "12345",
       "commisionElect":
           {
```
