# 8. Consulta i emmagatzematge de dades XML

En esta unitat, de **dos setmanes orientatives**, prepararàs una col·lecció de catàlegs de TecnoRiu i un informe reproduïble. És una proposta metodològica, no una temporalització oficial. La correspondència amb **RA6** és una referència docent provisional de l'[itinerari](index.md), no una citació normativa ni una definició de criteris d'avaluació.

Partim d'XML i namespaces, de l'[XSD de la unitat 4](04-validacio-xml.md#lesquema-complet) i de XPath de la [unitat 5](05-xpath-xslt.md). Se suposa que saps guardar fitxers UTF-8 i executar ordres locals. Ací avançarem de XPath 1.0 a XQuery 3.1; no cal conéixer XQuery prèviament.

Una possible distribució és dedicar la primera setmana a la validació, la comparació i SQLite, i la segona a BaseX, XQuery i l'informe. El ritme concret depén del laboratori.

## Propòsit i resultats observables

En acabar podràs:

- [ ] comparar emmagatzematge XML natiu i híbrid segons consulta, volum, interoperabilitat i integració;
- [ ] guardar XML com a text en SQLite, confirmar la transacció i recuperar-lo en un procés nou;
- [ ] generar XML amb un serialitzador a partir de files relacionals;
- [ ] validar dos documents, importar-los a BaseX i comprovar que persistixen;
- [ ] consultar la col·lecció amb XQuery, exportar documents i documentar els resultats;
- [ ] justificar una elecció tècnica i reconéixer els límits de validació i de fidelitat.

## Activació: un fitxer o una col·lecció?

TecnoRiu rep catàlegs de diferents campanyes. Necessita conservar-los després de tancar l'aplicació, localitzar els productes disponibles del conjunt de catàlegs i intercanviar-los amb altres sistemes. **Persistència** vol dir que les dades continuen disponibles després d'acabar el procés que les ha escrit; no implica còpia de seguretat, recuperació davant de fallades ni conservació eterna.

Si guardem cada XML en una columna de text, pot SQLite buscar directament els elements `producte`? I si importem un document a un gestor XML, queda automàticament validat contra el nostre XSD? Comprova les respostes al llarg de la unitat.

## 1. Triar on guardar les dades

Un gestor **natiu XML** tracta els documents com a arbres XML i ofereix operacions sobre els seus nodes. Un enfocament **híbrid** combina dades relacionals i XML en un sistema de propòsit general: el suport real pot anar des d'una columna de text fins a tipus XML, consultes i índexs específics, segons el producte.

| Aspecte | Natiu XML: BaseX | Híbrid: relacional amb XML |
|---|---|---|
| Consulta | XPath/XQuery sobre documents i col·leccions. | Depén del gestor: SQLite amb `TEXT` no té consulta XML nativa; cal analitzar el text en l'aplicació. Altres gestors poden oferir-ne. |
| Volum | Pot indexar contingut XML; rendiment i memòria depenen de dades, índexs i consultes. | Les files i índexs SQL són útils per a dades tabulars; un XML gran en `TEXT` pot obligar a llegir i analitzar el document complet. |
| Integració | Convenient si els documents XML i XQuery són centrals. | Convenient si l'aplicació ja usa SQL i necessita relacionar XML amb altres files. |
| Interoperabilitat | Importa i serialitza XML; les funcions pròpies del gestor no són universals. | SQL és un llenguatge de consulta estàndard, però els tipus i les funcions per a treballar amb XML varien entre gestors. |

No hi ha guanyador universal: mesura amb dades, consultes i concurrència reals. SQLite és l'exemple mínim de text, no representa totes les capacitats XML dels sistemes relacionals.

## 2. Preparar i validar les fonts

Crea una carpeta personal de pràctica i treballa-hi des d'un terminal. Copia el **`cataleg.xml` complet de l'[exemple guiat de la unitat 5](05-xpath-xslt.md#3-exemple-guiat-informe-html-del-cataleg)** i l'[esquema complet de la unitat 4](04-validacio-xml.md#lesquema-complet) com a `cataleg.xsd`. No uses el catàleg d'exemple de la unitat 4: allí `TR-205` està en USD. La font d'esta pràctica té `TR-101` 39.90 EUR disponible, `TR-205` 29.50 EUR no disponible i `TR-310` 49.00 EUR disponible.

Guarda este segon document, propi de la pràctica, com a `cataleg-hivern.xml` en la mateixa carpeta:

```xml title="cataleg-hivern.xml"
<?xml version="1.0" encoding="UTF-8"?>
<cataleg xmlns="https://tecnoriu.example/ns/cataleg"
         xmlns:dc="http://purl.org/dc/terms/">
  <dc:title>Catàleg d'hivern de TecnoRiu</dc:title>
  <dc:creator>TecnoRiu</dc:creator>
  <dc:language>ca</dc:language>
  <producte codi="TR-410">
    <nom>Hub USB &amp; HDMI</nom>
    <preu moneda="EUR">19.90</preu>
    <disponible>sí</disponible>
  </producte>
</cataleg>
```

Amb `xmllint` instal·lat, executa des de la carpeta de treball:

```console
xmllint --nonet --noout --schema cataleg.xsd cataleg.xml
xmllint --nonet --noout --schema cataleg.xsd cataleg-hivern.xml
```

Les dos ordres han d'acabar sense error i indicar `validates`. **Importar no és validar**: repetix la validació abans de cada càrrega després de modificar una font. Usa només XML i XSD locals de confiança, sense DTD ni entitats externes; `--nonet` no restringix l'accés a fitxers locals i, en versions recents de libxml2, pot no tindre efecte.

L'XSD original comprova estructura i tipus, però no la unicitat dels codis, els noms concrets de les tres metadades Dublin Core ni que totes les monedes siguen iguals. Prova-ho en una **còpia**: canvia el codi del segon producte de `cataleg.xml` a `TR-101`, guarda-la com `duplicat.xml` i valida-la amb la mateixa ordre substituint el nom. Valida malgrat el duplicat. L'extensió opcional `xs:key` de la unitat 5 actua dins d'un document; tampoc garantix unicitat entre documents de la col·lecció. Comprova els codis entre documents i les monedes per separat abans de l'informe.

## 3. XML i dades relacionals amb SQLite

SQLite és una base de dades relacional local integrada en Python mitjançant `sqlite3`. Un fitxer `.sqlite` conserva taules en disc. La columna `TEXT` següent guarda una cadena XML: SQLite **no** valida l'XSD ni interpreta els nodes XML. Fem servir paràmetres `?`, no concatenació de valors SQL.

Els exemples usen **UPSERT**, la sintaxi `ON CONFLICT ... DO UPDATE` que inserix una fila o actualitza la que té la mateixa clau. Cal SQLite **3.24.0 o posterior**. Comprova la versió de la biblioteca que usa el teu Python, que pot ser distinta de la de l'ordre `sqlite3` del sistema:

```console
python3 -c 'import sqlite3; print(sqlite3.sqlite_version)'
```

Si és anterior a 3.24.0, demana al professorat un Python enllaçat amb una versió compatible de SQLite i repetix la comprovació abans de continuar. No modifiques biblioteques del sistema pel teu compte.

En els dos programes d'escriptura, `desa.py` i `genera.py`, obrim explícitament la transacció amb `BEGIN`, **abans** de `CREATE TABLE`. El bloc `with conn` confirma les operacions d'eixa transacció si acaba sense errors; si una excepció ix del bloc, les desfà, inclosa la creació de la taula si s'ha fet en eixa transacció. La connexió es tanca en `finally`.

Sense `BEGIN`, no s'ha de suposar que `CREATE TABLE` inicia automàticament la mateixa transacció que l'`INSERT` amb el control per defecte de Python.

### Guardar i recuperar en processos diferents

Guarda el programa següent com a `desa.py`. Crea la seua taula si no existix i substituïx només la fila identificada per `cataleg-tardor`. No uses un fitxer de base de dades alié.

```python title="desa.py"
from pathlib import Path
import sqlite3

xml = Path("cataleg.xml").read_text(encoding="utf-8")
conn = sqlite3.connect("practica.sqlite")
try:
    with conn:
        conn.execute("BEGIN")
        conn.execute(
            "CREATE TABLE IF NOT EXISTS documents "
            "(id TEXT PRIMARY KEY, xml TEXT NOT NULL)"
        )
        conn.execute(
            "INSERT INTO documents (id, xml) VALUES (?, ?) "
            "ON CONFLICT(id) DO UPDATE SET xml = excluded.xml",
            ("cataleg-tardor", xml),
        )
    print("Transacció confirmada")
finally:
    conn.close()
```

Ara guarda un segon programa com a `recupera.py`. Obrirà de nou la base, buscarà la fila amb SQL parametritzat i interpretarà el text **de confiança** amb `xml.etree.ElementTree`:

```python title="recupera.py"
import sqlite3
import xml.etree.ElementTree as ET

conn = sqlite3.connect("practica.sqlite")
try:
    fila = conn.execute(
        "SELECT xml FROM documents WHERE id = ?", ("cataleg-tardor",)
    ).fetchone()
finally:
    conn.close()

if fila is None:
    raise SystemExit("No s'ha trobat el document")
arrel = ET.fromstring(fila[0])
ns = {"c": "https://tecnoriu.example/ns/cataleg"}
productes = arrel.findall("c:producte", ns)
print("Productes:", len(productes))
print("Codis:", ", ".join(p.attrib["codi"] for p in productes))
```

```console
python3 desa.py
python3 recupera.py
```

El primer procés mostra `Transacció confirmada` i acaba; el segon mostra `Productes: 3` i `Codis: TR-101, TR-205, TR-310`. Torna a executar el segon: les dades continuen en disc. L'anàlisi XML ocorre en Python, **després** del `SELECT`, no en SQL. `ElementTree` no valida XSD; per a XML no fiable cal una política de seguretat i un parser adequat al risc, no assumir que este exemple és suficient.

### Generar XML des de files

No confongues guardar un document complet amb generar-ne un altre a partir de dades tabulars. Este programa crea una taula de demostració independent, inserix dos files i construïx `productes-generats.xml` a partir d'un `SELECT`. El serialitzador escapa `&` com `&amp;` automàticament; no concatenem etiquetes amb valors.

```python title="genera.py"
import sqlite3
import xml.etree.ElementTree as ET

conn = sqlite3.connect("practica.sqlite")
try:
    with conn:
        conn.execute("BEGIN")
        conn.execute(
            "CREATE TABLE IF NOT EXISTS productes "
            "(codi TEXT PRIMARY KEY, nom TEXT NOT NULL)"
        )
        conn.executemany(
            "INSERT INTO productes (codi, nom) VALUES (?, ?) "
            "ON CONFLICT(codi) DO UPDATE SET nom = excluded.nom",
            [
                ("TR-101", "Teclat compacte"),
                ("TR-410", "Hub USB & HDMI"),
            ],
        )
    files = conn.execute(
        "SELECT codi, nom FROM productes ORDER BY codi"
    ).fetchall()
finally:
    conn.close()

arrel = ET.Element("productes")
for codi, nom in files:
    producte = ET.SubElement(arrel, "producte", {"codi": codi})
    ET.SubElement(producte, "nom").text = nom
ET.ElementTree(arrel).write(
    "productes-generats.xml", encoding="utf-8", xml_declaration=True
)
print("Files exportades:", len(files))
```

```console
python3 genera.py
xmllint --nonet --noout productes-generats.xml
```

En una base de pràctica nova s'obtenen dos files, `TR-101` i `TR-410`; el fitxer conté `Hub USB &amp; HDMI`. És XML ben format, però **no** és un catàleg conforme a l'XSD: no té el namespace, les metadades ni tots els camps. Si la taula ja conté altres files, també s'exporten. Transformar a files pot perdre estructura, metadades, comentaris i orde; una serialització pot canviar prefixos, espais o declaració. Ni esta generació ni BaseX prometen fidelitat byte a byte. Si és imprescindible conservar els bytes originals, cal guardar-los separadament com a dades binàries i comprovar-ne la integritat.

## 4. BaseX local: una col·lecció persistent

BaseX és un gestor XML real amb XQuery. Una **col·lecció** és un conjunt de documents que podem consultar conjuntament; en esta pràctica els dos recursos XML viuen en una mateixa base BaseX. No instal·lem res en MkDocs ni iniciem un servidor, Docker o serveis de xarxa: usem el motor local dins de cada procés Java.

### Preparació del laboratori

Les ordres següents són per a terminal **macOS/Linux**. La barra `\` al final d'una línia continua la mateixa ordre en la línia següent: copia-les juntes i no afiges espais després de la barra. En Windows, demana al professorat un entorn equivalent o l'adaptació de rutes i variables: no assumisques que estes ordres de shell funcionen en PowerShell. Necessites Python 3, `xmllint`, Java 21 o posterior i BaseX 13.2. Consulta la [instal·lació oficial de BaseX](https://docs.basex.org/main/Startup), descarrega [BaseX132.zip](https://files.basex.org/releases/13.2/BaseX132.zip) i descomprimix-lo en una carpeta d'eines pròpia; instal·la un [JDK 21 d'Adoptium](https://adoptium.net/temurin/releases/) si no tens Java adequat. Localitza el fitxer `BaseX.jar` dins de la carpeta `basex` descomprimida.

En el terminal, des de la carpeta personal de pràctica, assigna a `BASEX_JAR` la **ruta absoluta real** del teu `BaseX.jar`. Per exemple, si l'has descomprimit en `eines/basex` dins de la teua carpeta personal:

```console
export BASEX_JAR="$HOME/eines/basex/BaseX.jar"
export BASEX_HOME="$PWD/dades-basex"
mkdir -p "$BASEX_HOME"
java -version
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c INFO
```

Adapta la primera ruta si cal. `java -version` ha d'indicar 21 o posterior; en `INFO`, comprova BaseX **13.2**. La propietat `org.basex.path` aïlla configuració i dades en la carpeta persistent de pràctica; conserva-la i usa sempre la mateixa ruta absoluta. Si canvies de terminal, torna a definir les variables des de la mateixa carpeta. No poses dades personals en les fonts ni en el registre.

!!! warning "Protegix les bases existents"
    `CREATE DB` **sobreescriu** una base del mateix nom. Usa una carpeta `dades-basex` nova i exclusivament personal; no apuntes mai a una instal·lació compartida ni a dades alienes. Abans de crear, comprova amb `LIST` que `tecnoriu_practica` no existix. Si ja existix, **no executes CREATE**: conserva-la i consulta el professorat o comença en una altra carpeta personal nova. No esborres bases alienes. No executes simultàniament GUI, altres processos d'escriptura ni altres accessos mentre s'escriu en esta base embeguda; cada ordre següent ha d'acabar abans de la següent.

### Crear, importar i reobrir

Primer llista les bases de la carpeta aïllada:

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c LIST
```

Només si `tecnoriu_practica` no figura en la llista, crea-la **una vegada**:

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c 'CREATE DB tecnoriu_practica'
```

Valida les fonts com en l'apartat 2 i, en un procés nou, obri la base i importa-les. `PUT` associa cada fitxer a una ruta de recurs i substituïx el contingut anterior d'eixa ruta; fixem explícitament `REPLACE` per fer repetible la càrrega. Això reemplaça els dos recursos indicats: conserva les fonts originals i no ho faces sobre recursos que no siguen teus.

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX \
  -c 'OPEN tecnoriu_practica' \
  -c 'SET REPLACE true' \
  -c 'PUT cataleg.xml cataleg.xml' \
  -c 'PUT cataleg-hivern.xml cataleg-hivern.xml'
```

Repetir esta ordre no ha d'afegir còpies. En un **altre procés**, comprova els recursos persistits:

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c 'LIST tecnoriu_practica'
```

La llista ha d'incloure exactament `cataleg.xml` i `cataleg-hivern.xml`, de tipus XML. Si no apareixen, comprova carpeta, nom de base i `BASEX_HOME`. `PUT` analitza XML ben format però no aplica automàticament el nostre XSD. Els fitxers d'entrada d'estes ordres tenen noms sense espais i són relatius a la carpeta actual.

## 5. De XPath a XQuery: informe de la col·lecció

XQuery 3.1 amplia les expressions XPath amb variables i construcció de resultats. Una expressió **FLWOR** combina `for` (recorre), `let` (assigna), `where` (filtra), `order by` (ordena) i `return` (produïx resultats). En la consulta següent, `db:get` és una funció **específica de BaseX** que obri tots els documents de la base; `collection()` és una funció estàndard, però la identificació i configuració de col·leccions depén del processador. No suposem que la mateixa URI o `db:get` funcionen en un altre gestor.

Guarda `consulta.xq` en UTF-8:

En `c:preu ! xs:decimal(.)`, l'operador de mapatge simple `!` aplica l'expressió de la dreta a cada node de l'esquerra. El punt `.` representa el preu actual. Així, `sum()` rep els preus ja convertits a nombres decimals.

```xquery title="consulta.xq"
xquery version "3.1";
declare namespace c = "https://tecnoriu.example/ns/cataleg";

let $productes := db:get("tecnoriu_practica")/c:cataleg/c:producte
let $disponibles := $productes[
  c:disponible = "sí" and c:preu/@moneda = "EUR"
]
return
  <informe>
    <documents>{count(db:get("tecnoriu_practica"))}</documents>
    <quantitat>{count($disponibles)}</quantitat>
    <total moneda="EUR">{sum($disponibles/c:preu ! xs:decimal(.))}</total>
    <productes>{
      for $p in $disponibles
      let $preu := xs:decimal($p/c:preu)
      where $preu >= 0
      order by $preu descending, string($p/@codi) ascending
      return <producte codi="{$p/@codi}" preu="{$preu}"/>
    }</productes>
  </informe>
```

El prefix local `c` identifica els elements de TecnoRiu; `@codi` i `@moneda` no tenen namespace. El filtre selecciona només disponibles en EUR; `xs:decimal` evita usar coma flotant per a esta suma. `order by` ordena per preu descendent i, en empat, per codi. La condició `where` reafirma el preu no negatiu exigit per l'XSD: com que ja hem validat, la llista i el total usen el mateix conjunt. Si canvies el filtre `where`, aplica la mateixa condició també a `$disponibles` abans de calcular recompte i suma. No sumes monedes diferents: filtra-les o genera un total separat per moneda.

Executa en un procés nou i guarda l'informe, que té una única arrel XML. La redirecció crea `informe.xml` o en reemplaça el contingut: assegura't que és un fitxer de pràctica propi.

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -Q consulta.xq > informe.xml
xmllint --nonet --noout informe.xml
```

Obri `informe.xml`: ha d'indicar **2 documents, 3 productes i 108.8 EUR**, amb `TR-310` (49), `TR-101` (39.9) i `TR-410` (19.9), en este orde. Els zeros finals i la indentació poden variar. La suma equival a 49.00 + 39.90 + 19.90 = **108.80 EUR**; `TR-205` no està disponible. La validació XSD sola no garantix que totes les dades de negoci siguen correctes: comprova codis, monedes i continguts de les fonts.

### Recuperar i exportar

`GET` recupera un recurs XML de la base oberta; `EXPORT` serialitza **tots** els documents en una carpeta de destinació. Usa noms de destinació nous: la redirecció i l'exportació poden sobreescriure fitxers. No apuntes a cap carpeta aliena.

```console
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c 'OPEN tecnoriu_practica' \
  -c 'GET cataleg.xml' > recuperat.xml
java -Dorg.basex.path="$BASEX_HOME" -cp "$BASEX_JAR" \
  org.basex.BaseX -c 'OPEN tecnoriu_practica' \
  -c 'EXPORT exportacio'
xmllint --nonet --noout --schema cataleg.xsd recuperat.xml
xmllint --nonet --noout --schema cataleg.xsd exportacio/cataleg.xml
xmllint --nonet --noout --schema cataleg.xsd \
  exportacio/cataleg-hivern.xml
```

Les tres validacions han de passar. Compara també els codis i valors amb les fonts, no sols els bytes: l'exportació serialitza l'arbre i pot modificar la representació textual. Una exportació no substituïx una política de còpies de seguretat provades.

## Diagnòstic

| Símptoma | Comprova i actua |
|---|---|
| `validates` però hi ha codis repetits | L'XSD original no exigix unicitat. Comprova codis dins i entre documents; prova `xs:key` de la unitat 5 per a un document. |
| La consulta no troba productes | Revisa URI i prefix `c:` en cada element; `@codi` i `@moneda` no porten `c:`. |
| Falta la base o un recurs després de reobrir | Revisa que `BASEX_HOME` és la mateixa ruta i que `PUT` ha acabat sense error. No recrees la base per provar. |
| Error de Java o no es troba la classe | Comprova `java -version`, que siga 21+ i que `BASEX_JAR` apunte al fitxer real. |
| El recompte no és 2 o apareixen recursos inesperats | Examina `LIST tecnoriu_practica`; treballa només en una base personal nova i usa les rutes de `PUT` indicades. |
| Error de conversió decimal o total incorrecte | Valida les fonts, revisa preus i filtres, i no barreges monedes. |
| L'XML exportat diferix textualment | Revisa estructura i dades; la serialització pot variar. No uses igualtat de bytes com a prova d'equivalència d'arbres. |

## Pràctica graduada

### 1. Contrastar validació i regles

**Objectiu:** distingir XSD de regles de negoci. **Punt de partida:** els dos catàlegs validats i l'XSD original. En una còpia del primer, duplica un codi; en una altra, canvia una moneda a `GBP`. Valida les dos còpies i registra les ordres. **Resultat observable:** la primera passa i la segona falla. Explica per què i conserva les fonts originals. **Èxit:** identifiques el límit d'unicitat i l'enumeració de moneda sense modificar l'XSD.

### 2. Persistència relacional

**Objectiu:** demostrar confirmació i reobertura. **Punt de partida:** `desa.py` i `recupera.py`. Executa'ls en processos separats; després modifica una còpia del programa de recuperació perquè mostre només els codis disponibles. **Resultat observable:** `TR-101` i `TR-310`. **Èxit:** el filtre XML es fa en Python, el `SELECT` continua parametritzat i expliques per què `TEXT` no valida XSD.

### 3. Consulta i exportació

**Objectiu:** consultar dos documents i comprovar una exportació. **Punt de partida:** la base BaseX carregada i `consulta.xq`. Fes una còpia de la consulta que compte els productes **no disponibles en EUR** i retorne un XML amb una única arrel. Reexecuta-la en un procés nou; valida sintàcticament l'eixida. Recupera i valida també els dos documents exportats. **Resultat observable:** el recompte és 1, corresponent a `TR-205`. **Èxit:** mantens el namespace, filtres moneda i no modifiques les fonts.

## Minirepte: informe reproduïble per a TecnoRiu

**Objectiu:** preparar una evidència que un company puga reproduir i usar per triar un sistema. **Punt de partida:** els dos XML, l'XSD original, SQLite i la base BaseX personal d'esta unitat.

1. Valida les fonts, comprova manualment els codis entre documents i que els preus usats siguen EUR.
2. Escriu una consulta XQuery pròpia que genere un XML amb una arrel, els codis i noms disponibles ordenats per codi, el recompte i la suma en EUR. Conserva la consulta i l'eixida generada, sense editar-la a mà.
3. Exporta els documents a una carpeta pròpia nova i valida'ls. Reobri la base en un procés nou i repetix la consulta.
4. Executa `desa.py`, `recupera.py` i `genera.py` amb les fonts de la pràctica. Anota en `registre.txt` les tres ordres i les seues eixides observades, inclosos els codis recuperats i el nombre de files generades; comprova també el fitxer generat i registra que `&` s'ha escapat.
5. Completa `registre.txt` amb versions, ubicacions sense dades personals, la resta d'ordres exactes en orde, resultats observats, una incidència diagnosticada i la comparació natiu/híbrid en volum, consulta, interoperabilitat i integració.

**Resultat observable:** la consulta troba 3 disponibles, total 108.80 EUR i codis ordenats `TR-101`, `TR-310`, `TR-410`.

**Lliurament:** `consulta-repte.xq`, `informe-repte.xml`, `registre.txt` i els dos XML exportats. Indica en el registre com obtindre `cataleg.xsd` de la unitat 4, `cataleg.xml` de la unitat 5 i `cataleg-hivern.xml` de la unitat 8.

**Criteris d'èxit:** una altra persona pot repetir els passos sense credencials, obté les mateixes dades i entén que validar, importar i fer còpies de seguretat són operacions diferents.

## Autoavaluació

Intenta respondre abans de desplegar les solucions. Si vols incloure-les en una impressió, obri-les abans d'imprimir la pàgina.

1. Guardar XML en `TEXT` de SQLite valida l'XSD o permet XPath natiu?

    ??? success "Solució"
        No. Guarda text; la validació i l'anàlisi XML de l'exemple són responsabilitat d'eines externes i de Python.

2. Per què `c:producte` però `@codi`?

    ??? success "Solució"
        Els elements pertanyen al namespace de TecnoRiu; els atributs sense prefix no hereten el namespace per defecte.

3. Per què no repetir `CREATE DB` per carregar els fitxers?

    ??? success "Solució"
        Sobreescriuria la base existent. Es crea només una vegada en un lloc personal nou; `OPEN` i `PUT` permeten reemplaçar els recursos de pràctica indicats.

4. Què prova reobrir en un procés nou? És una còpia de seguretat?

    ??? success "Solució"
        Prova que la dada persistix després d'acabar el procés i és accessible des d'un altre. No prova recuperació davant de pèrdues ni substituïx una còpia de seguretat.

5. Si un XML exportat valida l'XSD, què queda per comprovar?

    ??? success "Solució"
        Entre altres coses, codis únics, metadades concretes, monedes i concordança amb les fonts. L'XSD original no garantix totes les regles ni la igualtat byte a byte.

6. És portable `db:get("tecnoriu_practica")` a qualsevol processador XQuery?

    ??? success "Solució"
        No: és una funció de BaseX. `collection()` és estàndard, però la manera d'identificar i configurar la col·lecció varia segons el processador.

## Resum operatiu i recursos

**Prepara fonts fiables → valida XSD i regles addicionals → importa en una base personal → reobri → consulta → exporta i comprova → registra les proves.**

- SQLite pot conservar XML com a text, però l'aplicació ha d'analitzar-lo; el SQL parametritzat i la transacció protegixen la inserció.
- Un serialitzador construïx XML escapant dades; un arbre exportat no és necessàriament idèntic en bytes a la font.
- BaseX permet consultar documents persistents amb XQuery; `PUT` reemplaça rutes concretes i `CREATE DB` pot destruir una base del mateix nom.
- Verifica la moneda abans de sumar i no consideres l'XSD una comprovació completa de negoci.

### Recursos per continuar

- [BaseX: comandes](https://docs.basex.org/main/Commands) i [línia d'ordres](https://docs.basex.org/main/Command-Line_Interface).
- [W3C: XQuery 3.1](https://www.w3.org/TR/xquery-31/) i [funcions XPath/XQuery 3.1](https://www.w3.org/TR/xpath-functions-31/).
- [Python: sqlite3](https://docs.python.org/3/library/sqlite3.html) i [seguretat XML](https://docs.python.org/3/library/xml.html#xml-vulnerabilities).
- [Unitat 4: validació](04-validacio-xml.md) i [unitat 5: XPath i XSLT](05-xpath-xslt.md).
