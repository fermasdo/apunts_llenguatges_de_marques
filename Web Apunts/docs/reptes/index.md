# Reptes

Un **repte** combina coneixements de diverses unitats per obtindre un resultat verificable. Els criteris següents descriuen qualitat tècnica del producte; no són criteris d'avaluació oficials ni impliquen percentatges de nota.

!!! tip "Abans de buscar ajuda"
    Conserva l'error, l'ordre executada i el resultat. Explica què esperaves, què ha passat i què has provat. Esta informació permet diagnosticar sense substituir el teu intent.

## Repte 1. Aparador web accessible

**Unitats:** 0, 1 i 2.

**Objectiu:** publicar un catàleg web semàntic i adaptable a partir d'un model d'informació explícit.

**Punt de partida:** una botiga necessita presentar almenys quatre productes amb identificador, nom, descripció, categoria, preu i disponibilitat. Pots reutilitzar l'empresa fictícia de les unitats o crear-ne una sense dades personals.

**Producte observable:**

1. arbre o taula del model de dades;
2. portada HTML i almenys una fitxa en una segona pàgina;
3. full CSS extern;
4. registre breu de proves.

**Criteris d'èxit:**

- HTML complet, idioma declarat, regions semàntiques i títols coherents;
- enllaços amb destinació existent i text comprensible;
- graella sense desplaçament horitzontal entre 320 px i 1280 px;
- focus visible, navegació amb teclat i text usable al 200 %;
- comprovació amb validador HTML o justificació si no hi ha connexió.

**Límit útil:** no uses frameworks CSS. El repte pretén fer visibles la cascada, Grid i les decisions d'accessibilitat.

## Repte 3. Catàleg interoperable

**Unitats:** 3, 4, 5 i 7.

**Objectiu:** modelar, validar i transformar un inventari; oferir-ne també una representació JSON coherent.

**Punt de partida:** sis dispositius amb identificador, categoria, fabricant, model, estat, data d'alta i persona o ubicació responsable no identificable.

**Producte observable:**

1. document XML ben format;
2. DTD de lectura o comparació i XSD per al contracte tipat;
3. una mostra invàlida creada expressament;
4. consultes XPath;
5. informe HTML generat amb XSLT;
6. representació JSON i esquema acordat;
7. fitxer de text amb ordres i resultats de prova.

**Criteris d'èxit:**

- identificadors únics i valors d'estat enumerats;
- dates comprovades com a dates, no només com a text;
- la mostra vàlida passa l'esquema i la invàlida falla per la causa documentada;
- l'informe mostra els elements demanats i no inclou registres aliens al filtre;
- les transformacions es poden regenerar sense editar l'eixida manualment.

## Repte 2. Canal de novetats

**Unitat:** 6, amb reutilització del projecte web.

**Objectiu:** publicar individualment, en un lloc propi accessible, les actualitzacions d'un catàleg mitjançant un feed interoperable.

**Punt de partida:** el teu projecte web fictici i el treball del minirepte de la [unitat 6](../unitats/06-sindicacio.md#minirepte-canal-individual-de-novetats). Crea i publica quatre pàgines HTML pròpies, una per cada novetat fictícia. No inclogues dades personals ni credencials: no cal publicar el teu nom ni cap altra dada personal. Pots triar l'espai de publicació; no s'exigix cap plataforma ni registre concrets. No es tracta de publicar un feed col·lectiu d'estos apunts.

**Producte observable:** almenys quatre pàgines publicades, el teu feed RSS publicat, un enllaç visible al feed des de la portada i un registre de comprovacions amb les URL reals i els resultats.

Partint del minirepte, incorpora les novetats que falten i substituïx les URL `.example` per les del teu lloc. Publica el feed i les pàgines corresponents. Comprova l'enllaç de la portada i cada pàgina sense iniciar sessió; valida la URL pública del feed o el XML obtingut d'ella i consulta la URL publicada en un lector. Des del lector, obri cada entrada i verifica que arriba a la seua pàgina. Anota en el registre l'eina i el resultat de cada comprovació, inclosos els errors i les correccions.

**Criteris d'èxit:**

- canal amb títol, URL absoluta real del lloc i descripció;
- almenys quatre `item`, cadascun amb títol, `link` absolut a la pàgina pròpia publicada corresponent, `guid` únic i estable igual al `link`, data possible amb dia de la setmana coherent i zona horària `GMT`, i resum;
- URL `.example` dels exemples substituïdes per les URL reals del teu lloc; portada, feed i pàgines de les entrades comprovats en un navegador sense sessió iniciada;
- XML ben format verificat localment;
- comprovació amb un validador de feeds i lectura del feed publicat en un lector, amb resultat registrat; cada enllaç obert des del lector conduïx a la pàgina corresponent, i s'ha provat d'editar una descripció sense canviar el `guid`;
- estratègia escrita per no duplicar entrades en actualitzacions futures.

**Contingència provisional:** si un problema tècnic impedix publicar o completar una prova, consulta el professorat i prepara els fitxers localment amb contingut fictici i URL simulades sota `.example`. Indica clarament que és una simulació, registra el problema i les proves fetes i deixa pendents la publicació, les URL reals i les comprovacions remotes que no hages pogut fer. La simulació local no equival a una publicació; quan es resolga el problema, publica i completa les comprovacions.

## Repte 4. Integració de sistemes

**Unitats:** 8 i 9.

**Objectiu:** preparar una importació reproduïble entre un conjunt de documents i un sistema de gestió de laboratori.

**Punt de partida:** una instància local, contenidor o entorn de demostració d'un sistema de gestió triat i documentat.

**Producte observable:** configuració mínima del sistema, comptes amb permisos diferenciats, mapatge de camps, dades fictícies, importació, consulta o informe, extracció de resultats, registre d'incidències i pla breu de recuperació.

**Criteris d'èxit:**

- no s'usen dades personals reals;
- les transformacions de camps estan documentades;
- l'accés aplica els permisos mínims necessaris;
- els errors es poden detectar sense revisar manualment tots els registres;
- el procés es pot repetir o revertir en l'entorn de pràctiques.

## Lliurament revisable

Mantín noms de fitxer descriptius i rutes relatives. No inclogues dades personals, credencials ni contingut amb llicència incompatible. Una altra persona ha de poder obrir el projecte i repetir les comprovacions a partir de les instruccions entregades.
