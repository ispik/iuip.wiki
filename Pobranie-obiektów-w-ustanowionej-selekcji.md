### Żądanie GET

*`<adres serwera>/app-gpt-configurator/rest/service/find/selection/
selectedObjectsPage.json?projection=EPSG:2177&page=1&start=0&limit=150&filter=
[{"property":"layer_id","value":5334}] &sort=[{"property":"MJS_D","direction":"ASC"}]`*
gdzie:

+ `projection` - *projekcja w jakiej mają być zwracana geometria obiektów; wartość stała*

+ `page` - *numer strony; wartość stała*

+ `start` - *przesunięcie liczy obiektów względem startu (offset); wartość stała*

+ `limit` - *liczba zwracanych obiektówna stronę*

+ `sort` - *sortowanie wyników poprzez wskazanie atrybutu i rodzaju sortowania rosnąco lub malejąco ASC i DESC. Isnieje mozliwośc sortowania po dwóch atrybutach*
+ `filter` - *dodatkowe filtrowanie wyników przez wskazanie warstwy id warswty z której nają być pobierane dane oraz definiowanie filtrów na dane*

+ `{"property":"layer_id","value":5334}` - *filtr wskazujący identyfikator numeryczny warstwy z której pobierane mają być obiekty*

+ `{"type":"string","value":"Kalisz","property":"MJS_D"}` - *filtr definiujący jakie warości atrybutu muszą spełniać zwracane obiekty znajdujące się we wcześniej ustanowionej selekcji*


### Odpowiedź:

```json
{
    "success": true,
    "count": 27996,
    "objects": [
        {
            "layerId": 5334,
            "fid": "urn:uuid:c8f328b6-b05e-bcb0-e040-007f010036a6",
            "geometry": "POLYGON ((6505687.99 5733739.24, 6505684.25 5733747.98, 6505677.23 5733745.46, 6505676.41 5733745.05, 6505665.03 5733739.73, 6505664.04 5733739.17, 6505643.94 5733730.92, 6505646.72 5733724.92, 6505649.36 5733726.04, 6505650.74 5733726.64, 6505660.85 5733730.94, 6505667.52 5733730.97, 6505668.59 5733730.97, 6505681.39 5733736.43, 6505687.99 5733739.24))",
            "projection": "EPSG:2177",
            "GUID": "c8f328b6-b05e-bcb0-e040-007f010036a6",
            "Identyfikator": "306101_1.0096.633",
            "Obreb": "096 Zagorzynek",
            "TypJednostkiRejestrowej": "G",
            "NrJednostkiRejestrowej": 351,
            "Numer": "633",
            "PolePowierzchni": 361,
            "DokladnoscPowierzchni": "0.0001ha",
            "DataUtworzenia": "1996-05-06",
            "DataWeryfikacji": "1996-05-07",
            "SW_IS_WL": 1,
            "SW_KOD": "WLf",
            "SW_KOD_OPIS": "Własność: Osoba fizyczna",
            "SW_WL": "f"
        },
    ]
}
```

gdzie:

+ `success` - *informacja czy żądanie poprawnie wykonane*

+ `count` - *liczba wszystkich wybranych obiektów z warstwy*

+ `objects` - *tablica ze szczegółami obiektów*

	+ `layerId` - *identyfikator warstwy w systemie*

	+ `fid` - *unikalny identyfikator obiektu na warstwie*

	+ `geometry` - *geometria obiektu w żądanej projekcji*
	+ `projection` - *projekcja zwracanej geometrii*
	+ `atrybuty` - *nazwa atrybutu i jej wartość*

