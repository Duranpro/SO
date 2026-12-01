# Guia de programació de The Nostos System

Referència ràpida per programar i revisar l’entrega final de la fase 3. [AGENTS.md](AGENTS.md) explica el projecte i el flux de treball. Aquí es recullen les eines i les decisions de programació que es poden reutilitzar. Per als casos habituals, comença amb aquesta guia i el codi afectat. Si hi ha un dubte de requisits o de nivell, consulta només la font concreta indicada.

## Com volem el codi

- C senzill, llegible i explicable a la correcció. Posa noms en català coherents amb el mòdul. Mantén els comentaris, la codificació i el format del fitxer que toquis.
- Una funció ha de tenir una responsabilitat clara. Extreu una funció quan evita duplicar una operació amb les mateixes regles o fa més clar un recorregut. Evita capes i ajudes que només afegeixen salts entre fitxers.
- Aprofita primer el que ja hi ha a `src/comu/` i al mòdul. Abans de simplificar, mira qui crida la funció i què espera del valor de retorn, dels fitxers, dels punters i dels descriptors.
- Conserva els controls que resolen errors reals. Es pot donar per bo el format dels fitxers de configuració i de les dades oficials, inclòs el salt de línia final dels fitxers de text preparats per a la pràctica. Comprova els resultats de les operacions del sistema i valida les comandes i les trames rebudes segons el protocol.
- Els comentaris han d’explicar el motiu d’una decisió que el codi no deixa clara. Fes servir un `REVISAR` curt si hi ha un dubte concret per preguntar a classe.
- Mantén el Makefile explícit, amb dependències i ordres de compilació que es puguin llegir directament. Conserva els flags actuals i justifica qualsevol canvi per una necessitat de compilació, enllaç o depuració.

## Eines que ja encaixen amb el projecte

| Tema | Patró de treball | Referència concreta |
|---|---|---|
| Pantalla i fitxers | `read()` i `write()` per a l’E/S. `asprintf()` per preparar text dinàmic, comprovar el retorn i alliberar-lo després. `open()`, `close()` i `lseek()` quan calgui posicionar-se dins un fitxer. | `Tema4.FileDescriptors.pdf` i `File Descriptors/file_descriptors_2.c`. |
| Connexions TCP | Reutilitza les funcions de `xarxa.c` per obrir servidors i connectar clients. Tanca el descriptor quan acabi la connexió i actualitza el valor que indica si encara és obert. | `Tema4.Sockets.pdf`, `Sockets/S4_server.c` i `Sockets/S4_client.c`. |
| Espera de diversos esdeveniments | `select()` per esperar el socket, el terminal, un temps límit o la pipe d’avís, segons el flux que ja existeix. Conserva l’ordre de les comprovacions i el còmput de temps quan toquis WAIT. | `Tema4.Select.pdf`, `Select/select.c` i `Select/S5_sol.c`. |
| Fils i dades compartides | `pthread_create()` i `pthread_join()` segons el cicle de vida existent. Un mutex protegeix l’operació completa sobre el recurs compartit, com comprovar i assignar una missió o modificar el stock. Mantén curts els bloquejos i revisa els camins d’error. | `Tema4.Threads.pdf`, `Tema3-Concurrencia-ExclusioMutua-Mutex-CA-v1.pdf`, `Threads/example3.c` i `Threads/example4.c`. |
| Senyals i tancament | Segueix el mecanisme existent de cada procés. Als servidors, l’avís per pipe permet despertar el `select()` i acabar els fils. Deixa la persistència i l’alliberament al flux de sortida. | `Tema4.Signals.pdf`, `Tema4.Pipes.pdf` i `Signals/signals_2.c`. |
| Executar `md5sum` | Reutilitza `calcularMd5()` de `comun.c`. El fill redirigeix la sortida a una pipe amb `dup2()` i executa `md5sum` amb `execlp()`. El pare llegeix el resultat i recull el fill amb `waitpid()`. | `Tema4.Forks.pdf`, `Tema4.Pipes.pdf`, `Forks, exec/` i `Pipes/ex5.c`. |

Totes les referències de la taula són dins de `teoria/`. Els exemples `.c` indiquen el nivell de classe. L’enunciat determina què és obligatori. Si una tècnica nova és necessària, explica quin error concret resol i comprova el PDF i l’exemple més proper. Tria semàfors, memòria compartida o cues de missatges només si el problema o l’enunciat els demanen.

## Decisions que afecten el codi

### Entrada, sortida i errors

- Per a la pantalla i els fitxers, segueix l’E/S amb descriptors. Prepara el text amb les funcions de format permeses i envia’l amb `write()`. Evita canviar a `printf()`, `scanf()`, `fgets()` o altres funcions de flux per substituir l’E/S exigida.
- Comprova què significa cada retorn. A `read()`, zero és final de fitxer o connexió, un valor positiu indica bytes rebuts i un valor negatiu indica error. A `malloc()` comprova `NULL`. Allibera els recursos adquirits tant en èxit com en error.
- Deixa un punter a `NULL` després de `free()` si es pot tornar a consultar o alliberar més endavant. Si la funció acaba i el punter és local, el reset no aporta res.

### Trames, fitxers i missions

- Utilitza les constants i les funcions de `trames.h` i `trames.c`. La trama fa 256 bytes i pot portar fins a 253 bytes útils. `unsigned char` permet interpretar els bytes numèrics, com una longitud de 200, sense que es converteixin en negatius.
- TCP pot repartir una trama entre diverses lectures. Conserva els bytes rebuts, demana els que falten i valida la trama quan sigui completa. Si es tanca la connexió a mig camí, és un error. Als servidors, conserva la comprovació de l’avís de finalització entre lectures. El bucle actual té un `REVISAR` per confirmar la interpretació de l’Annex II amb el professor. L’enviament actual fa un sol `write()`.
- Reutilitza els fluxos de transferència de `comun.c` i respecta capçalera, READY, dades i ACK. Comprova mida i MD5 abans de donar el fitxer per rebut. Usa SPHRAGIS per al glif. L’MD5 comprova la integritat de la transferència. L’assignació i el glif es comproven en tramitar el CLAIM.
- Fes servir el `md5sum` del sistema sense `system()` ni `popen()`. Evita un càlcul MD5 propi i fitxers auxiliars per guardar l’estat temporal de la transferència.
- Si falla OBJECT, conserva la possibilitat de reconnectar i demanar una altra missió. Abans de confirmar una entrega o pagar, comprova que s’han completat les operacions corresponents. Tingues en compte les decisions sobre CLAIM i el nom de la imatge documentades a [AGENTS.md](AGENTS.md).

### Persistència i concurrència

- Distingir una sortida normal d’una partida perduda forma part del funcionament. Prova les dues abans de canviar quan es desa, es recupera o s’invalida `state.dat`. Una connexió TCP es torna a obrir després d’un reinici.
- Un client lent o desconnectat ha de permetre que la resta continuï. En canviar WAIT, conserva l’ordre FIFO, el còmput de provisions i l’alliberament de la plaça. En canviar el mercat, comprova que l’estoc en memòria i el fitxer continuen coherents.
- No afegeixis una tècnica només per defensar un cas hipotètic. Per exemple, la proposta de `SO_REUSEADDR` es va deixar fora després de consultar els materials. És una decisió del projecte, no una prohibició general.

## Comprovar un canvi

1. Compila amb el Makefile a Debian 12 x86_64, habitualment en Docker, i revisa els avisos.
2. Executa el cas concret que fallava i el recorregut normal relacionat. Prioritza les seqüències dels PDF de testing i indica si has afegit un escenari propi. Si el problema és intermitent, repeteix la prova o reprodueix la condició de manera controlada, com una lectura de 64 bytes seguida de 192.
3. Si has tocat memòria, descriptors o finalització, comprova el tancament afectat i fes servir Valgrind quan aporti evidència. Prova persistència amb els mateixos fitxers de la prova abans i després del reinici.
4. Usa còpies de les dades i els stocks en una carpeta aïllada. Passa les proves puntuals a Docker per entrada estàndard quan es pugui. Conserva scripts o logs al repositori quan es demanin.
5. Anota al [registre de problemes](PROBLEMES_I_SOLUCIONS.md) què s’ha arreglat i com s’ha comprovat. Separa una fallada reproduïda d’una deducció a partir del codi. Les proves amb Docker i les proves entre servidors de la universitat cobreixen entorns diferents.
