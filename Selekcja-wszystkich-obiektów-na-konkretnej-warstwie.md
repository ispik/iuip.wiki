## Selekcja wszystkich obiektów na konkretnej warstwie

### Wywołanie usługi protokołem POST:

*`<adres serwera>/app-gpt-configurator/rest/service/find/selection/logic.json`*

#### Nagłówki 
`Content-type: application/json;charset=utf-8`

#### Treść żądania

```json
{
    "tenant": "ispik",
    "layerId":"5334",
    "projection":"EPSG:2177",
    "options":{
        "preserve":false
    }
}
```

gdzie:

+ `tenant` - *dzierżawca; wartość stała*

+ `layerId` - *identyfikator warstwy w systemie; wartość stała*

+ `projection` - *projekcja w jakiej została ustaniwona selekcja; wartość stała*

+ `options` - *opcje selekcji; wartość stała*


Zaprezentowane wywołanie dokona selekcji wszystkich obiektów z warstwy "layerId":"5334"

### Odpowiedź:

```json
{
    "layers":[
        {
            "layerId":5334,
            "layer":"EG_dzialki",
            "layerName":"Działki - EGIB",
            "count":27996
        }
    ],
    "bbox":[
        "0.0",
        "0.0",
        "6510847.47",
        "5739969.58"
    ]
}
```

gdzie:

+ `layerId` - *identyfikator warstwy w systemie*

+ `layer` - *identyfikator warswty w serwerze mapowym*

+ `layerName` - *nazwa warswty prezentowana dla użytkownika*

+ `count` - *liczba wybranych obiektów*

+ `bbox` - *prostokąt ograniczający wszystkie obiekty w żądanej projekcji*

Należy pobrać z nagłówka cookies wartość **JSESSIONID**, który powinien być dołączany do wszystkich kolejnych żądań.
