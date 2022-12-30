# Networking de mână

# Accesarea unei pagini Web

1\. În orice browser accesați website-ul <http://example.com/>

2\. Vom realiza același lucru de mână:

  - Din CLI rulați `telnet example.com http`. Această comandă deschide o
    conexiune (flux de bytes) către un alt calculator (numit
    example.com) care rulează un serviciu http, protocolul Hyper-Text
    Transfer Protocol folosit de World Wide Web. Dacă totul a mers
    corect, veți vedea următoarele:
  - Scrieți `GET / HTTP/1.1` - Path-ul către resursa pe care vrem să o
    accesăm
  - Scrieți `Host: example.com` - Specifică host-ul, partea după http
  - Scrieți `Connection: close` - Specifică serverului că nu vom mai
    trimite cereri după această.
  - Apăsați enter. Acesta trimite o linie goală ce reprezintă faptul că
    am terminat cu cererea HTTP.
  - Dacă totul a mers bine, veți vedea un răspuns asemănător cu ce ați
    văzut în browser.

# Server simplu

Am văzut că **telnet** poate acționa ca un **client** care se conectează
la un server. Vom vedea acuma cum este să fim un server.

- Într-un terminal vom rula `netcat -v -l -p 9090` pentru a porni un simplu server ce ascultă pe portul 9090
- În alt terminal rulăm `telnet localhost 9090` pentru a ne conecta local, pe calculator, la serverul care rulează pe portul 9090
- Dacă totul a mers bine, vom vedea în al doilea terminal următorul mesaj: `Connection from localhost 53500 received!`
- În oricare dintre ferestre, putem scrie orice, și după ce apăsăm enter, ajunge și în partea cealaltă.