## Comunicare client-server UNIX

Intr-o arhitectura client-server, clientul trimite request-uri (cere
resurse) catre server, iar acesta din urma trimite inapoi un raspuns (cu
resursa).

Pasi urmati pentru a schimba mesaje folosind UDP la nivelul Transport
folosind API-ul de sockets sunt urmatorii:

1.  *Deschide un socket* unix in scopul de a permite comunicarea intre
    procese/statii diferite folosind descriptori de fisiere (file
    descriptors) cu apelul *socket()*.
2.  *Asociaza o adresa* pentru *socketul deschis* cu apelul *bind()*. In
    general, folosim *bind()* atunci cand dorim sa asteptam conexiuni pe
    un anumit port. Bind este chemat pe server pentru a specifica la ce
    port sa lege socket-ul.
3.  *Trimite/Receptioneaza date* cu apelul *recvfrom()/sendto()*.
4.  *Inchide socket* prin *close()*.

```
   +--------+            +--------+
   | Server |            | Client |
   +--------+            +--------+                 
       |                      |
       |                      |          Descriere:                                 
    socket()               socket()       socket() - creeaza un endpoint de comunicare
       |                      |           bind() - ataseaza o adresa unui socket
     bind()                   |           sendto() - trimite o datagrama
       |                      |           receive() - primeste o datagrama
    recv_from() <--------  sendto()       close() - elibereaza file descriptorul
       |                      |
    send_to()   -------->  recvfrom()
       |                      |
    close()                close()
```

O implementare simpla de client care trimite o datagrama
```c
int sockfd
/* Creeaza un canal de comunicare */
sockfd = socket(AF_INET, SOCK_DGRAM, 0);

/* Specifica catre cine vrem sa trimitem, identificat prin perechea <Adresa IP, Port> */
struct sockaddr_in servaddr;
/* Familia de protocoale, IPV4 pentru noi */
servaddr.sin_family = AF_INET;
servaddr.sin_port = htons(1234);
/* inet_aton face translatia de la sir de caractere la reprezentarea in POSIX a adresei IP */
inet_aton("12.16.25.13", &servaddr.sin_addr);

// Trimitem din buff, len bytes catre perechea <Adresa IP, Host>
sendto(sockfd, buff, len, 0,
      (struct sockaddr *)&servaddr, sizeof(servaddr));

close(sockfd);
```

Implementarea server-ului care primeste aceasta datagrama este urmatoarea:

```c
int sockfd
sockfd = socket(AF_INET, SOCK_DGRAM, 0);

memset(&servaddr, 0, sizeof(servaddr));
servaddr.sin_family = AF_INET; // IPv4
/* INADDR_ANY = 0.0.0.0, primim de la orice IP sursa */
servaddr.sin_addr.s_addr = INADDR_ANY;
/* Doar pachetele cu portul destinatie 1234 ne intereseaza */
servaddr.sin_port = htons(1234);
/* Instructam kernel-ul de perechea <Adresa IP, Port> de care procesul
   nostru este interesat */
bind(sockfd, (const struct sockaddr *)&servaddr, sizeof(servaddr));

struct sockaddr_in client_addr;
socklen_t clen;
/* Scrie datele in buf, si perechea de la cine a primit aceste date
   in clinet_addr */
rc = recvfrom(sockfd, buf, max_buf_data, 0,
               (struct sockaddr *)&client_addr, &clen);

close(sockfd);
```
