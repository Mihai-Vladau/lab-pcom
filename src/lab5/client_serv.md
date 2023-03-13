## Comunicare client-server UNIX

Intr-o arhitectură client-server, clientul trimite request-uri (cere
resurse) către server, iar acesta din urmă trimite înapoi un raspuns (cu
resursa).

Pasi urmați pentru a schimba mesaje folosind UDP la nivelul Transport
folosind API-ul de sockets sunt următorii:

1.  *Deschide un socket* unix în scopul de a permite comunicarea între
    procese/statii diferite folosind descriptori de fisiere (file
    descriptors) cu apelul *socket()*.
2.  *Asociaza o adresa* pentru *socketul deschis* cu apelul *bind()*. În
    general, folosim *bind()* atunci când dorim să așteptam datagrame pe
    un anumit port. Bind este chemat pe server pentru a specifica la ce
    port să lege socket-ul.
3.  *Trimite/Recepționeaza date* cu apelul *recvfrom()/sendto()*.
4.  *Închide socket* prin *close()*.

```
   +--------+            +--------+
   | Server |            | Client |
   +--------+            +--------+                 
       |                      |
       |                      |          Descriere:                                 
    socket()               socket()       socket() - creează un endpoint de comunicare
       |                      |           bind() - atașează o adresa unui socket
     bind()                   |           sendto() - trimite o datagrama
       |                      |           receive() - primește o datagramă
    recv_from() <--------  sendto()       close() - eliberează file descriptorul
       |                      |
    send_to()   -------->  recvfrom()
       |                      |
    close()                close()
```

O implementare simplă de client care trimite o datagramă:

```c
int sockfd
/* Creează un canal de comunicare */
sockfd = socket(AF_INET, SOCK_DGRAM, 0);

/* Construiește structura care specifică către cine vrem să trimitem, identificat prin perechea <Adresa IP, Port> */
struct sockaddr_in servaddr;
/* Familia de protocoale, IPv4 pentru noi */
servaddr.sin_family = AF_INET;
/* Portul 1234 completat pe 2 octeți, în network-order */ 
servaddr.sin_port = htons(1234);
/* inet_aton face translația de la șir de caractere la reprezentarea în POSIX a adresei IP */
inet_aton("12.16.25.13", &servaddr.sin_addr);

// Trimitem din buff, len bytes către perechea <Adresa IP, Host>
sendto(sockfd, buff, len, 0,
      (struct sockaddr *)&servaddr, sizeof(servaddr));

close(sockfd);
```

Implementarea server-ului care primește această datagramă este următoarea:

```c
int sockfd
sockfd = socket(AF_INET, SOCK_DGRAM, 0);

struct sockaddr_in servaddr;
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
