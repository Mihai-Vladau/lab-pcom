# Exercitii

1\. Scheletul laboratorului se regaseste
[aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab4).
Comanda de mai jos va creea topologia retelei, va lansa routerul, va
rula testele pentru verificarea conectivitatii si va prezenta un prompt
prin care se poate interactiona cu topologia si hostii.

``` bash
sudo pkill ovs-test
sudo python topo.py
```

Se poate interactiona cu hostii prin intermediul promptului mininet.
Unde se pot rula comenzi precum **ping**, **wget**, **nc** etc.
Comenzile trebuie prefixate cu numele hostului. De exemplu, pentru a
lansa comanda **ping 192.168.3.2** pe **host1** vom folosi **host1 ping
192.168.3.2**. Mai multe detalii gasiti in sectiunea `Testare`.

Pe router va fi rulat programul rezultat in urma rularii comenzii
**make**. In cadrul laboratorului vom lucra in fisierul **router.c**.

---
**Note**

* In cazul in care apar probleme, consultati sectiunea FAQ.
* Routerul este pornit automat la rularea comenzii `python topo.py` si output-ul este afisat in /tmp/debug.txt. In cazul in care vreti sa il porniti manual, astati comanda **router pkill router && ./router &\>/tmp/debug.txt &** in promptul mininet.

---

2.1. Implementati procesul de forward pentru IPv4. Tabela de rutare este
reprezentata printr-un array si poate fi accesata la un index prin
variabila rtable\[i\]. rtable\_size este dimensiunea tabelei. Nu trebuie
implementata parsarea fisierului **rtable.txt**. Structura de date
utilizate pentru o intrare din tabela este **rtable\_entry** din
**skel.h**.

---
**Note**

* Pentru structurile care au legatura cu IPv6 (e.g. proto) vom putea pune orice valoare deoarece nu le folosim la acest exercitiu.

* Structura `struct in_addr` are un singur membru, `s_addr` de tip `unsigned long` (`uint32_t`)

---

2.2. Completati header-ul Ethernet al pachetului receptat. Astfel, in
header-ul Ethernet va trebui completat MAC-ul destinatiei in functie de
adresa destinatiei din header-ul IP. De asemenea, trebuie completat si
campul sursei cu adresa MAC a interfetei pe care urmeaza sa trimiteti
pachetul. Nu trebuie implementata parsarea fisierului `nei_table.txt`.
Structura de date utilizate pentru o intrare din tabela este
**`nei_entry`** din skel.h.

Hostii vor avea urmatoarele adrese alocate:

    Host  IPv4        IPv6 Site-Local IPv6 Link-Local MAC   
    host0 192.168.0.2 fd00::0:2       fe80::0:2       de:ad:be:ef:00:00
    host1 192.168.1.2 fd00::1:2       fe80::1:2       de:ad:be:ef:00:01
    host2 192.168.2.2 fd00::2:2       fe80::2:2       de:ad:be:ef:00:02
    host3 192.168.3.2 fd00::3:2       fe80::3:2       de:ad:be:ef:00:03

---
**Note**

Puteti folosi inet\_pton a parsa adresele IPv4 sau IPv6 in binar. Pentru a parsa MAC-ul in binar puteti folosi functia hwaddr\_aton pusa la dispozitie in **skel.h**.

Functia int `get_interface_mac(int interface, uint8_t *mac)` intoarce adresa MAC a interfetei router-ului.

---

Pentru testare puteti folosi comanda **ping** sau **nc** din terminalele
pentru orice host, generand trafic catre alt host. De exemplu, in
promptul mininet puteti executa:

```bash
host1 ping 192.168.2.2
```

3\. Pentru fiecare pachet IPv4 verificati checksum-ul; daca este gresit,
pachetul va fi distrus.

4\. Pentru fiecare pachet scadeti TTL-ul sau Hop Limit-ul; daca TTL-ul
este pozitiv, recalculati checksum-ul.

5\. Folosind tshark sau wireshark, observati schimbarile care au loc
asupra pachetelor de la sursa la destinatie(TTL, Hop Limit, checksum,
MAC, etc)

6\. Calcule IPv4. Completati tabelul de mai jos pentru diferite retele
IP.

![](images/extra.png)