# Character stuffing în practică

Cum in software ne este mult mai ușor sa lucram la nivel de byte decât bit,
nivelul fizic ne oferă și un serviciu de trimitere de fluxuri de bytes. În mod
similar cu bit stuffing, vom folosi mai multe caractere speciale pentru a ne
delimita frame-ul. Vom folosi `DEL`, `STX` si `ETX` definiti in [tabela
ASCII](https://www.rapidtables.com/code/text/ascii-table.html)

`A B C => DLE STX A B C DLE ETX`

`A B C DLE STX D => DLE STX A B C DLE DLE STX D DLE ETX`

Mai jos avem o diagrama care surprinde transmisia de date folosind
framing. Vedem cum la nivelul DataLink folosind protocolul nostru simplu
cu bytes de separare putem oferi un serviciu de trimitere de frames.

![](images/byte_stuffing.png)

Observam ca serviciul pus la dispozitie de nivelul Data Link catre nivele
superioare permite transferul direct de siruri de caractere.

Următorul exemplu prezintă o posibila implementare de character stuffing
folosind `DEL`,`STX` si `ETX`. Presupunem că am cumpărat o placa de
rețea (NIC) care are în firmware doua funcții `send_byte` si
`recv_byte`.


``` C
int recv_frame(char *buffer, int max_size)
{
      /* Am primit începutul de frame? */
      char c1, c2;
      
      c1 = recv_byte();
      c2 = recv_byte();
      
      /* Cat timp nu am primit DLE STX citim bytes */
      while((c1 != DLE) && (c2 != STX)) {
         c1 = c2;
         c2 = recv_byte();
      }
      
      /* Am primit inceputul unui frame: DLE STX */
      for (int i = 0; i < max_size; i++) {
        char byte = recv_byte();
        
        if (byte == DLE) {
          byte = recv_byte();
          
          /* Am primit DLE ETX */
          if (byte == ETX)
            return i;

          /* Dupa DLE, trebuie sa primim alt DLE,
             altfel frame-ul nu este bine structurat */ 
          else if (byte != DLE)
            return -1;
        }

        /* Punem in buffer continutul frame-ului */    
        buffer[i] = byte; 
      }
      
      return max_size;
}
```

Transmițătorul, mult mai ușor poate fi implementat astfel.

``` C
void send_frame(char *frame, int frame_size)
{
   /* Trimite delimitator */
   send_byte(DLE);
   send_byte(STX);
   
   /* Trimite bytes din frame */
   for (int i = 0; i < frame_size; i++) {
      /* Facem escape la escape */
      if (frame[i] == DLE)
        send_byte(DLE);
        
      send_byte(frame[i]);
   }
   
   /* Trimite delimitator final */
   send_byte(DLE);
   send_byte(ETX);
}
```