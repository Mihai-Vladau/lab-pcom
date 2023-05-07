# IMAP

IMAP (Internet Message Access Protocol) este un protocol care se
folosește pentru citirea mesajelor electronice (de la un server catre un
client). Clientul interoghează periodic serverul și poate cere mesaje
complete sau doar porțiuni (header, body), și nu va șterge automat
mesajele de pe server. Comunicația se realizează prin TCP, folosind
portul 143.

    1: LOGIN username password
    2: LIST "" "*"
    3: EXAMINE Inbox
    4: FETCH 1 BODY[]
    5: LOGOUT
