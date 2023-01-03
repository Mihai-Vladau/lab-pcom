## IPv4

Header IPv4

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
    |  20|                                                               |
    +----+                                                               +
    | ...|                           Options                             |
    +----+                                               +-+-+-+-+-+-+-+-+
    |  56|                                               |    Padding    |
     +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

In cadrul laboratorului puteti folosi urmatoarea structura pentru un
pachet IPv4. De notat faptul ca astazi nu vom atinge decat campurile
Time to Live si checksum dintr-o datagrama IPv4.

``` C
struct iphdr {
#if defined(__LITTLE_ENDIAN_BITFIELD)
    __u8    ihl:4,
        version:4;
#elif defined (__BIG_ENDIAN_BITFIELD)
    __u8    version:4,
        ihl:4;
#else
#error  "Please fix <asm/byteorder.h>"
#endif
    __u8    tos;
    __u16   tot_len;
    __u16   id;
    __u16   frag_off;
    __u8    ttl;
    __u8    protocol;
    __u16   check;
    __u32   saddr;
    __u32   daddr;
    /*The options start here. */
};
```
---
**Note**

`struct iphdr` este specific linux (aflat in `<linux/ip.h>`).

---