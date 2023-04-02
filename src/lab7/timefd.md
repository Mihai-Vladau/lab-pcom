# Timere

Implementarea de Go-Back-N ARQ face retransmisia cand un timer expira. Pentru a realzia acest lucru
vom folosi API-ul de `timerfd` din Linux.

Timerfd este un file descriptor si este creat folosind `timerfd_create`. Functia `timerfd_settime` ii seteaza
intervalul la care sa ne anunte (1 secunda in acest caz).

```c
int timerfd;
timerfd = timerfd_create(CLOCK_REALTIME,  0);

struct itimerspec spec;     
spec.it_value.tv_sec = 1;    
spec.it_value.tv_nsec = 0;    
spec.it_interval.tv_sec = 1;    
spec.it_interval.tv_nsec = 0;    
timerfd_settime(timerfd, 0, &spec, NULL);    
```

Daca facem read pe `timerfd`, acesta se va bloca timp de o secunda.

```c
char dummybuf[8];
read(timerfd, dummybuf, 8);
```

Astfel, cand `read` a returnat o valoare mai mare decat zero, inseamna ca a trecut o secunda.
