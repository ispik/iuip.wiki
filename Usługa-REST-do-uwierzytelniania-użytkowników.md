1.1 Wstęp
Usługa ta umożliwia:
* zalogowanie użytkownika (anonimowego lub nazwanego)
* sprawdzienie czy posiadany token uwierzytelniający jest jeszcze ważny
* wylogowanie użytkownika

Pliki XSD oraz wygenerowane na ich podstawie klasy znajdują się w artefakcie <tt>pl.ispik.iuip.api:login-rest-api</tt>

1.1 Zalogowanie
<table>
  <tbody>
    <tr>
      <td>endpoint</td>
      <td>/management/rest/login</td>
    </tr>
    <tr>
      <td>method</td>
      <td>PUT</tt>
    </tr>
    <tr>
      <td>request content type</td>
      <td>application/xml</tt>
    </tr>
    <tr>
       <td>request body</td>
       <td>dokument zgodny ze schematem [http://iuip.ispik.pl/rest/login/login/1.0.0>http://git.dev.ispik.pl/r/gitweb?p=iuip-api.git;a=blob_plain;f=modules/iuip-api-rest/src/main/resources/pl/ispik/iuip/rest/login/schemas/login/login.xsd;hb=HEAD]
          <br>element \<request\></td>
    </tr>
    <tr>
      <td>response conent type</td>
      <td>application/xml</tt>
    </tr>
    <tr>
       <td>response body</td>
       <td>dokument zgodny ze schematem [http://iuip.ispik.pl/rest/login/login/1.0.0>http://git.dev.ispik.pl/r/gitweb?p=iuip-api.git;a=blob_plain;f=modules/iuip-api-rest/src/main/resources/pl/ispik/iuip/rest/login/schemas/login/login.xsd;hb=HEAD]
          <br>element \<response\></td>
    </tr>
  </tbody>
</table>

1.1.1.1 Przykład żądania logowania anonimowego do dzierżawcy ispik:
{code:xml}
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns="http://iuip.ispik.pl/rest/login/login/1.0.0">
	<tenant>ispik</tenant>
	<anonymous/>
</request>
{code}

1.1.1.1 Przykład żądania logowania użytkownika test do dzierżawcy ispik:
{code:xml}
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns="http://iuip.ispik.pl/rest/login/login/1.0.0">
	<tenant>ispik</tenant>
	<login>test</login>
        <password>tajne</password>
</request>
{code}

1.1.1.1 Odpowiedź dla poprawnego logowania
W przypadku prawidłowego logowania w odpowiedzi zostanie zwrócony token, który należy przekazywać w kolejnych żądaniach jako wartość ciasteczka SSO. Aby w aplikacji nie zaszywać nazwy ciasteczka, najlepiej pobrać ją z atrybutu cookieName (dzięki temu jeśli w przyszłości ulegnie ona zmianie, aplikacja będzie działała dalej).

{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/login/1.0.0">
    <token cookieName="ROAST_XCTX">F80C478C635A4B1084115547643648D7</token>
</response>
{code}

1.1.1.1 Odpowiedź dla poprawnego logowania z dodatkowym komunikatem
W pewnych przypadkach, nawet w przypadku prawidłowego logownia zostanie zwrócony dodatkowy komunikat (który może np. informować użytkownika o tym, że hasło wkrótce wygaśnie lub pozostało mu już tylko kilka prób logowania). Dobrze jest w takim przypadku użytkownikowi taki komunikat zaprezentować.

{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/login/1.0.0">
    <token cookieName="ROAST_XCTX">F80C478C635A4B1084115547643648D7</token>
    <message>Twoje hasło wkrótce wygaśnie. Zaleca się jego zmianę.</message>
</response>
{code}

1.1.1.1 Odpowiedź dla niepoprawnego logowania
W przypadku nieprawidłowego logowania zwracany jest jedynie komunikat informujący o przyczynie niepowodzenia.

{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/login/1.0.0">
    <message>Niepoprawna nazwa użytkownika lub hasło.</message>
</response>
{code}




1.1 Sprawdzenie ważności tokena
<table>
  <tbody>
    <tr>
      <td>endpoint</td>
      <td>/management/rest/login</td>
    </tr>
    <tr>
      <td>method</td>
      <td>GET</tt>
    </tr>
    <tr>
      <td>request conent type</td>
      <td>\*/\*</tt>
    </tr>
    <tr>
       <td>request body</td>
       <td>empty</td>
    </tr>
    <tr>
      <td>response conent type</td>
      <td>application/xml</tt>
    </tr>
    <tr>
       <td>response body</td>
       <td>dokument zgodny ze schematem [http://iuip.ispik.pl/rest/login/ping/1.0.0>http://git.dev.ispik.pl/r/gitweb?p=iuip-api.git;a=blob_plain;f=modules/iuip-api-rest/src/main/resources/pl/ispik/iuip/rest/login/schemas/ping/ping.xsd;hb=HEAD]
          <br>element \<response\></td>
    </tr>
  </tbody>
</table>

<b>Należy ustawić ciasteczko zawierające token zwrócony w odpowiedzi na żądanie logowania</b>

1.1.1.1 Odpowiedź dla ważnego tokena
W przypadku gdy token jest ciągle ważny, jest on zwracany w odpowiedzi.

{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/ping/1.0.0">
    <token>F80C478C635A4B1084115547643648D7</token>
</response>
{code}

1.1.1.1 Odpowiedź dla nieważnego tokena
W przypadku gdy token jest niewżny zwracana jest pusta odpowiedź.

{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/ping/1.0.0"/>
{code}



1.1 Wylogowanie
<table>
  <tbody>
    <tr>
      <td>endpoint</td>
      <td>/management/rest/login</td>
    </tr>
    <tr>
      <td>method</td>
      <td>DELETE</tt>
    </tr>
    <tr>
      <td>request conent type</td>
      <td>\*/\*</tt>
    </tr>
    <tr>
       <td>request body</td>
       <td>empty</td>
    </tr>
    <tr>
      <td>response conent type</td>
      <td>application/xml</tt>
    </tr>
    <tr>
       <td>response body</td>
       <td>dokument zgodny ze schematem [http://iuip.ispik.pl/rest/login/logout/1.0.0>http://git.dev.ispik.pl/r/gitweb?p=iuip-api.git;a=blob_plain;f=modules/iuip-api-rest/src/main/resources/pl/ispik/iuip/rest/login/schemas/logout/logout.xsd;hb=HEAD]
          <br>element \<response\></td>
    </tr>
  </tbody>
</table>

<b>Należy ustawić ciasteczko zawierające token zwrócony w odpowiedzi na żądanie logowania</b>

1.1.1.1 Odpowiedź
{code:xml}
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<response xmlns="http://iuip.ispik.pl/rest/login/logout/1.0.0"/>
{code}



