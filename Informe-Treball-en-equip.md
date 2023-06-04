A l'hora de pensar en la idea de fer un joc de temàtica lliure se'ns va ocórrer la idea d'un joc de plataformes per tal de canviar dràsticament del tipus de joc que havíem estat fent fins aquell moment que era un joc de taula com el Memory. 

Se'ns va ocórrer la idea d'un joc de scroll lateral amb diferents nivells d'altura en el que el personatge ha de sortejar diferents enemics que patrullen de manera sigil·losa i sense poder atacar-los. L'objectiu principal del joc seria arribar fins a la porta superior dreta la qual, un cop oberta acaba el joc amb una victoria. A més d'això el personatge té l'opció d'utilitzar diferents portes repartides pel mapa per tal d'amagar-se dels enemics i sortejar-los. Per fer el joc una mica més difícil vam repartir tres claus que el jugador ha de recollir per poder obrir la porta del final del joc i d'aquesta manera ens assegurem de què s'hagi de recórrer tot el mapa i veure les diferents maneres en les quals s'ha d'esquivar cada enemic. 

Les parts més importants a l'hora d'implementar-les han estat els enemics i el seu moviment i les portes amb la mecànica d'amagar-se. Els enemics tenen camis i patrons de moviment individuals pensat per deixar diferents camins al jugador a l'hora de recórrer el mapa. Aquests camins estan definists per diferents intervals de temps que quan acaben comproben la direcció en la que va l'enemic i las inverteix. Per altra part, a les portes és on se centra el pes de la mecànica principal que és poder amagar-se. Aquesta esta implementada de manera que, si el jugador esta sobre una porta i prement la flecha de dalt, una booleana hide pasa a true i es pinta una porta sobre la capa del personatge. La variable hide ajuda a l'hora de colisionar un enemic i el personatge ja que si aquesta es true l'ignora i si es false torna a carregar el joc desde el principi i per tal es torna a començar. 
Per guanyar el jugador a d'entrar per la porta final que esta tancada. Per aixo a d'agafar 3 claus i arribar a la porta. Cada vegada que s'agafa una clau es suma 1 a una variable que fa el reconte de claus agafades. Si un cop el jugador esta sobre la porta, presiona la flexa de dalt i a més te les tres claus, el joc es pausara i sortira un missatge de victoria.

Per altra part, els controls són extremadament simples. Tot es controla amb les fletxes de direcció. Amb la fletxa dreta el personatge es mou cap a la dreta, amb l'esquerra cap a l'esquerra i amb la de dalt el personatge salta. Si es prem Shift el joc és pausa. Mentre el joc està pausat, si es prem Shift el joc es reprèn i si es prem el Space se surt al menú.

Finalment, en el menú principal hi ha el logo del nostre joc, el "Sneak Game", creat en SVG. Si es passa el ratolí per sobre el logo, aquest començarà a girar, en canvi, si es manté pulsat a sobre el logo, aquest anarà reduint el seu tamany al mateix temps que disminueix la seva opacitat fins a desaparèixer.

Un dels problemes més importants a l'hora de fer el joc ha estat el disseny del nivell, ja que d'aquest depèn tot el joc. La col·locació de cada porta, cada enemic i cada clau està molt pensada per tal de definir diferents recorreguts que ha de fer el jugador. 

Manual d'usuari:

- Inici de la partida, el jugador apareix a sota a l'esquerra del mapa del joc.
- Objectiu del joc, el jugador ha de recol·lectar les claus repartides pel mapa, les quals poden aparèixer en 3 disposicions diferents.
- Un cop aconseguides pot obrir la porta tancada.
- Un cop oberta el joc et retorna al menú principal després de mostrar que has guanyat.
- Enemics, els enemics aniran donant voltes pel mapa i si es xoquen amb el jugador es reiniciarà el joc.
- Per proporcionar una mica més de jugabilitat hem posat 3 disposicions de claus, les quals són aleatòries en recarregar la pàgina.