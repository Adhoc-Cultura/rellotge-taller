# Rellotge del taller · CLARIAH-CAT

Eina per a les persones facilitadores dels tallers de cocreació del Brokerage event BSC · CLARIAH-CAT (11 de desembre de 2026). Controla els temps de cada fase del taller de 90 minuts des del mòbil i avisa quan s'acaba cada pas.

## Què fa

- Segueix els passos del taller: Obertura (30'), Cocreació (40') i Tancament (20').
- Comença, posa en pausa i continua el temps. Passa al pas següent o torna enrere.
- Avisa quan s'acaba el temps de cada pas amb **vibració**, **so** i un **flaix de pantalla**.
- Avisa també quan queda **1 minut** (opcional).
- Quan s'acaba un pas, el rellotge compta el temps de més en vermell fins que toques Següent. També pot passar sol al pas següent.
- Permet activar i desactivar cada pas i ajustar-ne els minuts.
- Té dos blocs: **Bloc I** (90') i **Bloc II** (85'). Indica si els temps previstos quadren amb la durada del bloc.
- Mostra el temps de sessió i l'hora prevista de final.
- Manté la pantalla encesa mentre el rellotge corre.
- Desa l'estat al mòbil: si es tanca o es recarrega la pàgina, el rellotge continua on era.
- Funciona sense connexió un cop oberta per primer cop i es pot instal·lar com una app.

## Passos per defecte

| Fase | Pas | Minuts |
| --- | --- | --- |
| Obertura | Benvinguda i guió | 2 |
| Obertura | Ens presentem | 3 |
| Obertura | 4-2-1 · Individual | 12 |
| Obertura | 4-2-1 · Per parelles | 6 |
| Obertura | 4-2-1 · Al grup | 3 |
| Obertura | Votació i grups | 4 |
| Cocreació A | 1 On estem? | 6 |
| Cocreació A | 2 Què falta? | 6 |
| Cocreació A | 3 Què proposes? | 8 |
| Cocreació B | 4 Amb qui ho faries? | 7 |
| Cocreació B | 5 Com ho faries? | 8 |
| Cocreació B | 6 Possibles inconvenients | 5 |
| Tancament | One Page Proposal | 20 |

A la pestanya **Temps** es pot posar la cocreació en un sol temps de 40'.

## Publicar-la a GitHub Pages

1. Crea un repositori nou a GitHub, per exemple `rellotge-taller`.
2. Puja-hi tots els fitxers d'aquesta carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png` i aquest `README.md`.
3. Ves a **Settings › Pages**. A **Source**, tria **Deploy from a branch**, la branca `main` i la carpeta `/ (root)`. Desa.
4. Al cap d'un minut, l'eina estarà a `https://<el-teu-usuari>.github.io/rellotge-taller/`.
5. Comparteix l'enllaç (o un codi QR) amb les persones facilitadores.

## Instal·lar-la al mòbil

- **Android (Chrome):** obre l'enllaç, menú ⋮ › **Afegeix a la pantalla d'inici** o **Instal·la l'aplicació**.
- **iPhone (Safari):** obre l'enllaç, botó **Comparteix** › **Afegeix a la pantalla d'inici**.

Obre-la un cop amb connexió abans del taller. Després funciona encara que la wifi falli.

## Abans de començar el taller

1. A **Temps**, tria el bloc (I o II).
2. Revisa els minuts de cada pas. Al Bloc II tens 85 minuts: treu 5 minuts on et convingui.
3. Toca **Prova l'avís** per comprovar que el mòbil vibra i sona.
4. Puja el volum i desactiva el mode silenci o «No molestar».
5. Torna a **Taller** i toca **Comença**.

## Limitacions que cal conèixer

- **iPhone i iPad no vibren.** Safari no permet la vibració des del navegador. En aquests mòbils l'avís arriba amb so i amb el flaix de pantalla. L'app ho indica a la pantalla.
- **Cal la pantalla encesa i l'app oberta.** Si el mòbil es bloqueja o canvies d'app, el navegador atura els avisos. L'app demana mantenir la pantalla encesa mentre el rellotge corre. El temps es continua comptant bé: en tornar a l'app, el rellotge marca el temps correcte i avisa si s'ha acabat.
- El so necessita que hagis tocat la pantalla almenys un cop (per exemple, el botó Comença).

## Canviar els passos

Els passos són a `index.html`, a la llista `PASSOS`. Cada pas té un identificador, la fase, el nom, els minuts i una nota breu. Si canvies els fitxers, actualitza el text `VERSIO` de `sw.js` perquè els mòbils rebin la versió nova.

## Crèdits

[CC] Adhoc Cultura, per al Brokerage event BSC · CLARIAH-CAT.
