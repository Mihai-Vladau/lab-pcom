# FAQ

- Daca aveti eroarea de mai jos trebuie sa instalati **openvswitch-testcontroller** ` raise Exception( 'Could not find a default OpenFlow controller' )`

- In cazul in care aveti eroarea de mai jos rulati comanda **pkill ovs-test** `Exception: Please shut down the controller which is running on port 6653:`

- Cum pot reprezenta o adresa IP in memorie? `uint32_t`

- Valorile primite pe retea nu coincid cu valorile la care ma asteptam. 

---
**Note**

Atentie la [network order vs host order](https://stackoverflow.com/questions/32205546/confused-with-network-byte-order-and-host-byte-order)

---

* Cum fac trecerea intre network si host byte order?
 
```C
#include <arpa/inet.h>

uint32_t htonl(uint32_t hostlong); 
uint16_t htons(uint16_t hostshort); 
uint32_t ntohl(uint32_t netlong);
uint16_t ntohs(uint16_t netshort)
```

  - Cum extrag header-ul IP dintr-un pachet de tip msg? 
```C
struct iphdr *ip_hdr = (struct iphdr *)(packet.payload + sizeof(struct ether_header));
```

- Cum pot vedea traficul de pe o interfata? ` tcpdump  `

- Cum afisez interfetele unui host? ` ip addr show  `
  
- Ce face daca se trimit multe pachete duplicate? **make distclean** din Linux si **make distclean && make** din cadrul terminalului deschis pentru router.

- Cum folosesc `ip_checksum`?
```C
ip\_checksum(ip\_hdr, sizeof(struct iphdr)); /\* initial header checksum = 0 */
```