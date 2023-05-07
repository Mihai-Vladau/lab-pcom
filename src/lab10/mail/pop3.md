# POP3

POP3 (Post Office Protocol 3) este un protocol utilizat pentru citirea
mesajelor electronice (de la un server către un client). Clientul va
interoga periodic serverul, va descărca mesajele și le va șterge automat
de pe server. Comunicația se realizează folosind portul 110 peste TCP,
în felul următor:

    1: USERNAME username
    2: PASS password
    3: LIST
    4: RETR 1
    5: QUIT