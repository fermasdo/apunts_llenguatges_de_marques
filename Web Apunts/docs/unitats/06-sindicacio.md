# 6. Sindicació de continguts

En esta unitat, de **dos setmanes orientatives**, publicaràs individualment les novetats del teu lloc web en un canal RSS 2.0 que un lector puga consultar. És una proposta metodològica vinculada a l'[itinerari del curs](index.md), no una temporalització oficial.

<div class="grid cards" markdown>

-   **Punt de partida**

    ---

    Ja saps llegir i escriure XML ben format, validar estructures i crear contingut HTML. En esta unitat també el publicaràs perquè altres persones el puguen consultar.

-   **Producció final**

    ---

    Publicaràs el teu `feed.xml` RSS 2.0 amb almenys tres novetats fictícies, les seues pàgines HTML, un enllaç visible i un breu registre de comprovacions. El feed és individual, no un feed col·lectiu d'estos apunts.

</div>

## Propòsit i resultats observables

La **sindicació de continguts** publica un resum estructurat de les actualitzacions d'un lloc perquè altres aplicacions el puguen consultar. El document que conté eixe resum és un **feed** o canal de sindicació.

La relació d'esta unitat amb el **RA3** de l'[itinerari](index.md) és **orientativa**. La taula de l'itinerari és una decisió metodològica del curs; no establix criteris d'avaluació ni substituïx la documentació curricular oficial.

En acabar podràs:

- [ ] explicar el recorregut entre un lloc web, el seu feed i un lector;
- [ ] diferenciar RSS 2.0 i Atom 1.0, i justificar per què crees RSS en esta unitat;
- [ ] construir un RSS 2.0 ben format amb un `channel` i almenys tres `item`;
- [ ] usar URL absolutes, `guid` estables i dates possibles amb dia de la setmana coherent i fus horari explícit;
- [ ] publicar individualment el feed, les pàgines de les novetats i un enllaç visible en un lloc propi accessible;
- [ ] validar el feed publicat, llegir-lo en una aplicació i verificar que cada entrada obri la seua pàgina, a més de comprovar la sintaxi XML local;
- [ ] interpretar un error de parser, validador o lector i aplicar una correcció menuda.

!!! note "Abast i decisions de la pràctica"
    RSS 2.0 és el **format que crearàs**. Atom 1.0 es reconeix i es compara, però no se'n demana la producció. Treballarem publicació estàtica i comprovacions manuals. Queden fora WebSub, podcasts, JSON Feed, APIs i automatització.

    Usa un projecte i notícies fictícies, sense dades personals ni credencials. No cal publicar el teu nom ni cap altra dada personal; revisa també si el nom del compte, la URL o les metadades t'identifiquen. Tria un espai de publicació que pugues gestionar i que siga accessible sense iniciar sessió; no s'exigix cap plataforma ni registre concrets. Si tens problemes tècnics, consulta la contingència local de la secció 4 i deixa pendents la publicació i les proves que en depenen.

## Activació: les novetats no han d'esperar en una pàgina

Imagina que el lloc fictici **TecnoRiu** publica avisos de manteniment i nous recursos per al seu equip. Una persona usuària pot entrar cada matí a comprovar la pàgina de novetats, però este procés és repetitiu i no escala si seguix molts llocs.

Un feed canvia la pregunta «he visitat la pàgina?» per «quines entrades noves m'ha mostrat el meu lector?». En el nostre exemple, el lloc conté la informació completa i el feed aporta títol, resum, enllaç, data i identificador de cada actualització.

1. TecnoRiu publica el fitxer RSS al seu lloc web.
2. La persona incorpora la URL del feed a un lector de feeds.
3. El lector consulta periòdicament el fitxer i mostra les entrades.
4. La persona pot obrir l'enllaç d'una entrada per arribar a la pàgina de la notícia.

Abans de continuar, respon: quines dades mínimes necessitaria un lector per a distingir una novetat d'una altra i portar la persona a la pàgina correcta?

## 1. Feed, canal i entrada

En RSS i Atom, un feed és un document XML amb una estructura acordada i una llista d'**entrades**. Pot oferir resums o, segons el cas, contingut complet. En RSS 2.0, el contenidor global és `rss`, el canal és `channel` i cada entrada és un `item`. Este arbre mostra els elements que usarem en la pràctica, no tots els que permet RSS:

```text
rss (version="2.0")
└── channel
    ├── title, link, description
    └── item (es repetix)
        ├── title
        ├── link
        ├── description
        ├── guid
        └── pubDate
```

| Element | On apareix | Per a què servix |
|---|---|---|
| `channel` | Dins de `rss` | Agrupa la informació del canal i les seues entrades. |
| `title` | En `channel` o `item` | Dona un nom llegible al canal o a l'entrada. |
| `link` | En `channel` o `item` | Indica una URL absoluta del lloc o de la novetat. |
| `description` | En `channel` o `item` | Explica breument el canal o l'entrada. |
| `item` | Dins de `channel` | Representa una actualització individual. |
| `guid` | Dins de `item` | Identificador estable que permet reconéixer la mateixa entrada en consultes posteriors. |
| `pubDate` | Dins de `item` | Data de publicació amb zona horària. |

Segons l'[especificació RSS 2.0](https://www.rssboard.org/rss-specification), `rss` té un únic `channel`, amb `title`, `link` i `description` obligatoris. El canal pot tindre qualsevol nombre d'entrades. En cada `item`, cal almenys `title` o `description`; `link`, `guid` i `pubDate` són opcionals. En esta pràctica demanem els cinc camps de l'arbre per poder identificar, ordenar i visitar les novetats.

!!! tip "El feed complementa la web"
    En esta pràctica, el resum d'una entrada ajuda a decidir si interessa i la pàgina enllaçada conserva el contingut complet. Així, el feed és lleuger i cada URL continua tenint una funció clara.

## 2. RSS 2.0 i Atom 1.0

RSS 2.0 i Atom 1.0 resolen el mateix problema: distribuir actualitzacions perquè un lector les consumisca. Tenen vocabularis XML diferents: no es poden substituir els elements bàsics d'un format pels de l'altre.

| Aspecte | RSS 2.0 | Atom 1.0 |
|---|---|---|
| Arrel | `<rss version="2.0">` | `<feed xmlns="http://www.w3.org/2005/Atom">` |
| Contenidor | `channel` | `feed` |
| Entrada | `item` | `entry` |
| Enllaç | Text dins de `link` | Element `link` amb atribut `href` |
| Identificador | `guid` | `id` |
| Decisió en esta unitat | **El crearàs** | Només el reconeixeràs |

Atom 1.0 està definit per l'[RFC 4287](https://www.rfc-editor.org/rfc/rfc4287). Observa el namespace per defecte i la forma de l'enllaç; és suficient per identificar-lo, no cal copiar-lo ni transformar-lo en RSS:

```xml title="fragment Atom 1.0 per a reconeixement"
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <title>Novetats de TecnoRiu</title>
  <id>https://tecnoriu.example/feed.atom</id>
  <updated>2026-10-14T09:00:00Z</updated>
  <author><name>Equip TecnoRiu</name></author>
  <entry>
    <title>Guia de còpies de seguretat</title>
    <id>https://tecnoriu.example/novetats/guia-copies.html</id>
    <link href="https://tecnoriu.example/novetats/guia-copies.html" />
    <updated>2026-10-14T09:00:00Z</updated>
  </entry>
</feed>
```

!!! note "Vocabularis i extensions"
    Els elements bàsics de RSS 2.0 no pertanyen a cap namespace; `entry` i `updated` són elements Atom, no substituts de `item` i `pubDate`. RSS permet extensions definides en namespaces, incloent-hi elements Atom qualificats amb un prefix declarat. En esta pràctica no en necessitem: crearem RSS bàsic sense extensions.

## 3. Exemple guiat: `feed.xml` RSS 2.0

Construirem un canal de notícies fictícies. El domini `tecnoriu.example` és **explícitament didàctic**: `.example` està reservat per a exemples i estes URL no són publicacions reals. Per al teu feed, crea i publica les pàgines i substituïx estes adreces per les URL reals del teu propi lloc abans de publicar-lo.

Abans de copiar el fitxer, fixa't en les decisions:

1. La declaració XML indica `UTF-8`, com en les unitats anteriors.
2. L'arrel és `rss` i declara `version="2.0"`; conté un únic `channel`.
3. El `channel` descriu el canal complet. Cada `item` descriu només una notícia.
4. Cada `link` és una URL absoluta i cada `guid` repetix eixa mateixa URL amb `isPermaLink="true"`.
5. Les dates `pubDate` seguixen la forma de [RFC 822](https://www.rfc-editor.org/rfc/rfc822) i acaben en `GMT` per fer explícita la zona horària. Cada data i hora ha de ser possible, i el dia de la setmana ha de correspondre a la data escrita.
6. El text «Seguretat & continuïtat» escriu `&amp;`: en XML un ampersand literal no és vàlid.

```xml title="feed.xml"
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Novetats de TecnoRiu</title>
    <link>https://tecnoriu.example/</link>
    <description>Actualitzacions del portal didàctic de TecnoRiu.</description>

    <item>
      <title>Guia de còpies de seguretat</title>
      <link>https://tecnoriu.example/novetats/guia-copies.html</link>
      <description>Publicada una guia per revisar les còpies de seguretat.</description>
      <guid isPermaLink="true">https://tecnoriu.example/novetats/guia-copies.html</guid>
      <pubDate>Wed, 14 Oct 2026 09:00:00 GMT</pubDate>
    </item>

    <item>
      <title>Manteniment programat del portal</title>
      <link>https://tecnoriu.example/novetats/manteniment-octubre.html</link>
      <description>El portal estarà en manteniment el dissabte de matí.</description>
      <guid isPermaLink="true">https://tecnoriu.example/novetats/manteniment-octubre.html</guid>
      <pubDate>Tue, 13 Oct 2026 16:30:00 GMT</pubDate>
    </item>

    <item>
      <title>Recurs nou: Seguretat &amp; continuïtat</title>
      <link>https://tecnoriu.example/novetats/seguretat-continuitat.html</link>
      <description>Disponible un recurs inicial sobre continuïtat del servei.</description>
      <guid isPermaLink="true">https://tecnoriu.example/novetats/seguretat-continuitat.html</guid>
      <pubDate>Mon, 12 Oct 2026 08:15:00 GMT</pubDate>
    </item>
  </channel>
</rss>
```

### Identitat, adreces, dates i text XML

| Decisió | Raó tècnica | Comprova-la |
|---|---|---|
| `guid` estable | Un lector pot usar-lo per distingir una entrada nova d'una que ja coneix. Si el canvies, pot mostrar una duplicada. | No el reutilitzes en dos `item` ni el canvies després de publicar. |
| `isPermaLink="true"` i mateix valor que `link` | Declara que el `guid` és una URL permanent i evita dos identificadors per a la mateixa novetat. | Compara caràcter per caràcter els dos valors. |
| URL absoluta | Una URL com `novetats/guia.html` depén d'on la interprete el lector; `https://…` és inequívoca. | Totes les URL comencen per `https://`. |
| `pubDate` amb `GMT` | El lector pot ordenar entrades de llocs amb fusos horaris diferents. | Comprova data i hora, i consulta un calendari: el 14 d'octubre de 2026 és dimecres (`Wed`). |
| `&amp;` en text | `&` inicia una referència d'entitat en XML. | Escriu `Riu &amp; Fills`, no `Riu & Fills`. |

Són **decisions d'esta pràctica**, no obligacions generals de RSS: usem HTTPS, `GMT` i un `guid` igual al `link`. RSS admet altres esquemes d'URI en `link` i altres zones horàries conformes. Un `guid` opcional pot ser diferent de `link`; amb `isPermaLink="false"` no cal que siga una URL. Si s'omet l'atribut, el valor predeterminat és `true`. Tria identificadors permanents abans de publicar: canviar de domini després pot dificultar mantindre alhora el mateix `guid` i la igualtat amb `link`.

!!! warning "Un canvi aparentment innocent pot duplicar notícies"
    No uses la data de generació del feed com a `guid` i no regeneres identificadors quan edites una descripció. El `guid` identifica **la mateixa entrada** al llarg del temps; la seua estabilitat és més important que la seua aparença.

## 4. Publicar i fer localitzable el feed

### Prova local

Guarda el document amb el nom `feed.xml` dins de la carpeta del teu projecte. Durant l'edició pots obrir el fitxer directament amb un editor o passar-lo a les eines de comprovació. Esta prova local no simula totes les condicions d'una publicació: un lector remot necessita una URL accessible per HTTP o HTTPS.

### Lloc estàtic

Cada persona publica el seu propi feed en un lloc que puga gestionar, no en este lloc d'apunts. Les URL de TecnoRiu i `https://exemple-del-projecte.example/feed.xml` són **fictícies**: no servixen per comprovar publicació ni lectura remota. Segons el servei que tries, seguix les seues instruccions de publicació sense incloure dades personals ni credencials en els fitxers. Per publicar:

1. Tria la URL real HTTPS del teu lloc, incloent-hi qualsevol subcarpeta. Crea i publica la pàgina del canal i una pàgina HTML accessible per a cada notícia; substituïx els `link` ficticis per les seues URL absolutes reals. Comprova-les en un navegador, preferiblement sense sessió iniciada.
2. Abans de la primera publicació, assigna a cada `guid` la mateixa URL permanent que al seu `link`. Després conserva'l encara que corregisques el text de l'entrada.
3. Publica `feed.xml` entre els fitxers que el servidor distribuïx. Obri la URL real del feed en un navegador i comprova que retorna el XML, sense exigir inici de sessió al lector remot. Una URL privada de prova només serà accessible des dels entorns autoritzats i no complix l'objectiu de publicació accessible d'esta pràctica.
4. Afig un enllaç visible des de la pàgina de novetats i comprova'l en la versió publicada. El següent HTML és una **plantilla amb URL fictícia**: substituïx-la per la URL real del teu feed.

```html title="Enllaç visible al feed"
<p>
  <a href="https://exemple-del-projecte.example/feed.xml">
    Subscriu-te a les novetats (RSS)
  </a>
</p>
```

No copies una ruta com `/feed.xml` sense comprovar-la: comença en l'arrel del **domini**, no necessàriament en l'arrel del teu lloc. En un desplegament en subcarpeta podria ignorar el prefix del lloc. Per això la plantilla usa una URL absoluta. En esta pràctica, usa també URL absolutes dins del feed.

??? example "Una opció: publicar amb GitHub Pages"
    Pots usar GitHub Pages si disposes d'un compte i tens autorització per publicar-hi. És una opció, no un requisit. El lloc serà públic i, amb GitHub Free, el repositori també ha de ser públic. Abans revisa els fitxers, l'historial, el nom del compte i les metadades per evitar dades personals o credencials. GitHub indica que registra les adreces IP de les visites per seguretat: consulta la seua [informació sobre recollida de dades](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection). Si no pots usar un espai públic apropiat, consulta el professorat.

    1. Crea un repositori propi i puja a l'arrel de la branca `main` un `index.html`, el teu `feed.xml` i les pàgines HTML de les novetats; confirma els canvis amb un *commit*. Pots seguir la [guia oficial per afegir fitxers](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository). No uses este repositori d'apunts per publicar el teu feed.
    2. En **Settings → Pages**, selecciona **Deploy from a branch**, la branca `main` i la carpeta `/ (root)`, i guarda la configuració. Consulta les [instruccions oficials de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) si necessites crear o configurar el repositori.
    3. Després del desplegament, obri **Settings → Pages → Visit site** i copia la URL real. Habitualment, per a un lloc de projecte és `https://COMPTE.github.io/REPOSITORI/`; el nom del repositori forma part de la ruta.
    4. Substituïx les URL fictícies del feed i de l'enllaç visible per les URL reals, torna a publicar els fitxers modificats i espera el desplegament. Obri `feed.xml` i cada pàgina des d'una finestra sense sessió. Les comprovacions del validador i del lector continuen en la secció 5.

Alguns lectors també detecten un feed si l'HTML publica un enllaç d'autodescobriment al `head`:

```html title="Autodescobriment RSS en HTML"
<link rel="alternate"
      type="application/rss+xml"
      title="Novetats de TecnoRiu"
      href="https://exemple-del-projecte.example/feed.xml">
```

La URL d'este fragment també és fictícia i s'ha de substituir. L'autodescobriment és una opció addicional, no substituïx l'enllaç visible. Si el vols usar, incorpora'l conscientment al `head` del teu lloc i comprova el HTML publicat.

### Contingència provisional per problemes tècnics

Si un problema tècnic impedix publicar o fer alguna comprovació, prepara provisionalment el feed i les pàgines HTML en local amb contingut fictici i consulta el professorat. Usa URL previstes sota `.example` i identifica-les com a simulades; no afirmes que conduïxen a les pàgines locals. Comprova el XML en local i, si hi ha connexió i el contingut pot eixir del centre, enganxa'l al validador W3C. Si tens un servidor local i un lector que accepte la seua URL, pots provar-hi el consum local; això no equival a una prova remota. Registra el problema i deixa pendents la publicació, les URL reals, la comprovació dels enllaços públics i les proves remotes no fetes. Quan es resolga, substituïx les URL simulades, publica i completa les comprovacions.

## 5. Comprovació en tres nivells

Les tres comprovacions responen preguntes diferents. Una no reemplaça les altres.

| Nivell | Pregunta | Eina o acció | Resultat esperat |
|---|---|---|---|
| 1. XML local | El fitxer és ben format? | `xmllint --nonet --noout feed.xml` | Sense eixida d'error i codi d'eixida 0. |
| 2. Estructura de feed | RSS o Atom complix les regles del format? | [W3C Feed Validation Service](https://validator.w3.org/feed/) | Informe sense errors que impedisquen interpretar el feed. |
| 3. Consum | Què mostra un lector en consultar i actualitzar el feed? | [RSS Guard](https://github.com/martinrotter/rssguard) o un altre lector disponible | En l'exemple, tres entrades; registra també què ocorre després d'una edició. |

### 1. Bona formació local amb `xmllint`

Si `xmllint` està disponible en el teu equip, executa des de la carpeta que conté `feed.xml`:

```console
xmllint --nonet --noout feed.xml
```

`--noout` evita imprimir el document. En versions anteriors a libxml2 2.15, `--nonet` evita obtindre DTD o entitats per Internet; a partir de la 2.15 no té efecte, segons el [manual actual de xmllint](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html). Consulta la versió amb `xmllint --version` i el manual de la teua instal·lació. No és una barrera general de seguretat: usa fitxers fiables, sense DTD ni entitats externes, com els exemples d'esta unitat.

Esta ordre comprova **bona formació local**, no valida que els elements RSS siguen adequats. Si l'eina no està disponible al teu entorn, consulta el professorat o usa un parser XML acordat: no cal instal·lar res seguint instruccions no verificades.

### 2. Estructura amb el validador W3C

El [W3C Feed Validation Service](https://validator.w3.org/feed/) permet introduir directament el contingut del feed o la URL ja publicada, i valida estructures RSS i Atom. És un servei gratuït i el seu programari és obert: [W3C feedvalidator a GitHub](https://github.com/w3c/feedvalidator). Revisa els errors abans que els avisos; un avís pot indicar una millora, però cal llegir-ne el missatge i el context.

Per exemple, l'avís `MissingAtomSelfLink` recomana un enllaç `atom:link` amb `rel="self"` per millorar la interoperabilitat. És una **recomanació opcional**, no un error de RSS 2.0: no cal afegir eixa extensió en esta pràctica. Anota el resultat del validador i els avisos rellevants; si no pots usar-lo, registra la comprovació com a pendent i explica per què.

!!! warning "No envies contingut privat a un validador web"
    Usa el servei només amb feeds públics o dades fictícies. No hi enganxes credencials, dades personals, URL internes ni contingut que encara no puga eixir del centre. Abans, comprova la bona formació en local amb `xmllint` o amb el parser XML acordat.

### 3. Lectura amb RSS Guard

[RSS Guard](https://github.com/martinrotter/rssguard) és el lector de prova recomanat en esta proposta: és gratuït, està publicat amb llicència GPL-3.0 i oferix paquets per a macOS, Windows i Linux segons el seu projecte oficial. No és un requisit universal: pots usar un altre lector acordat si permet comprovar les mateixes evidències. Afig la URL publicada del teu feed i actualitza'l. Comprova el nombre i els títols de les entrades i obri cadascun dels seus enllaços: han de conduir a la pàgina publicada corresponent.

Per observar la identitat d'una entrada, fes esta prova amb un feed que controles i un lector que hi puga accedir:

1. Anota el lector i la versió, la URL, el nombre d'entrades i el `guid` i la descripció d'una entrada. Actualitza el lector i registra què mostra.
2. Canvia només la `description` d'eixa entrada en `feed.xml`, sense alterar el `guid`, i torna a publicar el fitxer a la mateixa URL. Comprova que la URL retorna el XML modificat.
3. Actualitza el lector una altra vegada i anota si mostra el resum modificat, conserva l'anterior o crea una entrada duplicada. Compara el `guid` abans i després.

Un `guid` estable ajuda a reconéixer la mateixa entrada, però els lectors poden gestionar les edicions, la memòria cau i els duplicats de manera diferent. Si no tens accés a un lector, compara els dos fitxers localment i deixa l'observació en lector pendent.

!!! note "Registre mínim de proves"
    Anota data, URL o fitxer comprovat, eina, resultat i correcció si n'hi ha hagut. Això permet distingir «el fitxer pareix correcte» de «s'ha comprovat en tres contextos diferents».

## Diagnòstic: del símptoma a la causa

Corregix una causa cada vegada i repetix el nivell de comprovació que l'ha detectada. El missatge sol indicar una línia pròxima al problema; revisa també la línia anterior.

| Símptoma | Causa freqüent | Estratègia de diagnòstic |
|---|---|---|
| `EntityRef: expecting ';'` en `xmllint` | Hi ha un `&` sense escapar. | Canvia'l per `&amp;` si forma part del text; després torna a executar la comprovació local. |
| `Opening and ending tag mismatch` | Falta un tancament o l'orde de tancament és incorrecte. | Indenta el bloc de l'`item` i comprova que cada etiqueta es tanca abans que el seu pare. |
| El validador rebutja l'arrel o la versió | S'ha escrit `rss` sense `version="2.0"` o s'han barrejat elements Atom. | Compara arrel, `channel` i `item` amb l'exemple guiat; no pegues fragments d'un altre format. |
| El lector mostra dos vegades la mateixa notícia | Dos elements tenen `guid` diferents per a la mateixa pàgina, o un `guid` ha canviat. | Conserva un `guid` estable per entrada i, en esta pràctica, fes-lo igual al seu `link`. |
| L'enllaç funciona localment però no en el lector | La destinació és fictícia, relativa o inaccessible des del lector. | Usa la URL absoluta real de la pàgina i comprova tant eixa URL com la del feed des de l'entorn del lector. |
| El validador rebutja una data o el lector l'ordena de manera inesperada | Falta el fus horari, la forma no és conforme a RSS, la data o l'hora és impossible o el dia de la setmana no correspon. | Revisa la forma `Tue, 13 Oct 2026 16:30:00 GMT`, comprova data i hora i contrasta el dia de la setmana amb un calendari. Repetix la validació i registra el resultat; si no pots fer-la, anota-la com a pendent. |
| El lector no detecta el feed des de la web | No hi ha enllaç visible o l'autodescobriment no està realment en el HTML publicat. | Obri la pàgina publicada, seguix l'enllaç RSS i, si uses `rel="alternate"`, inspecciona el `head` generat. |

## Pràctica graduada

### 1. Identifica les parts d'un feed

**Objectiu:** relacionar cada dada amb el seu contenidor RSS.

**Punt de partida:** l'exemple `feed.xml` de la secció anterior.

1. Copia l'arbre de `rss`, `channel` i `item` en un document de text.
2. Marca quins elements només apareixen una vegada per canal i quins es repetixen per notícia.
3. Explica amb una frase per què `guid` pertany a un `item` i no a `channel`.

**Resultat observable:** l'arbre mostra un `channel` i tres `item`; `guid` queda dins de cada entrada.

**Criteris d'èxit:**

- [ ] He distingit metadades del canal de dades d'una notícia.
- [ ] He indicat que `item` és repetible.
- [ ] He explicat la funció d'identificació estable de `guid`.

### 2. Escriu i comprova dos entrades

**Objectiu:** aplicar URL absolutes, dates i escapament XML en un RSS propi.

**Punt de partida:** crea individualment una carpeta amb `feed.xml` per a un projecte fictici propi. Pots començar amb una URL base provisional sota `.example`; en la pràctica següent la substituiràs per la URL real del teu lloc.

1. Crea un RSS 2.0 amb `channel`, `title`, `link` i `description`.
2. Afig dos `item`, cadascun amb els cinc elements de l'exemple: `title`, `link`, `description`, `guid` i `pubDate`.
3. Fes que en cada entrada `guid isPermaLink="true"` siga exactament igual a `link`.
4. Inclou un `&` en un títol o una descripció i escriu-lo de manera correcta per a XML.
5. Escriu dates i hores possibles amb `GMT` i comprova en un calendari que el dia de la setmana coincidix amb cada data.
6. Executa `xmllint --nonet --noout feed.xml` si l'eina està disponible i anota el resultat. Quan pugues, comprova també el feed amb el validador W3C i registra'n el resultat; si no pots, indica que està pendent i per què.

**Resultat observable:** el parser accepta el fitxer i hi ha dos enllaços absoluts diferents amb dos `guid` diferents.

**Criteris d'èxit:**

- [ ] L'arrel és `<rss version="2.0">` i conté un únic `channel`.
- [ ] Cada entrada té una data i hora possibles amb `GMT`, un dia de la setmana coherent i un identificador estable.
- [ ] L'ampersand s'ha escrit com `&amp;`.
- [ ] He registrat el resultat del validador de feeds o he indicat que està pendent i per què.

### 3. Publica i observa el consum

**Objectiu:** diferenciar que un XML siga ben format de comprovar que es pot consumir com a feed.

**Punt de partida:** el feed de la pràctica 2 ja és ben format.

1. En el teu lloc accessible, publica la pàgina del canal i les pàgines de les dos novetats fictícies. Substituïx totes les URL fictícies del feed per les URL absolutes reals corresponents, assigna els `guid` iguals als `link` i publica `feed.xml`.
2. Afig un enllaç visible cap al feed des de la pàgina de novetats.
3. Envia la URL pública del teu feed al W3C Feed Validation Service o enganxa-hi el XML fictici obtingut de la URL publicada. Anota errors o avisos rellevants.
4. Afig la URL publicada del teu feed a RSS Guard o a un altre lector acordat. Comprova les dos entrades i obri des del lector cada enllaç a la pàgina corresponent. Prova l'edició de la descripció sense canviar el `guid` segons la secció 5.

**Resultat observable:** una persona pot obrir l'enllaç visible i les pàgines de les dos entrades; el registre recull el resultat del validador i el comportament observat en el lector abans i després de l'edició.

Si un problema tècnic impedix la publicació o alguna prova, aplica provisionalment la contingència local de la secció 4 i deixa constància del problema i de les comprovacions pendents. Enganxar el contingut al validador no demostra que el feed estiga publicat ni que un lector hi puga accedir. No presentes la simulació com una publicació real.

**Criteris d'èxit:**

- [ ] He publicat el meu feed i les dos pàgines, i he comprovat les URL reals sense iniciar sessió.
- [ ] He registrat les comprovacions XML, del validador i del lector, inclosa la prova d'edició.
- [ ] He diferenciat un error d'estructura d'un problema de publicació o visualització.
- [ ] L'enllaç visible no depén únicament de l'autodescobriment.

## Minirepte: canal individual de novetats

**Objectiu:** publicar individualment un canal RSS 2.0 útil per a informar de canvis d'un lloc estàtic propi.

**Punt de partida:** les decisions, l'exemple guiat i les comprovacions de les pràctiques.

**Fitxers o evidències esperades:**

```text
feed.xml
pàgina del canal i pàgines HTML de les novetats
enllaç visible des de la pàgina de novetats
registre-proves-feed.txt o apartat equivalent
```

Crea i publica al teu lloc un feed amb **tres o més** novetats fictícies del teu projecte. Publica també una pàgina HTML per a cada novetat. Cada entrada ha de tindre un títol, una descripció breu, un `link` amb la URL absoluta real de la pàgina publicada, un `guid` permanent igual al `link` i una `pubDate` amb data i hora possibles, dia de la setmana coherent i `GMT`. Substituïx totes les URL `.example` dels exemples per les del teu lloc. Contrasta cada dia amb un calendari. Inclou almenys un text que necessite `&amp;` o `&lt;`; no inclogues dades personals ni credencials.

En el registre de proves, anota les URL reals del feed i de les pàgines i documenta els tres nivells: bona formació amb l'eina disponible, resultat del W3C Feed Validation Service sobre la URL pública o el XML obtingut d'ella, i observació del feed publicat en RSS Guard o un lector alternatiu acordat, incloent-hi la prova de canvi de descripció. Comprova l'enllaç visible i cada pàgina en un navegador sense sessió; obri també cada entrada des del lector i verifica que arriba a la pàgina corresponent. Si un problema tècnic t'impedix publicar o fer alguna prova, aplica provisionalment la contingència local, explica què falta i per què, i no afirmes que un lector remot l'ha consumit.

**Criteris d'èxit:**

- [ ] El document és RSS 2.0 ben format, amb un `channel` i almenys tres `item`.
- [ ] Cada `guid isPermaLink="true"` és estable, únic i igual al `link` de la seua entrada.
- [ ] Totes les URL dins del feed són absolutes i reals; cada `link` d'entrada obri la seua pàgina publicada.
- [ ] Les dates i hores són possibles, acaben en `GMT` i el dia de la setmana correspon a cada data.
- [ ] El meu lloc oferix un enllaç visible cap al `feed.xml` publicat.
- [ ] El registre separa les comprovacions locals, les del validador i les del lector sobre el feed publicat, inclosa l'obertura de cada entrada.

### Del minirepte al Repte 2

Este minirepte de tres entrades és una preparació del [Repte 2. Canal de novetats](../reptes/index.md#repte-2-canal-de-novetats), no el substituïx. Amplia individualment el teu treball a **quatre novetats** fictícies d'un catàleg, cadascuna amb títol i `link` absolut a la seua pàgina pròpia publicada. Incorpora un enllaç al feed **des de la portada**, comprova les URL, la validació i el lector, i escriu una estratègia per evitar duplicats futurs. Conserva el registre i revisa tots els criteris del repte. Si un problema tècnic obliga a una simulació local provisional, identifica-la i deixa pendent la publicació i les proves remotes: no demostra que les pàgines siguen accessibles públicament.

## Autoavaluació

Intenta respondre abans de desplegar cada solució.

1. Quina diferència hi ha entre `channel` i `item` en RSS 2.0?

    ??? success "Solució"
        `channel` descriu el feed complet, mentre que cada `item` descriu una actualització concreta i es pot repetir.

2. Per què convé mantindre el mateix `guid` si només corregeixes una errada tipogràfica de la descripció?

    ??? success "Solució"
        Perquè el `guid` identifica l'entrada al llarg del temps. Si canvia, un lector pot interpretar la correcció com una entrada nova i duplicar-la.

3. És suficient que `xmllint --nonet --noout feed.xml` no mostre errors?

    ??? success "Solució"
        No. Només confirma la bona formació XML local. Encara cal comprovar l'estructura RSS amb un validador i el consum amb un lector.

4. Quin error hi ha en esta URL dins d'un `item`? `<link>novetats/guia.html</link>`

    ??? success "Solució"
        És relativa. RSS exigix un esquema d'URI en `link`; en esta pràctica usem una URL absoluta HTTPS, per exemple `https://tecnoriu.example/novetats/guia.html`, fictícia fins que se substituïsca per una real.

5. Com escriuries el títol `Riu & Fills` en XML?

    ??? success "Solució"
        `Riu &amp; Fills`, perquè l'ampersand té un significat especial en XML.

6. Has de crear Atom 1.0 en esta unitat?

    ??? success "Solució"
        No. Atom 1.0 només es reconeix i es compara; el format de producció de la pràctica és RSS 2.0.

## Resum operatiu i recursos

**Decidix les novetats fictícies → publica les teues pàgines → assigna URL reals i `guid` estables → escriu i publica RSS 2.0 amb un enllaç visible → comprova XML, estructura i lectura.**

- En el nostre exemple, el feed distribuïx resums i el lloc web conserva el contingut complet.
- RSS 2.0 usa `rss` → `channel` → `item`; Atom 1.0 usa un vocabulari diferent i ací només es reconeix.
- En esta pràctica, URL HTTPS absolutes, `guid` estables i dates amb `GMT` reduïxen ambigüitats; no garantixen un comportament idèntic en tots els lectors.
- `xmllint` comprova bona formació local; el W3C Feed Validation Service comprova RSS/Atom; un lector comprova el consum efectiu.
- L'autodescobriment pot ajudar, però no substituïx un enllaç visible ni s'ha de donar per configurat automàticament.

### Recursos per continuar

- [RSS 2.0 Specification](https://www.rssboard.org/rss-specification): especificació de referència del format creat en esta unitat.
- [RFC 4287: The Atom Syndication Format](https://www.rfc-editor.org/rfc/rfc4287): referència d'Atom 1.0, format que només comparem.
- [RFC 822: Standard for the Format of ARPA Internet Text Messages](https://www.rfc-editor.org/rfc/rfc822): referència de la forma de data indicada per RSS, amb l'excepció d'anys de quatre xifres que admet l'especificació RSS.
- [W3C Feed Validation Service](https://validator.w3.org/feed/): validació de feeds RSS i Atom per contingut directe o URL publicada.
- [W3C feedvalidator](https://github.com/w3c/feedvalidator): codi obert del validador.
- [RSS Guard](https://github.com/martinrotter/rssguard): lector recomanat per a la prova manual, amb informació de llicència i paquets al projecte oficial.
- [Unitat 3: XML i espais de noms](03-xml.md): recordatori sobre bona formació, URL com a identificadors i escapament XML.
