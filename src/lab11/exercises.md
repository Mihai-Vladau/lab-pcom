#### Exerciții

##### Explorare

Pentru analiză traficului, va recomandăm să folosiți
[wireshark](https://www.wireshark.org/).

1\. Obțineți certificatul de la google.com și identificați următoarele
câmpuri:

  * algoritmul folosit pentru semnarea certificatului\
  * entitatea care a eliberat certificatul\
  * intervalul de timp în care certificatul e valid\
  * cheia publică

2\. Porniți o unealtă de monitorizare a traficului și logați-vă pe o
pagină prin http, apoi prin https (nu este nevoie de un login legitim,
puteți introduce orice în câmpurile de credentiale). Analizați
informația disponibilă în captura de trafic.

Exemplu de pagină http cu formular de login:

  * [http://login.onlineplanservice.com/Login.aspx?ReturnUrl=%2f](http://login.onlineplanservice.com/Login.aspx?ReturnUrl=%2f)

3\. Pentru login prin https, analizați porțiunea de TLS handshake și
identificați următoarele câmpuri:

  * versiunea de TLS folosită\
  * suitele de cifruri (cipher suits) suportate de client\
  * suită aleasă de server

4\. Porniți o unealtă de monitorizare a traficului și obțineți acces la
un shell logandu-va prin telnet, apoi prin SSH; dați niște comenzi de
shell. Analizați informația disponibilă în captura de trafic.

###### Scenarii de atac

Pentru a observa anumite probleme și soluții legate de securitate, vom avea în
vedere următorul scenariu:

- Bob oferă un serviciu de capitalizare a datelor; un client se poate conecta la
  severul său, să îi trimită pe rând șiruri de date și să primească varianta
  capitalizată a inputului.
- Alice vrea să folosească serviciul lui Bob.
- Comunicarea dintre cei doi este intermediată de un router compromis, sub
  controlul unui atacator.

Găsiți în scheletul de laborator o topologie `topo.py` care descrie o topologie
cu un singur router compromis, situat între Alice și Bob.

Rulați `make` și rulați topologia (`sudo python3 topo.py`):

 - rulați `./attacker` în terminalul corespunzător routerului (numit "r")
   (rulați `./attacker 2>/dev/null` pentru a elimina outputul de logging)
 - rulați `make run_server` pe terminalul `bob`.
 - rulați `make run_client` pe terminalul `alice`.
 - din terminalul lui Alice, scrieți mesaje din linia de comandă; acestea vor
   circula către server, prin routerul compromis; serverul le va prelucra și va
   transmite înapoi răspunsul.
 - observați cum atacatorul poate vedea tot ce comunică Alice și Bob

5\. **Comunicare criptată.** Pentru ca atacatorul să nu mai poată vedea ce
comunică Alice și Bob între ei, modificați atât clientul cât și serverul astfel
încât toate datele să fie criptate.
Pentru ca Alice și Bob să aibă aceeași cheie, aceasta va fi generată de Alice și
transmisă în primul mesaj către Bob.

6\. **Interceptare cheie.** La exercițiul anterior am criptat toate mesajele
dintre Alice și Bob; dar cheia de criptare a fost transmisă prin același canal de
comunicare compromis. Modificați codul atacatorului astfel încât să intercepteze
cheia transmisă și apoi să decripteze fiecare mesaj.

7\. **Diffie-Hellmann key-exchange.** Implementați mecanismul Diffie-Hellmann de
schimbare de cheie peste un canal nesecurizat. Astfel Alice și Bob vor ajunge să
aibă aceeași cheie de criptare, fără a fi nevoiți să o transfere explicit peste
canalul compromis.

8\. **Man-in-the-Middle.** Deși atacatorul nu poate determina cheia schimbată cu
DH, el poate altera mesajele din tranzit, încât să transmită valori derivate din
propriul secret. Atfel, el poate să facă două instanțe de DH: una cu Alice și
una cu Bob; în urma cărora va împărți cu fiecare câte un secret.
Astfel, atacatorul poate decripta mesajele de la Alice, le poate citi, și apoi
cripta la loc pentru a i le trimite lui Bob; compromițând astfel comunicarea
dintre cei doi fără a fi detectat.
Modificați atacatorul astfel încât să modifice mesajele în tranzit și să ajungă
să facă DH cu Alice și Bob; apoi folosiți cheile obținute pentru a decripta
mesajele transmise.

Pentrua a prevenit MitM în internet, e nevoie ca valorile publice interschimbate
să fie însoțite de un certificat semnat de o entitate de încredere.
