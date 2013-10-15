## Usługa pobierania informacji o dostępnych warstwach
### Opis

Dodawanie warstw do mapy z punktu widzenia oprogramowania realizowane będzie w dwóch etapach:
I etap - użytkownik wskazuje warstwy, które chce dodać z puli dostępnych warstw 
         dla zadanego użytkownika

II etap - aby możliwym było dodanie wskazanych warstw do mapy należy pobrać ich szczegółowe 
          informacje

Zakłada się, że usługa pobrania dostępnych warstw będzie dostępna pod adresem:  
 *`/rest/service/layerList.json`*

Natomiast usługa pobrania szczegółowych informacji warstw będzie dostępna pod adresem
 *`/rest/service/layerDetails.json`*

### Żądanie - lista dostępnych warstw

Pobieranie listy warstw realizowane będzie za pomocą wysłania żądania `HTTP GET` z następującymi parametrami:

+ `profile [long]` - *profile (wymagane)*

Przykładowe żądanie:  
[.../rest/.../layerList.json](http://localhost:8080/app-gpt-configurator/rest/service/layerList.json?profile=168)

### Odpowiedź - lista dostępnych warstw

W odpowiedzi na żądanie usługa odeśle dane zapisane w formacie `JSON` zawierające 
następujące informacje:

+ `success [boolean]`= true - *flaga oznaczająca, że żądanie powiodło się*
+ `data` - *tablica zawierająca informację o warstwach*

Element `data` powinien zawierać następujące informacje:

+ `id [long]` - *identyfikator warstwy*  	
+ `name [string]` - *nazwa warstwy*  
+ `category [string]` - *kategoria w której dana warstwa się znalazła*

Przykład poprawnej odpowiedzi:  

```json
{
    "success": true,
    "data": [
        {
            "id": 12121,
            "name": "Działki - EGiB",
            "category": "EGiB"
        },
        {
            "id": 121,
            "name": "Punkty adresowe",
            "category": "Adresówka"
        },
        {
            "id": 121556,
            "name": "Krecie kopce",
            "category": "Rzeźba"
        }
    ]
}
```

Przykład 'błędnej' odpowiedzi (tzn. z komunikatem o błędzie)

+ `success [boolean]` = true - *flaga oznaczająca, że żądanie nie powiodło się*
+ `message [string]` - *informacja na temat tego dlaczego żądanie nie powiodło się*

```json
{
    "success": false,
    "message": "Coś się popsuło!"
}
```


### Żądanie - szczegółowe informacje dot. wybranych warstwy

Pobieranie listy warstw realizowane będzie za pomocą wysłania żądania `HTTP POST` z następującymi parametrami:

+ `profile [long]` - *profile (wymagane)*
+ `projection [string]` - *projekcja (wymagane)*
+ `layers [long]` - *tablica identyfikatorów warstw (wymagane)*

Przykładowe żądanie:  
[.../rest/.../layerDetails.json](http://localhost:8080/app-gpt-configurator/rest/service/layerDetails.json)

BODY żądania:

```json
{
	"tenant": "ispik",
	"profile": 1117,
	"projection": "EPSG:2177",
	"layers": [
		12121,
		121,
		121556	
	]
}
```

### Odpowiedź - szczegółowe informacje dot. wybranych warstwy

Tutaj w odpowiedzi chciałbym dostać, nie wiem jak to opisać kawał initJSONA:

```json
{
    "success":true,
    "results":[
        {
            "id": "11390",
            "type": "ISDPWMS",
            "name": "Galerie",
            "datasource": "ISDP",
            "category": "Obiekty kultury",
            "url": "http://kalisz.dale.jag.ispik.pl:8080/app-gpt-configurator/rest/service/map",
            "bounds": [
                "6495531.0529",
                "5729151.3212",
                "6511200.0",
                "5741036.141"
            ],
            "minimap": false,
            "parameters": {
                "layers": "obk_kul_gal",
                "format": "image/png",
                "version": "1.1.1",
                "label": true,
                "transparent": true
            },
            "options": {
                "visibility": true,
                "editable": true,
                "type": "feature",
                "opacity": 0,
                "tileWidth": 256,
                "tileHeight": 256,
                "minScale": 0,
                "maxScale": 0,
                "labelMinScale": 0,
                "labelMaxScale": 0,
                "showLegend": false
            },
            "icons": [
                {
                    "icon": "normalne",
                    "cls": "http://kalisz.dale.jag.ispik.pl:8080/app-gpt-configurator/rest/service/layerLegendIcon/icon?cacheFile=11390:0"
                },
                {
                    "icon": "wybrane",
                    "cls": "http://kalisz.dale.jag.ispik.pl:8080/app-gpt-configurator/rest/service/layerLegendIcon/icon?cacheFile=11390:1"
                }
            ]
        },
        ...
    ]
}
```
