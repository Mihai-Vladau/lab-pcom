### Adrese IP

In general, o adresa IP este de forma `10.20.30.40` si este reprezentata pe 32 de biti.

Cum avem foarte multe adrese IP, in general o sa le structuram in blocuri (**retele**). O
retea este indetificata printr-un **prefix** si o **masca**. De exemplu,
reteua din Bucuresti in exemplul nostru este `10.20.30.0/24`.

```
Network in Bucuresti
Network: 10.20.30.0/24
Prefix:  10.20.30.0
Mask:    255.255.255.0 (24 = nr de biti de 1 de la stanga la dreapta)
```

Cate adrese IP sunt in reteaua din Bucurest? Avem `255` de adrese IP disponibile,
`10.20.30.0 - 10.20.30.255`. Adresele din acest bloc pot fi asignate
dispozitivelor din Bucuresti.