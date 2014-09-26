## Usługa pobierania unikalnych wartości atrybutu zadanej warstwy
### Założenia

Serwis pozwala na pobieranie unikalnych wartości wskazanego atrybutu warstwy. Serwis przydatny we wszelkiego rodzaju wyszukiwarkach danych. 

Zakłada się, że usługa będzie dostępna pod adresem:  
 *`/rest/service/find/attributes/unique.json`*

## Definicja żądania i odpowiedzi
```xml
<?xml version="1.0"?>
<!-- edited with XMLSPY v5 rel. 3 U (http://www.xmlspy.com) by Grzegorz Kes (Instytut Systemow Przestrzennych i Katastralnych SA) -->
<!--*********************************************************************-->
<!-- Copyright (c) Instytut Systemów Przestrzennych i Katastralnych S.A. -->
<!--*********************************************************************-->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified" version="1.0">
    <xs:element name="uniqueValuesRequest">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="layerId" type="xs:integer"/>
                <xs:element name="attributeId" type="xs:string"/>
                <xs:element ref="conditions" minOccurs="0" maxOccurs="unbounded"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
    <xs:element name="uniqueValuesResponse">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="success" type="xs:boolean"/>
                <xs:element name="count" type="xs:int" minOccurs="0"/>
                <xs:element ref="data" minOccurs="0" maxOccurs="unbounded"/>
                <xs:element name="message" type="xs:string" minOccurs="0"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
    <xs:element name="data">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="value" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
    <xs:element name="conditions">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="attributeId" type="xs:string"/>
                <xs:element name="value" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

## Opis interfejsu usługi

### Żądanie

Sposób przekazywania parametrów `HTTP POST'.

W żądaniu przesyłany jest JSON, gdzie:

+ `layerId` - identyfikator warstwy GPT
+ `attributeId` - identyfikator natywny ISDP, z którego należy pobrać unikalne wartości [string]
+ `conditions` - tablica zawierająca warunki zawężające

Element `conditions` powinien zawierać następujące elementy:
+ `attributeId` - identyfikator natywny ISDP warstwy [string]
+ `value` - wartość atrybutu powodująca zawężenie wyyniku. Dopuszcza się znak % na początku bądź/i na końcu wartości. W takim przypadku zostanie wykorzystany operator LIKE. W pozostałych przypadkach użyty zostanie operator porównania =. Ignorowana jest wielkość znaków w obu przypadkach [any]

Przykładowe żądanie:
[.../rest/service/find/attributes/unique.json?
```json
{
    "layerId": 30407,
    "attributeId": "KRG_N",
    "conditions": [
        {
            "attributeId": "MPD_D",
            "value": "DANE branżowe"
        },
        {
            "attributeId": "NSZ",
            "value": "096-211-271"
        },
        {
            "attributeId": "XE",
            "value": 0
        },
        {
            "attributeId": "ULI_N",
            "value": "Ostrowska"
        }
    ]
}
```


### Odpowiedź

W odpowiedzi na żądanie serwis odeśle dane zapisane w formacie `JSON` zawierające
następujące informacje:


+ `success` - flaga oznaczająca czy żądanie powiodło się [boolean]
+ `count` - liczba wartości słownika [int]
+ `data` - tablica zawierająca unikalne wartości
+ `message` - przyczyna błędu

Element `data` powinien zawierać następujące elementy:
+ `value` - *kolejne pozycje słownika*

Przykład poprawnej odpowiedzi:

```json
{
    "success": "true",
    "count": "1",
    "data": {
        "value": "4502/420/84"
    }
}
```

Przykład odpowiedzi z błędem
```json
{
    "success": "false",
    "message": "ISDP-9001: Atrybut \"MPD_Dx\" nie może być wykorzystany w zapytaniu gdyż nie istnieje w źródle danych."
}
```

