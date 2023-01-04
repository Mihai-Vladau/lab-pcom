# Sockets API for TCP

[Data trecuta](https://ocw.cs.pub.ro/courses/pc/laboratoare/06) am
discutat functiile **socket**, **bind**, **recvfrom** si **sendto** pe
care le puteam folosi pentru a trimite datagrame UDP. Astazi, vom folosi
tre functii noi: **connect**, **listen** si **accept**. Aceste functii
sunt folosite pentru stabilirea unei conexiuni. Mai mult, astazi vom
folosi functiile **send** si **rev** in locul functiilor recvfrom si
sendto deoarece odata stabiltia o conexiune, nu mai trebuie sa
specificam destinatia. Gasiti in imaginea de mai jos un overview a cum
sunt realizate acestea.

![](images/tcp_client_server_interaction.png)

---
**Note**

In cadrul functie socket vom folosi **SOCK\_STREAM** ca
argument in locul **SOCK\_DGRAM**.

---
