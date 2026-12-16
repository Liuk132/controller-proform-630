# Controller ProForm 630

Web app per controllare il tapis roulant ProForm 630 tramite i comandi audio iFit (velocità in km/h o passo in min/km, inclinazione).

- **Allenamenti**: crea allenamenti a segmenti con profilo a zone, cartelle e ripetizioni.
- **In corsa**: countdown del segmento, velocità/passo/pendenza, regolazioni ± e intensità della sessione.
- **Storico**: registro delle sessioni fatte.
- **Manuale** e **Test**: controllo diretto e invio di byte grezzi.

## Uso

Apri `index.html` in un browser (iPad, smartphone o PC) collegato all'ingresso audio iFit del tapis roulant. Accendi il nastro, premi il tasto iFit e avvia un allenamento. Tieni la pagina in primo piano.

## Protocollo

Web Audio a 44100 Hz, tono 2000 Hz, 88 campioni per bit. Ogni byte è "0","1" + 8 bit LSB-first; il frame è velocità (mph×10), inclinazione (%×10), checksum, ripetuto due volte.

> Nota: il salvataggio online degli allenamenti funziona solo dentro Claude. Fuori da Claude gli allenamenti restano finché la pagina è aperta.
