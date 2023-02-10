# Exerciții

-----

1.  **(3p)** Vrem să ne pregătim pentru a trimite date in format binar
    peste un mediu de transmisie. În fișierul de
    [aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/raw/master/lab1/ex3.txt)
    avem un array de structuri de tipul `Packet` in format binar.
    Realizați un program în C/C++ care să citească array-ul cu elemente
    de tip `Packet` din acest fișier și să afișeze conținutul din
    payload al fiecărei intrări. Acest proces se numeste **serializare** si il vom intalni atunci cand vom serializa datele pentru a fi trimise.
    ```C
    	struct Packet {
                char payload[100];
                int sum;
                int size;
        };
    ```
2.  **(1p)** Asemănător cu ce am făcut mai sus, vom folosi `telnet`
    pentru a ne conecta la următorul server TCP:
    `towel.blinkenlights.nl`. Acest server trimite un șir de biți către
    noi, iar telnet îl afișează pe ecran (`stdout`). Mai multe astfel de
    exemple le găsiți
    [aici](https://store.chipkin.com/articles/telnet-list-of-telnet-servers)
3.  **(2p)** Monitorizati folosind `Wireshark` traficul generat de catre telnet.
4.  **(2p)** Monitorizati folosind `tcpdump` traficul generat de catre telnet.
4.  **(2p)** Pentru a ne obișnui cu programarea low level, scrieți un
    utilitar similar cu `cat` în C/C++. Acesta trebuie să afișeze
    conținutul unui fișier, linie cu linie la `stdout`.
