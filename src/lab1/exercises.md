# Exerciții

-----

1.  **(2p)** Am văzut faptul că in modelul de referință TCP/IP putem
    partiționă comunicarea în cinci nivele. Încadrați următoarele
    operații în unul dintre nivelele discutate. (de ce?):
      - Transmisie bit-to-bit între două dispozitive
      - Criptarea unui mesaj
      - Căutarea rutei optime într-o rețea
      - Adăugarea unui număr de secvență fiecărui pachet
      - Un router într-o rețea
      - Un middlebox într-o rețea care face deep packet inspection(DPI)
        pentru analiza traficului contra malware
2.  **(3p)** Vrem să ne pregătim pentru a trimite date in format binar
    peste un mediu de transmisie. În fișierul de
    [aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/raw/master/lab1/ex3.txt)
    avem un array de structuri de tipul `Packet` in format binar.
    Realizați un program în C/C++ care să citească array-ul cu elemente
    de tip `Packet` din acest fișier și să afișeze conținutul din
    payload al fiecărei intrări.`  struct Packet {
                        char payload[100];
                        int sum;
                        int size;
                };  `
3.  **(2p)** Asemănător cu ce am făcut mai sus, vom folosi `telnet`
    pentru a ne conecta la următorul server TCP:
    `towel.blinkenlights.nl`. Acest server trimite un șir de biți către
    noi, iar telnet îl afișează pe ecran (`stdout`). Mai multe astfel de
    exemple le găsiți
    [aici](https://store.chipkin.com/articles/telnet-list-of-telnet-servers)
4.  **(3p)** Pentru a ne obișnui cu programarea low level, scrieți un
    utilitar similar cu `cat` în C/C++. Acesta trebuie să afișeze
    conținutul unui fișier, linie cu linie la `stdout`.