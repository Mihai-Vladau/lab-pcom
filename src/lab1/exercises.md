# Exerciții

-----

1.  **(3p)** Vrem să ne pregătim pentru a trimite date in format binar
    peste un mediu de transmisie. În fișierul de
    [aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/raw/master/lab1/ex3.txt)
    avem un array de structuri de tipul `Packet` in format binar.  Realizați un
    program în C/C++ care să citească array-ul cu elemente de tip `Packet` din
    acest fișier și să afișeze conținutul din payload al fiecărei intrări.
    Procesul prin care acest fisier a fost creat se numeste **serializare** si
    il vom intalni atunci cand vom serializa datele pentru a fi trimise spre retea.

    ```C
    struct Packet {
            char payload[100];
            int sum;
            int size;
    };
    ```
2.  **(1p)** Vom folosi `telnet -4 towel.blinkenlights.nl` pentru a ne conecta
la un **server TCP**. Acest server trimite un șir de biți către noi, iar telnet
îl afișează pe ecran (`stdout`). Daca totul a mers bine, ar trebui sa vedeti
prima scena din Star Wars in format ASCII.

3.  **(3p)** Folosind `Wireshark` vom analiza traficul generat de catre comanda
`telnet` de la exercitiul precedent. Identificati un pachet ce contine bucati
din textul ce apare in terminal.

    ---
    **Note**

    In exemplele de filtre pe care le-am vazut pana acuma erau utilizate doar
    adrese IP (e.g. `ip.addr == 127.0.0.1`).  Pentru a afla adresa ip a
    `towel.blinkenlights.nl` vom folosi `host towel.blinkenlights.nl`.

    ---

4.  **(1p)** Realizati aceasi analiza ca si in exercitiul precedent, dar de data
aceasta folosind `tcpdump`.

5.  **(2p)** Pentru a ne obișnui cu programarea low level, scrieți un utilitar
similar cu `cat` în C/C++. Acesta trebuie să afișeze conținutul unui fișier,
linie cu linie la `stdout`.
