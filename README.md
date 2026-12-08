# The Nostos System

Compilar amb `make` a cada màquina, des de l’arrel del projecte.
Executar també des d’aquesta carpeta, amb un terminal per procés.

Distribució del Testing Global. Matagalls (172.16.214.20):

```bash
./island config/illes/aeaea.dat data/stocks/Aeaea.db
./island config/illes/aeolia.dat data/stocks/Aeolia.db
./odysseus config/odysseus/odysseus_telemachus.dat
```

Montserrat (172.16.214.21):

```bash
./ithaca config/ithaca.dat data/voyages.dat
./island config/illes/thrinacia.dat data/stocks/Thrinacia.db
./odysseus config/odysseus/odysseus.dat
./odysseus config/odysseus/odysseus_eumaeus.dat
```

Puigpedros (172.16.214.18):

```bash
./island config/illes/scheria.dat data/stocks/Scheria.db
./island config/illes/ogygia.dat data/stocks/Ogygia.db
./island config/illes/ismarus.dat data/stocks/Ismarus.db
./odysseus config/odysseus/odysseus_penelope.dat
```

Cada ordre s'executa en un terminal diferent. Scheria té capacitat 2 i les
altres illes, capacitat 1. Les rutes són les del Testing Global.
Els perfils Laertes i Mort es conserven per a proves addicionals; Mort té 9 kg.
No executar aeaea.dat i aeaea_fifo.dat alhora: comparteixen el mateix endpoint.

Aquesta distribució correspon a les IP dels fitxers actuals. Si es canvia una
illa o Ithaca de màquina, cal actualitzar les IP corresponents als fitxers de
configuració i mantenir-los iguals a totes les màquines.

Finalitzar amb CTRL+C. Netejar els executables i objectes amb `make clean`.

Per començar un escenari independent amb la nova distribució, utilitzar còpies
de treball sense un state.dat anterior: el mapa desat pot conservar IP, ports
i rutes de l'escenari antic. Per comprovar persistència, conservar el mateix
estat i stock durant els reinicis d'aquell escenari.


Abans de la Fase 3, crear les carpetes configurades i copiar les imatges oficials
proporcionades a eStudy dins d'`objects/`, amb els noms de `data/voyages.dat`:

```bash
mkdir -p objects ithaca_files aeaea_files aeolia_files ismarus_files ogygia_files scheria_files thrinacia_files
mkdir -p polyphemus_files telemachus_files penelope_files laertes_files eumaeus_files mort_files
```

Ithaca conserva els originals a `objects/` i rep els comprovants a `ithaca_files/`.
Abans d'obrir el servidor, prepara amb SPHRAGIS cada comprovant esperat a la
seva ruta de recepcio i en conserva l'MD5 a memoria. CLAIM ha de coincidir amb
aquesta referencia per poder cobrar. Cal tenir totes les imatges dels viatges
i la carpeta de recepcio preparada abans d'iniciar Ithaca.

Odysseus desa `state.dat` dins de la seva carpeta. Conserva diners, aliments,
missio, objecte associat, entrega, ubicacio i mapa conegut. Tambe pot llegir el
format anterior de diners i aliments. No desa connexions ni el mercat temporal.

Despres de reiniciar, `STATUS` mostra l'estat recuperat, pero cal reconnectar:
`CONNECT ITHACA` per tornar a Ithaca, o `SAIL Scheria` si la ubicacio guardada
es Scheria i es vol tornar a atracar alla. Aquesta arribada torna a respectar
la capacitat i la FIFO. Per continuar des d'una altra illa guardada, fer primer
`SAIL <nom_de_la_mateixa_illa>` i despres navegar per les connexions conegudes.

El reinici d'Odysseus no restaura assignacions si tambe s'ha reiniciat Ithaca.
Les transferencies interrompudes fallen; no hi ha represa automatica de blocs.
