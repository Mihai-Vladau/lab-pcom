### Cyclic Redundancy Codes (CRCs)

Pentru a evita calcularea restului la fiecare byte din payload, vom folosi
tehnica de memoization, mai exact, vom stoca resturile intr-un vector si in
calculul crc-ului doar vom accesa vectorul la indicele pentru care avem nevoie
de rest.

```C
uint32_t table[256];
uint32_t rem;

for (int i = 0; i < 256; i++) {
    rem = i;  /* remainder from polynomial division */
    for (int j = 0; j < 8; j++) {
        if (rem & 1) {
            rem >>= 1;
            rem ^= 0xedb88320;
        } else
            rem >>= 1;
    }
    table[i] = rem;
}
```

Acum ca avem tabela, vom itera prin fiecare byte din buffer si vom actualiza
valoare crc-ului.

```C
// primim char *buf si size_t len
uint32_t crc = 0;

// pornim cu 32 de biti de 1
crc = ~crc;
// iteram prin payload care este stocat in buf
for (int i = 0; i < len; i++) {
    uint32_t index = (crc32 ^ buf[i]) & 0xff;
    crc = (crc >> 8) ^ table[index];
}
// Negam toti bitii pentru a calcula varianta finala
crc = ~crc;
```

Observam cum in acest caz, **CRC-ul se schimba total** chiar daca schimbam un
singur byte in payload.