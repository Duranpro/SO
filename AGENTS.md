# The Nostos System

Pràctica universitària de Sistemes Operatius en C. Treballem sobre l’entrega final de la fase 3, que integra el terminal de la fase 1, la navegació i el comerç de la fase 2, i les transferències, el segellat i la persistència de la fase 3. L’objectiu és una entrega funcional que l’equip pugui explicar i defensar amb el material de classe. Respon en català, amb explicacions directes i exemples concrets.

## De què va el projecte

The Nostos System simula navegants que transporten objectes entre illes. Cada jugador controla un vaixell amb el terminal d’Odysseus. Ithaca assigna missions i en paga la recompensa. Cada Island té el seu port, el seu mercat i les seves rutes. Són processos independents que es comuniquen per TCP i es poden executar en màquines diferents.

Els navegants poden comprar i vendre aliments, consultar el saldo i descobrir rutes comprant mapes. Des d’Ithaca se surt cap a Aeaea. Entre illes només es pot navegar per una ruta directa coneguda. Si un port és ple, el navegant entra en una cua FIFO. Mentre espera plaça consumeix 7 kg de provisions cada 5 segons. Si arriba a zero en espera, es perd al mar.

### Recorregut complet d’una missió

1. A Odysseus, fes `CONNECT ITHACA` i `LIST VOYAGES`. Tria l’ID del viatge que surt a la llista i fes `ACCEPT <id>`. Ithaca reserva la missió per al navegant i li envia la imatge oficial amb OBJECT.
2. Amb l’objecte rebut, fes `SAIL Aeaea` i `BUY MAP 1`. El mapa costa 50 gold i permet descobrir les rutes directes d’Aeaea. Per al viatge del Trident, la destinació és Scheria i s’hi va amb `SAIL Scheria`.
3. Quan estiguis atracat a la destinació, fes `DELIVER`. Odysseus hi envia la imatge amb DELIVERY. Island valida la transferència, hi posa el glif de l’illa amb SPHRAGIS i retorna la imatge segellada amb SIGNED.
4. Fes `CONNECT ITHACA` per tornar directament i `CLAIM` per presentar el comprovant. Ithaca ha de validar la missió i el comprovant abans de pagar. El viatge del Trident paga 1.500 gold una sola vegada.

Cada transferència segueix l’ordre capçalera, READY, dades i ACK. El receptor comprova la mida i l’MD5 abans de confirmar que el fitxer ha arribat íntegre. En un tancament normal, Odysseus desa el saldo, les provisions, el mapa, la ubicació i l’estat de la missió. Cada Island conserva el seu stock. Després de reiniciar cal tornar a obrir les connexions. Per continuar una missió desada, les proves mantenen Ithaca en execució.

## Fonts i ordre de consulta

1. Revisa el codi i els canvis locals abans d’afirmar què fa el programa. Consulta les instruccions de la carpeta si n’hi ha.
2. Pren com a referència principal [l’enunciat corregit](teoria/Practica_SO_2026-27_corregit.pdf). Identifica la fase, l’apartat i la pàgina del requisit. Consulta els PDF de Testing Global i de fase quan estiguin disponibles.
3. Per valorar una tècnica, consulta els PDF de teoria pertinents i els exemples **.c** de les subcarpetes de `teoria/`. Els `.txt` no serveixen com a referència del nivell impartit. Els exemples orienten el nivell, però poden ometre comprovacions necessàries.
4. [Plantejament.pdf](teoria/Plantejament.pdf) recull el disseny proposat. [README.md](README.md) explica com compilar i executar. [entregues/README.md](entregues/README.md) recull la preparació dels lliuraments.
5. [PROBLEMES_I_SOLUCIONS.md](PROBLEMES_I_SOLUCIONS.md) serveix de registre per a la memòria. [El report de fase 3](output/fase3/REPORT.md) recull resultats històrics. Contrasta qualsevol pendent amb el codi i les proves posteriors abans de donar-lo per vigent.

## Context del codi

- `src/odysseus/`: client interactiu, comandes, navegació, espera al port i persistència local.
- `src/ithaca/`: servidor central de missions, assignació, enviament de l’objecte i pagament del CLAIM.
- `src/island/`: servidors d’illes, capacitat i cua FIFO del port, mercat, mapes i segellat.
- `src/comu/`: sockets, trames de 256 bytes, transferències de fitxers i gestió compartida dels clients.
- `config/` i `data/`: configuracions, missions, stocks i imatges oficials. Comprova les rutes de `data/voyages.dat` i la preparació del README. Cada procés ha de tenir els seus fitxers locals.

## Criteris per revisar i modificar

Comença per la [guia de programació](GUIA_PROGRAMACIO.md) per triar eines i patrons habituals. Consulta les fonts concretes que hi consten quan el canvi afecti un requisit, introdueixi una tècnica o plantegi un dubte que la guia no resol.

- Distingeix requisits, fallades funcionals, gestió necessària de recursos, defenses addicionals i estil. Prioritza un cas reproduïble que afecti el recorregut normal o una fila explícita del testing. Indica què es va provar, què es va observar i què s’esperava.
- Si es demana una opinió o una revisió, explica les troballes i assenyala fitxer i línia. Modifica el codi quan es demani aplicar la correcció.
- Prioritza el canvi més senzill que resolgui la causa i mantingui els altres recorreguts. Reutilitza les funcions del projecte i les tècniques de classe. Si cal una tècnica que no apareix al material, justifica quin problema concret resol i per què les opcions conegudes no basten.
- Respecta les restriccions d’E/S. Utilitza `read()` i `write()` per a pantalla i fitxers. `asprintf()` està permès. Per a la fase 3, fes servir la biblioteca SPHRAGIS proporcionada i executa `md5sum` del sistema. Evita `system()`, `popen()`, un MD5 propi i fitxers auxiliars per desar l’estat temporal de la transferència.
- Es pot assumir correcte el format dels fitxers de configuració i dels fitxers de dades oficials. Comprova els errors reals d’obertura, lectura, escriptura, connexió i reserva de memòria. Les comandes d’usuari es validen.
- Conserva el tancament de descriptors, sockets i fitxers, l’alliberament de memòria i la recollida dels fils i fills. Evita canvis de format o arquitectura aliens a la correcció. Mantén l’estil i la codificació dels fitxers existents.

## Decisions que cal recordar

- La fase 3 conserva el progrés en una sortida normal. La mort durant WAIT i el CTRL+C sense recursos per continuar tenen un tractament de partida perduda. Comprova els dos tipus de sortida si toques la persistència.
- Si falla OBJECT, Odysseus descarta la missió local. Després es pot reconnectar i fer `LIST VOYAGES`. Conserva la navegació sense missió i el bloqueig d’una missió activa sense objecte rebut.
- El retorn provat és amb `CONNECT ITHACA`, tal com descriuen l’enunciat i el Testing Global. El Testing Fase 3 també llista `SAIL Ithaca`. Tingues present aquesta discrepància quan interpretis el resultat.
- L’equip assumeix que el contingut de la imatge correspon al nom oficial. El cas d’una imatge diferent reanomenada es va reproduir i està documentat. Aquesta és una suposició de l’equip, no una garantia de l’enunciat.
- La lectura TCP actual completa els bytes que falten amb `read()` i respecta l’avís de finalització entre lectures. El comentari `REVISAR` de `trames.c` deixa pendent confirmar amb el professor com aplicar la indicació d’un sol `read()` de l’Annex II. L’enviament fa un sol `write()`.
- L’equip ha deixat fora la proposta de `SO_REUSEADDR` per al reinici immediat del servidor. No s’ha trobat als materials de classe consultats. Distingeix aquest cas de la recuperació del client després que caigui un servidor.

## Verificació

- Compila amb `make` a Debian 12 x86_64, preferentment en Docker per a les proves locals. Comprova que no hi hagi avisos. La prova al contenidor i la prova entre les màquines de la universitat cobreixen entorns diferents.
- Prova el cas que fallava i el recorregut normal relacionat. Per a errors intermitents, repeteix el cas o força la condició concreta de manera controlada. Una prova satisfactòria només acredita l’escenari executat.
- Treballa amb còpies aïllades dels stocks, configuracions i fitxers d’estat. Reutilitza la mateixa còpia quan comprovis la persistència. Usa les imatges oficials quan la prova depengui del contingut o del segell.
- Per a comprovacions puntuals, passa les ordres o el codi auxiliar al contenidor per entrada estàndard. Evita afegir scripts, logs o fitxers de prova al repositori si no es demanen.
- Quan es corregeixi una incidència del registre, anota el canvi aplicat i com s’ha verificat. Mantén separats els resultats observats, les deduccions a partir del codi i les proves pendents.
