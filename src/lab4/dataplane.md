### Implementare data plane router

Implementarea routerului se va face in **router.c**. Datagramele
primite/trimise de router vor avea urmatorul format:

``` C
typedef struct {
    int len;
    char payload[MAX_LEN];
    int interface;
} msg;
```

In scheletul routerului se gasesc doua functii: **get\_packet** care
primeste o datagrama si **send\_packet** care trimite o datagrama pe o
interfata specificata.

``` C
/* Blocking function, blocks if there is no packet to be received.
On success returns 0 and populates m. m must be allocated! */
int get_packet(msg *m);
int send_packet(int interface, msg *m);
```

Pentru a calcula suma de control a unui pachet IP puteti utiliza
urmatoarea functie pusa la dispozitie in schelet. Aceasta functie este
similara cu cea de data trecuta.

``` C
/* Computes the checksum of a buffer, we will pass a pointer
 * to a msg structure. In this structure we will set the
 * checksum to 0 when calculating it via ip_checksum
 */
uint16_t ip_checksum(void* vdata, size_t length);
```

Routerul trebuie sa implementeze algoritmul de **longest prefix match**.
Etapele algoritmului sunt urmatoarele:

  - Routerul cauta in tabela de rutare intrarile care fac match pe
    adresa destinatie a pachetului IPv4 sau IPv6 primit.
  - Dintre toate rutele pe care s-a facut match in etapa anterioara,
    este aleasa ruta cea mai specifica (adica ruta cu prefixul cel mai
    lung). Daca doua rute au aceeasi specificitate, se va folosi ruta cu
    cel mai mic metric.

![](images/lpm.png)

Procesul complet de forwarding este urmatorul:

1.  Routerul primeste un pachet apeland functia get\_packet.
2.  Routerul face LPM pentru a gasi urmatorul hop.
3.  In cazul in care nici o intrare din tabela nu face match, ruterul
    arunca datagrama.
4.  Pentru IPv4, este verificat checksum-ul. Daca acesta este incorect,
    pachetul este aruncat.
5.  Routerul decrementeaza campul TTL din header-ul IPv4 sau Hop Limit
    pentru IPv6. In cazul in care TTL sau Hop Limit sunt 0 sau mai mici,
    pachetul este aruncat. Se recalculeaza checksum-ul la acest pas,
    doar pentru IPv4
6.  Routerul face update la adresa MAC sursa a pachetului in adresa
    proprie inainte de a il trimite la urmatorul HOP si adresa MAC
    destinatie a urmatorului HOP.
7.  Routerul foloseste functia `send_packet` pentru a trimite pachetul la
    next hop.
