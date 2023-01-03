## Ethernet

Header Ethernet

    +-----------------+------------+-------------+
    |     Bytes 0-5   | Bytes 6-11 | Bytes 12-13 |
    +------------------------------+-------------+
    | Destination MAC | Source MAC |  EtherType  |
    +-----------------+------------+-------------+

In cadrul laboratorului puteti folosi urmatoarea structura pentru un
pachet Ethernet. Pentru campul EtherType ne intereseaza valoruile
`ETHERTYPE_IP` (0x0800) si `ETHERTYPE_IPV6` (0x86DD).


``` C
struct  ether_header {
    u_char  ether_dhost[6];
    u_char  ether_shost[6];
    u_short ether_type;
};
```
