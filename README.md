# Quina musical de Nadal

Bingo musical per a 12 jugadors: sona una cançó i cadascú tatxa al seu cartró el dibuix que la representa. Dos bingos (nadales i èxits de sempre), tres voltes cadascun.

Tot és a `index.html`, sense dependències. S'obre directament al navegador.

## Pantalles

- **Bingo (per a la tele).** «Treu cançó» treu un número sense repetir-ne cap dins de la volta. Volta 1: només el número. Volta 2: número i pista. Volta 3: número, pista i emoji. «Quina!» comprova el cartró de qui l'ha cridat.
- **Cartrons per imprimir.** 12 fulls A4, un per jugador, amb el cartró de nadales a dalt i el d'èxits a baix. Imprimeix a escala 100% i sense marges. Al final hi ha 2 fulls amb 24 comodins per retallar (`JOKER_PAGES` en canvia la quantitat). Després, 3 fulls amb 36 targetes de mímica, una cançó per targeta (llista `MIMICA`).
- **Xuleta.** Llista numerada de totes les cançons, amb enllaç de cerca a YouTube i quines cançons té cada jugador. Demana contrasenya. Es pot obrir directament amb `index.html#xuleta`, per exemple des del mòbil.

## Com es juga

1. A la tele surt un número. Qui posa la música el busca a la xuleta i posa la cançó uns 20 segons.
2. Qui tingui aquella cançó al cartró, la tatxa. Només es pot tatxar mentre sona.
3. Guanya qui primer tatxa les 12 caselles i crida «Quina!».

## Música automàtica (opcional)

Si al costat d'`index.html` hi ha una carpeta `musica` amb un fitxer per cançó, quan surt la bola hi ha un compte enrere 3, 2, 1 i la cançó sona sola durant 20 segons (`MUSICA.segons`), amb una barra que es va buidant. «🔁 Repeteix» torna a posar el tros i «🎶 Sencera» posa la cançó sencera des del principi. Sense fitxer, la cançó es posa a mà des de la xuleta. Cada cançó comença a la tornada (`MUSICA.inici`); per canviar-ho, a la xuleta hi ha el botó «🎵 Ajusta» a cada cançó, que desa el canvi en aquell navegador.

- Nom dels fitxers: `nadal-01.mp3`, `nadal-02.mp3`… i `exits-01.mp3`… El número és el de la xuleta. També valen `.m4a`, `.mp4`, `.webm`, `.ogg` i `.wav`.
- La durada i el segon on comença cada cançó es canvien a `MUSICA`, dins d'`index.html`.
- La carpeta `musica` no es puja a GitHub (és al `.gitignore`): les cançons tenen drets d'autor. Per jugar amb música, obre l'`index.html` d'aquesta carpeta a l'ordinador, no la pàgina publicada.

## Canviar coses

- **Cançons:** les llistes `NADAL` i `EXITS` de `index.html`. Cada cançó té títol, artista, emoji, explicació de l'emoji, grups d'edat que la coneixen i pista de la volta 2. El número de cada cançó és la seva posició per ordre alfabètic.
- **Jugadors:** la llista `PEOPLE`. Cada cartró té 12 cançons que coneix el grup d'edat d'aquella persona. Amb `true` al final, el cartró és senzill: un sol dibuix per casella (llista `SIMPLE`) i el títol a sota. Ara ho és el del petit de 5 anys.
- **Contrasenya de la xuleta:** obre la consola del navegador, executa `quinaHash("la nova contrasenya")` i enganxa el resultat a `PW_HASH`.

La contrasenya només evita que algú vegi la xuleta per accident: els títols són dins del codi de la pàgina, i qui el llegeixi els pot trobar.
