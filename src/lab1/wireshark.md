# Monitorizarea traficului


## Wireshark
Wireshark este o aplicatie folosita pentru analiza traficului de retea de pe un
un dispozitiv. Acesta se gaseste in majoritatea repository-urilor si poate fi
instalat astfe:

```Bash
sudo apt install wireshark
```

Pe Linux intalnim conceptul de **network interface**. De exemplu `eth0` este
interfata pentru Ethernet (cablu), iar `wlp0s20f3` este de wireless. Pentru a
putea intercepta traficul pe o astfel de interfata trebuie sa avem root.

```Bash
sudo wireshark
```

Wireshark are o interfata simpla, pe fereastra ce se deschide vor aparea
interfetele disponibile. Pe calculator pe care a fost facut screenshot-ul,
apar mai multe interfete precum `wlp0s20f3`, `vmnet`, etc.

![](images/wireshark1.png)


Pentru a incepe capturarea traficului de pe o interfata, trebuie sa selectam
interfata, si dupa sa dam click pe butonul `Capture` din stanga sus.

Pachetele care sunt capturate apar in prima fereastra. Aici putem vedea
diferite informatii, precum adresa sursa, protocolul, timpul. Daca dam click pe
un pachet, in fereastra de la mijloc vor aparea toate informatiile despre
acesta. In cazul de fata, vedem un pachet ce este compus din trei protocoale:
**Ethernet, Internet Protocol 4 (IPv4) si Transmission Control Protocol (TCP)**. In fereastra
am extins doar continutul TCP al pachetului. Fereastra de jos indica continutul
pachetului sub forma de bytes.

![](images/wireshark2.png)

**Bara de filtrare**. Wireshark permite filtrarea pachetelor, in bara unde apare
`Apply a display filter` putem adauga filtre precum

```
// Doar pachete ce au adresa IP sursa sau destinatia 192.0.2.1
ip.addr == 192.0.2.1
// Doar pachete tcp sau udp ce folosesc portul 80
// In laboratorul 6 vom discuta despre porturi
tcp.port == 80 || udp.port == 80
```
