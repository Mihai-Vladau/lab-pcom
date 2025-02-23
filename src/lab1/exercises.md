# Exerciții

-----

**1\.** Vom folosi `telnet -6 telehack.com` pentru a ne conecta
la un **server TCP**. Telnet este un protocol peste TCP care 
permite unui utilizator să se conecteze și să controleze de la
distanță un terminal virtual.
In prompt o să scriem `starwars` si enter.
Acest server trimite un șir de biți către noi, iar telnet 
îl afișează pe ecran (`stdout`). Dacă totul a mers bine, ar trebui să vedeți
prima scenă din Star Wars în format ASCII.

**2\.** Folosind `Wireshark` vom analiză traficul generat de către comanda
`telnet` de la exercițiul precedent. Identificați un pachet ce conține bucăți
din textul ce apare în terminal.

---
**Note**

In Wireshark o sa vedeti foarte mult trafic. Urmariti sectiunea de filtering din acest [ghid](https://github.com/dvanmosselbeen/TryHackMe_writeups/blob/main/wireshark-101/README.md#basic-filtering) pentru a filtra traficul catre host-ul telehack.com.

În exemplele de filtre pe care le-am văzut până acuma erau utilizate doar
adrese IP (e.g. `ip.addr == 127.0.0.1`). Pentru a afla adresa ip a
`telehack.com` vom folosi `host telehack.com`.

> Daca nu aveti utilitarul host, il puteti instala folosind `apt install dnsutils`

Tip: De la ce vine acel -6 in comanda de telnet?
Tip: ipv6.addr

---

**3\.** Pornind de la laboratorul de [Comunicare Inter-proces (IPC) din cursul de SO](https://cs-pub-ro.github.io/operating-systems/IO/lab10#client-server-udp), vom scrie un server si un client care comunica peste protocolul UDP. Clientul va trimite mesajul `Hello World`, iar server-ul il va afisa la `stdout`. Pentru a observa comunicarea dintre cele două componente, vom folosi Wireshark pentru a captura și analiza pachetul UDP transmis.

> Codul sursă de referință de la SO poate fi găsit [aici](https://github.com/cs-pub-ro/operating-systems/blob/main/chapters/io/ipc/drills/tasks/network-socket/solution/src/udp_socket.c).

**4\.**  Pentru a ne obișnui cu programarea low level, scrieți un utilitar
similar cu `cat` în C/C++. Acesta trebuie să afișeze conținutul unui fișier,
linie cu linie, la `stdout`. Vom folosi API-ul direct peste file
descriptors (e.g. read, open).