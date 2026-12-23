# Quina musical de Nadal

Bingo musical per a 12 jugadors: sona una cançó i cadascú tatxa al seu cartró el dibuix que la representa. Dos bingos (nadales i èxits de sempre), tres voltes cadascun.

Tot és a `index.html`, sense dependències. S'obre directament al navegador.

## Pantalles

- **Bingo (per a la tele).** «Treu cançó» treu un número sense repetir-ne cap dins de la volta. Volta 1: només el número. Volta 2: número i pista. Volta 3: número, pista i emoji. «Quina!» comprova el cartró de qui l'ha cridat.
- **Cartrons per imprimir.** 12 fulls A4, un per jugador, amb el cartró de nadales a dalt i el d'èxits a baix. Imprimeix a escala 100% i sense marges.
- **Xuleta.** Llista numerada de totes les cançons, amb enllaç de cerca a YouTube i quines cançons té cada jugador. Demana contrasenya. Es pot obrir directament amb `index.html#xuleta`, per exemple des del mòbil.

## Com es juga

1. A la tele surt un número. Qui posa la música el busca a la xuleta i posa la cançó uns 20 segons.
2. Qui tingui aquella cançó al cartró, la tatxa. Només es pot tatxar mentre sona.
3. Guanya qui primer tatxa les 12 caselles i crida «Quina!».

## Canviar coses

- **Cançons:** les llistes `NADAL` i `EXITS` de `index.html`. Cada cançó té títol, artista, emoji, explicació de l'emoji, grups d'edat que la coneixen i pista de la volta 2. El número de cada cançó és la seva posició per ordre alfabètic.
- **Jugadors:** la llista `PEOPLE`. Cada cartró té 12 cançons que coneix el grup d'edat d'aquella persona.
- **Contrasenya de la xuleta:** obre la consola del navegador, executa `quinaHash("la nova contrasenya")` i enganxa el resultat a `PW_HASH`.

La contrasenya només evita que algú vegi la xuleta per accident: els títols són dins del codi de la pàgina, i qui el llegeixi els pot trobar.
