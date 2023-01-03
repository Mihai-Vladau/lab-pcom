### Sume de control (checksum)

Deseori când transmitem date peste un canal este necesar să știm dacă au
fost recepționate fără eroare. De exemplu, am putea primi un frame
corupt și vrem să știm dacă trebuie sa așteptăm sa fie retransmis. Ca
soluție putem folosi algoritmi de checksum, aceștia primesc ca input un
sir arbitrar de bytes și calculează o suma finită la output.

Ca exemplu vom lua Internet Checksum, algoritm folosit de protocoalele
stivei TCP/IP pentru detectarea erorilor. Acesta descompune un sir de
bytes într-un sir de words de 2 bytes. Si calculează suma negării lor pe
biți. Dacă un sir este de dimensiune impară, ultimul byte este
transformat într-un word prin shiftare la stânga cu 8 biți.

```C
 {
 /* Compute Internet Checksum for "count" bytes
  *         beginning at location "addr".
  */
 uint32_t sum = 0;
 /* 
    Move through the buffer two bytes at the time,
    cast the bytes to a number and add them to the sum
 */
 while( count > 1 )  {
     /*  This is the inner loop */
         sum += * (uint16_t *) addr;
         addr += 2;
         count -= 2;
 }

     /*  Add left-over byte, if any */
 if( count > 0 )
         sum += * (uint8_t *) addr;

     /*  Fold 32-bit sum to 16 bits */
 while (sum>>16)
     sum = (sum & 0xffff) + (sum >> 16);

 checksum = ~sum;
}
```


**Ce facem daca am detectat o erorare?** De cele mai multe ori, la
detectia unei erori vom face o retransmisie. Receiver-ul va instiinta
sender-ul ca o eroare a fost intalnita la trimiterea unui frame. Pentru
a diferentia intre frame-uri, vom folosi un sequence number.