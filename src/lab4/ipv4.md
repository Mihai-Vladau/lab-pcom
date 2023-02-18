## IPv4

```
+----+---------------+---------------+---------------+---------------+ 
|Word|       1       |       2       |       3       |       4       |
+----+---------------+---------------+---------------+---------------+
|Byte|0|1|2|3|4|5|6|7|8|9|0|1|2|3|4|5|6|7|8|9|0|1|2|3|4|5|6|7|8|9|0|1|
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   0|Version|  IHL  |Type of Service|          Total Length         |
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   4|         Identification        |Flags|      Fragment Offset    |
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   8|  Time to Live |    Protocol   |         Header Checksum       |
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  12|                       Source Address                          |
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  16|                    Destination Address                        |
+----+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

In cadrul laboratorului puteti folosi urmatoarea structura pentru un pachet
IPv4. De notat faptul ca astazi nu vom atinge decat campurile `Time to Live`,
`checksum` si `adresa IP destinatie`.

``` C
struct iphdr {
    __u8    version:4,// don't care
        ihl:4;        // don't care
    __u8    tos;      // don't care
    __u16   tot_len;  // don't care
    __u16   id;       // don't care
    __u16   frag_off; // don't care
    __u8    ttl;      // Time to Live -> to avoid loops, we will decrement
    __u8    protocol; // don't care
    __u16   check;    // checksum     -> Since we modify TTL,
    // we need to recompute the checksum
    __u32   saddr;    // don't care
    __u32   daddr;    // the destination of the packet
};
```

Pentru a calcula suma de control a unui pachet IP vom utiliza functia
de checksum.

``` C
/* Computes the checksum of a buffer, we will pass a pointer
 * to a msg structure. In this structure we will set the
 * checksum to 0 when calculating it via ip_checksum
 */
uint16_t ip_checksum(void *ip_hdr, sizeof(struct iphdr));
```

---
**Note**

`struct iphdr` este specific linux (aflat in `<linux/ip.h>`).

---