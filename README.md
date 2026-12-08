# The Nostos System

Compilar amb `make` a cada màquina, des de l’arrel del projecte. Executar també des d’aquesta carpeta, amb un terminal per procés.

Descomprimiu el TAR a cada màquina. El paquet ja inclou les imatges a `objects/` i les carpetes locals que fan servir els processos.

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

Aquesta distribució correspon a les IP dels fitxers actuals. Si es canvia una illa o Ithaca de màquina, cal actualitzar les IP corresponents als fitxers de configuració i mantenir-los iguals a totes les màquines.

Finalitzar amb CTRL+C. Netejar els executables i objectes amb `make clean`.
