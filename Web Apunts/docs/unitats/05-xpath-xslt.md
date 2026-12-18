# 5. XPath i transformacions XSLT

En esta unitat, de **quatre setmanes orientatives**, convertiràs el catàleg XML validat de TecnoRiu en un informe HTML repetible. És una proposta metodològica vinculada a l'[itinerari del curs](index.md), no una temporalització oficial. Partim de la bona formació i els namespaces de la unitat 3 i de la validació amb XSD de la unitat 4.

<div class="grid cards" markdown>

-   **Punt de partida**

    ---

    Disposes del `cataleg.xml` i de `cataleg.xsd` de la unitat 4. El catàleg usa el namespace per defecte `https://tecnoriu.example/ns/cataleg`, Dublin Core amb el prefix `dc`, i productes amb `codi`, `nom`, `preu` amb `moneda` i `disponible`.

-   **Producció final**

    ---

    Lliuraràs una fulla d'estil `cataleg-informe.xsl` que genera `informe.html`, amb el títol Dublin Core, una taula de productes ordenada pel nom i un resum amb quantitat i import total.

</div>

## Propòsit i resultats observables

**XPath** és un llenguatge d'expressions que selecciona nodes d'un arbre XML. **XSLT** és un llenguatge de transformació que usa XPath per llegir un document font i construir un document d'eixida. Així podem publicar un catàleg en HTML sense copiar-ne ni modificar-ne manualment les dades.

La unitat continua [la validació XML](04-validacio-xml.md) i es relaciona, de manera orientativa, amb el **RA5** indicat en l'itinerari. No establix criteris d'avaluació ni substituïx la programació oficial.

En acabar podràs:

- [ ] explicar el context d'una expressió XPath i distingir rutes absolutes de rutes relatives;
- [ ] seleccionar elements, atributs i text amb rutes, predicats, posicions, operadors i funcions d'XPath 1.0;
- [ ] declarar correctament un prefix local per al namespace per defecte de TecnoRiu en XPath i XSLT;
- [ ] crear una fulla XSLT 1.0 amb plantilles, `xsl:apply-templates`, `xsl:value-of`, ordenació i control de flux;
- [ ] transformar un XML validat en un HTML UTF-8 amb `xsltproc`;
- [ ] comprovar el document font, la transformació i l'eixida amb ordres reproduïbles;
- [ ] diagnosticar una selecció buida, una eixida incompleta o un error de transformació.

!!! note "Abast"
    Treballarem XPath 1.0, XSLT 1.0, `xmllint` i `xsltproc` sobre fitxers locals. No treballarem sindicació, JSON, APIs ni XQuery. Tampoc editarem l'HTML generat a mà: la font de veritat són l'XML i la fulla XSLT.

!!! note "Eines de la pràctica"
    Esta unitat usa `xmllint` i `xsltproc`, dos eines que el professorat ha de tindre disponibles al laboratori. Comprova-ho abans de començar amb `xmllint --version` i `xsltproc --version`. Si alguna no està instal·lada, consulta el professorat abans de continuar: no substituïsques la transformació per una còpia manual de l'HTML.

## Activació: una mateixa dada, dos usos

L'equip comercial de TecnoRiu necessita una pàgina amb els productes ordenats pel nom i el valor total del catàleg. L'aplicació d'inventari, en canvi, continuarà consumint XML validat. Mantenir una còpia XML i una taula HTML manual provoca divergències: un preu pot canviar en un lloc i no en l'altre.

La transformació evita esta duplicació:

```text
cataleg.xml validat ─────┐
                        ├─→ xsltproc ─→ informe.html ─→ comprovació HTML
cataleg-informe.xsl ────┘
```

*Alternativa textual: `xsltproc` aplica les expressions XPath definides en `cataleg-informe.xsl` al document font `cataleg.xml` i genera `informe.html`. Després es comprova l'HTML generat.*

La pregunta clau és: **com indiquem exactament quines dades volem, sense dependre de la seua posició visual?** XPath recorre l'arbre; XSLT decidix què construir amb els nodes trobats.

## 1. XPath 1.0: seleccionar nodes de l'arbre

### Context i rutes

Una expressió XPath s'avalua des d'un **node de context**, és a dir, el node des d'on comença la selecció. En una plantilla XSLT que coincidix amb un `producte`, el context és eixe producte; per tant, `c:nom` busca el seu fill `nom`, no tots els noms del document.

Una **ruta** és una seqüència de passos separats per `/`. Cada pas selecciona nodes respecte del context.

| Expressió | Punt de partida | Nodes seleccionats |
|---|---|---|
| `/c:cataleg` | Arrel del document | L'element `cataleg`. |
| `/c:cataleg/c:producte` | Arrel del document | Tots els productes fills del catàleg. |
| `c:nom` | Un `c:producte` | El nom d'eixe producte. |
| `@codi` | Un `c:producte` | L'atribut sense namespace `codi`. |
| `c:preu/@moneda` | Un `c:producte` | L'atribut sense namespace `moneda` del preu. |
| `.` | Qualsevol context | El node de context actual. |

`/` al principi indica una **ruta absoluta**, des de l'arrel del document. Sense eixa barra, la ruta és **relativa** al context actual.

### Namespaces: el prefix local `c` és obligatori

El catàleg declara un namespace **per defecte**. Per això els elements `cataleg`, `producte`, `nom`, `preu` i `disponible` pertanyen realment a `https://tecnoriu.example/ns/cataleg`, encara que en l'XML no porten prefix.

En XPath 1.0, un nom d'element **sense prefix** selecciona elements que no pertanyen a cap namespace. Per tant, esta consulta no selecciona cap producte del nostre catàleg:

```xpath
/cataleg/producte
```

Declara localment un prefix, per convenció `c`, associat al URI de TecnoRiu, i usa'l en les expressions:

```xpath
/c:cataleg/c:producte
```

En una fulla XSLT, la declaració és `xmlns:c="https://tecnoriu.example/ns/cataleg"`. En una eina de consulta XPath, cal configurar eixa mateixa associació de prefix en l'eina. El prefix `c` no ha d'existir en el document font: és una abreviació local de la consulta o de la fulla d'estil.

!!! warning "Sense prefix no funciona per als elements de TecnoRiu"
    No confongues «sense prefix en l'XML» amb «sense namespace». Els elements del catàleg estan en el namespace per defecte i XPath/XSLT els ha de seleccionar amb `c:`. En canvi, `@codi` i `@moneda` **no** tenen prefix: els namespaces per defecte no s'apliquen als atributs sense prefix. `dc:title` sí que es selecciona amb el prefix `dc`.

### Descendents, atributs i predicats

`//` busca descendents a qualsevol profunditat des del punt on apareix. És còmode per explorar un document, però en una transformació és preferible una ruta explícita: explica l'estructura esperada i evita seleccionar dades homònimes d'un altre bloc.

| Necessitat | Expressió XPath 1.0 | Observació |
|---|---|---|
| Tots els noms del catàleg | `/c:cataleg/c:producte/c:nom` | Ruta explícita i previsible. |
| Nodes de text dels noms | `/c:cataleg/c:producte/c:nom/text()` | Selecciona els fills de text, no els elements `nom`. |
| Qualsevol nom descendent | `//c:nom` | Útil per explorar; pot seleccionar massa nodes. |
| Codis dels productes | `/c:cataleg/c:producte/@codi` | Els atributs comencen per `@`. |
| Productes disponibles | `/c:cataleg/c:producte[c:disponible = 'sí']` | El predicat entre `[]` filtra nodes. |
| Productes en EUR de preu alt | `/c:cataleg/c:producte[c:preu/@moneda = 'EUR' and number(c:preu) >= 30]` | Combina condicions amb `and`. |
| Productes USB o cars | `/c:cataleg/c:producte[contains(c:nom, 'USB') or number(c:preu) > 40]` | `or` accepta qualsevol de les dos condicions. |
| Productes no disponibles | `/c:cataleg/c:producte[not(c:disponible = 'sí')]` | `not()` nega una condició. |

Un **predicat** és el filtre entre claudàtors. S'aplica als nodes que ha seleccionat el pas anterior. Pots combinar condicions amb `and` o `or`; usa parèntesis si la combinació podria resultar ambigua per a qui llija la consulta.

### Posició i funcions

La posició depén del conjunt de nodes que s'està filtrant. Per exemple, `/c:cataleg/c:producte[1]` selecciona el primer producte fill del catàleg, i `/c:cataleg/c:producte[last()]` l'últim. En canvi, `//c:producte[1]` pot seleccionar el primer producte de cada pare; `(//c:producte)[1]` selecciona el primer de tots els productes trobats. En el catàleg actual, amb un únic pare per als productes, estes expressions donen el mateix primer producte.

| Expressió | Resultat o ús |
|---|---|
| `/c:cataleg/c:producte[position() = 2]` | El segon producte del catàleg. |
| `count(/c:cataleg/c:producte)` | Nombre de productes. |
| `string(/c:cataleg/dc:title)` | Text del títol Dublin Core. |
| `normalize-space(c:nom)` | Nom del context sense espais inicials/finals ni repeticions internes. |
| `contains(normalize-space(c:nom), 'USB')` | Cert si el nom conté `USB`. |
| `starts-with(@codi, 'TR-')` | Cert si el codi comença per `TR-`. |
| `number(c:preu)` | Conversió del text de `preu` a número per comparar-lo. |
| `sum(/c:cataleg/c:producte/c:preu)` | Suma dels imports dels preus. |

`count()` i `sum()` treballen amb conjunts de nodes; `string()` obté la cadena d'un node; `number()` permet una comparació numèrica. `normalize-space()` és especialment útil si una font externa conté espais irregulars. Les funcions `contains()` i `starts-with()` distingixen majúscules i minúscules.

Quan `string()` o `number()` reben un conjunt de nodes, en prenen el primer en orde de document. Igualment, `xsl:value-of` escriu el valor del primer node seleccionat, no una llista de tots els resultats; per generar una fila per producte necessitarem plantilles.

!!! tip "Tria la ruta més específica"
    Per generar l'informe, usa `/c:cataleg/c:producte`, no `//c:producte`. La primera expressa que el producte ha de ser fill directe del catàleg validat; la segona també trobaria productes dins d'una secció futura, com ara un historial.

### Prova les consultes amb namespaces

Guarda primer el `cataleg.xml` complet de l'[exemple guiat](#3-exemple-guiat-informe-html-del-cataleg) en una carpeta de treball. Des d'eixa carpeta, inicia l'intèrpret interactiu de `xmllint`:

```console
xmllint --nonet --shell cataleg.xml
```

En el prompt `/ >`, introduïx estes línies una a una; no escrigues el prompt. `setns` associa els prefixos locals als URI per a esta sessió:

```text
setns c=https://tecnoriu.example/ns/cataleg dc=http://purl.org/dc/terms/
xpath /cataleg/producte
xpath count(/c:cataleg/c:producte)
xpath /c:cataleg/c:producte/@codi
xpath string(/c:cataleg/dc:title)
quit
```

La primera consulta retorna un conjunt de **0 nodes**; la segona, el número **3**; la tercera, tres atributs amb els codis **TR-101, TR-205 i TR-310**, en eixe orde; la quarta, el títol «Catàleg de tardor de TecnoRiu». Segons la versió de `xmllint`, els caràcters no ASCII poden mostrar-se codificats, per exemple `#C3#A0` per a `à`. `quit` acaba la sessió. Torna a declarar els prefixos quan n'inicies una altra. Pots substituir l'expressió després de `xpath` per provar les consultes de les taules i de la pràctica. Si `xpath` no està disponible en la compilació instal·lada de `xmllint`, consulta el professorat per usar una versió amb suport XPath i depuració.

Per provar una ruta relativa, en una sessió amb els prefixos declarats, canvia el node de context al primer producte, consulta el nom i torna al document:

```text
cd /c:cataleg/c:producte[1]
xpath normalize-space(c:nom)
cd
```

El resultat és `Teclat compacte`. `cd` sense argument torna al node document; no modifica el fitxer.

### Connexió amb la unitat 4: unicitat amb `xs:key`

L'XSD de la unitat 4 comprova la forma de `codi`, però no impedix valors repetits. Una **clau d'identitat** `xs:key` pot exigir que cada producte seleccionat tinga un codi i que este siga únic dins del catàleg. És una restricció XSD, no una clau de cerca XSLT (`xsl:key`); les seues rutes XPath són un subconjunt restringit d'XPath 1.0.

Per provar-la, copia `cataleg.xsd` de la unitat 4 i el `cataleg.xml` de l'exemple guiat en una carpeta de proves separada. En la còpia de l'XSD, afig `xmlns:c="https://tecnoriu.example/ns/cataleg"` a l'element `xs:schema` i inserix este **fragment** dins d'`xs:element name="cataleg"`, immediatament després del seu `</xs:complexType>` i abans de `</xs:element>`:

```xml
<xs:key name="codiProducteUnic">
  <xs:selector xpath="c:producte"/>
  <xs:field xpath="@codi"/>
</xs:key>
```

El selector busca els productes fills del catàleg; el camp, l'atribut sense namespace de cada producte. Des de la carpeta de proves, valida la mostra amb `xmllint --nonet --noout --schema cataleg.xsd cataleg.xml`: ha de ser vàlida. En una còpia anomenada `cataleg-duplicat.xml`, canvia el segon codi a `TR-101` i valida-la:

```console
xmllint --nonet --noout --schema cataleg.xsd cataleg-duplicat.xml
```

La validació ha de fallar per clau duplicada. Esta extensió és opcional per a l'informe; no modifica l'esquema original de la unitat 4.

## 2. XSLT 1.0: transformar, no editar una còpia

Una transformació té tres peces: el **document font** (`cataleg.xml`), la **fulla d'estil** (`cataleg-informe.xsl`) i el **document d'eixida** (`informe.html`). XSLT processa la font, aplica les plantilles adequades i construïx l'eixida.

| Construcció | Funció |
|---|---|
| `<xsl:stylesheet>` | Arrel de la fulla XSLT i espai on es declaren prefixos. |
| `<xsl:output>` | Indica el format d'eixida, ací HTML en UTF-8. |
| `<xsl:template match="…">` | Defineix què generar quan el context coincidix amb una ruta o patró. |
| `<xsl:apply-templates select="…">` | Selecciona nodes i delega la generació a altres plantilles. |
| `<xsl:value-of select="…">` | Escriu el valor textual d'una expressió XPath. |
| `<xsl:sort select="…">` | Ordena els nodes abans d'aplicar-ne la plantilla. |
| `<xsl:if test="…">` | Genera contingut només si la condició és certa. |
| `<xsl:choose>` | Tria una alternativa amb `<xsl:when>` i, opcionalment, `<xsl:otherwise>`. |

La fulla declara `xsl`, `c` i `dc`. `exclude-result-prefixes="c dc"` impedix que estos prefixos, necessaris només per consultar la font, apareguen inútilment en l'HTML generat.

## 3. Exemple guiat: informe HTML del catàleg

Guarda en la mateixa carpeta l'[esquema complet de la unitat 4](04-validacio-xml.md#lesquema-complet) com a `cataleg.xsd`, l'XML següent com a `cataleg.xml` i la fulla posterior com a `cataleg-informe.xsl`. La mostra és vàlida segons eixe esquema i, a més, complix les condicions d'entrada de l'informe que s'expliquen a continuació.

L'XSD local admet tres elements del namespace Dublin Core, però **no garantix** que siguen `dc:title`, `dc:creator` i `dc:language`, ni que continguen text útil. Tampoc exigix una moneda única: admet `EUR` i `USD` per a cada preu. Per a este informe, comprova a més que hi ha exactament un `dc:title` i un `dc:creator` no buits, un `dc:language` amb valor `ca`, que cada producte té un nom amb text no blanc i que **tots els preus són EUR**. Si no es complix, corregix la font abans de transformar-la: no presentes una suma de monedes diferents com a EUR ni una fila amb la capçalera buida.

```xml title="cataleg.xml"
<?xml version="1.0" encoding="UTF-8"?>
<cataleg xmlns="https://tecnoriu.example/ns/cataleg"
          xmlns:dc="http://purl.org/dc/terms/">
  <dc:title>Catàleg de tardor de TecnoRiu</dc:title>
  <dc:creator>TecnoRiu</dc:creator>
  <dc:language>ca</dc:language>
  <producte codi="TR-101">
    <nom>Teclat compacte</nom>
    <preu moneda="EUR">39.90</preu>
    <disponible>sí</disponible>
  </producte>
  <producte codi="TR-205">
    <nom>Ratolí vertical</nom>
    <preu moneda="EUR">29.50</preu>
    <disponible>no</disponible>
  </producte>
  <producte codi="TR-310">
    <nom>Suport USB-C</nom>
    <preu moneda="EUR">49.00</preu>
    <disponible>sí</disponible>
  </producte>
</cataleg>
```

La primera plantilla, `match="/"`, rep el document complet. Escriu l'estructura HTML, obté el títol amb `dc:title`, calcula el recompte i la suma, i demana que s'aplique la plantilla de cada producte. `xsl:sort` ha de ser el primer fill de `xsl:apply-templates`; ací ordena pel nom normalitzat.

Seguix el recorregut d'un producte: la ruta absoluta de `xsl:apply-templates` selecciona els tres productes; `xsl:sort` els ordena sense canviar l'XML; per a cadascun, la plantilla `match="c:producte"` genera una fila. Dins d'eixa plantilla, `@codi` i `c:nom` es resolen respecte del producte actual. Finalment, el processador serialitza l'arbre resultant com a HTML.

L'ordenació textual d'XSLT 1.0 depén del processador i de la seua configuració. Esta fulla **no garantix una col·lació valenciana**, és a dir, les regles lingüístiques d'ordenació per a accents i altres caràcters. Si l'aplicació necessita eixe orde, cal triar i provar una eina que el suporte explícitament; no n'hi ha prou amb suposar que `xsl:sort` l'aplica.

```xml title="cataleg-informe.xsl"
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:c="https://tecnoriu.example/ns/cataleg"
                xmlns:dc="http://purl.org/dc/terms/"
                exclude-result-prefixes="c dc">

  <xsl:output method="html" encoding="UTF-8" indent="yes"
              doctype-system="about:legacy-compat"/>

  <xsl:template match="/">
    <html lang="ca">
      <head>
        <title><xsl:value-of select="/c:cataleg/dc:title"/></title>
      </head>
      <body>
        <h1><xsl:value-of select="/c:cataleg/dc:title"/></h1>
        <p>
          Catàleg elaborat per <xsl:value-of select="/c:cataleg/dc:creator"/>.
        </p>
        <p>
          Productes: <xsl:value-of select="count(/c:cataleg/c:producte)"/>.
          Import total: <xsl:value-of select="format-number(sum(/c:cataleg/c:producte/c:preu), '0.00')"/> EUR.
        </p>
        <table>
          <caption>Productes del catàleg</caption>
          <thead>
            <tr>
              <th scope="col">Codi</th>
              <th scope="col">Nom</th>
              <th scope="col">Preu</th>
              <th scope="col">Disponibilitat</th>
            </tr>
          </thead>
          <tbody>
            <xsl:apply-templates select="/c:cataleg/c:producte">
              <xsl:sort select="normalize-space(c:nom)" data-type="text" order="ascending"/>
            </xsl:apply-templates>
          </tbody>
        </table>
      </body>
    </html>
  </xsl:template>

  <xsl:template match="c:producte">
    <tr>
      <td><xsl:value-of select="@codi"/></td>
      <th scope="row"><xsl:value-of select="normalize-space(c:nom)"/></th>
      <td>
        <xsl:value-of select="format-number(number(c:preu), '0.00')"/>
        <xsl:text> </xsl:text>
        <xsl:choose>
          <xsl:when test="c:preu/@moneda = 'EUR'">EUR</xsl:when>
          <xsl:otherwise><xsl:value-of select="c:preu/@moneda"/></xsl:otherwise>
        </xsl:choose>
      </td>
      <td>
        <xsl:choose>
          <xsl:when test="c:disponible = 'sí'">Disponible</xsl:when>
          <xsl:otherwise>No disponible</xsl:otherwise>
        </xsl:choose>
        <xsl:if test="starts-with(@codi, 'TR-')">
          <xsl:text> (codi TecnoRiu)</xsl:text>
        </xsl:if>
      </td>
    </tr>
  </xsl:template>
</xsl:stylesheet>
```

En la plantilla de `c:producte`, el context canvia: ara `@codi`, `c:nom` i `c:preu` són rutes relatives a un únic producte. `xsl:choose` traduïx el valor normalitzat de disponibilitat en un text llegible. L'`xsl:if` mostra una anotació només si el codi té el prefix previst.

`xsl:output` demana una eixida HTML en UTF-8 i un doctype compatible amb HTML actual. En la versió de `xsltproc` provada, el serialitzador emet `<!DOCTYPE html>` i inserix en `head` un `meta` amb `Content-Type` i `charset=UTF-8`. No afegim un altre `meta` de codificació en la plantilla, per evitar declaracions duplicades. La serialització concreta pot variar segons el processador: comprova el fitxer generat.

Executa les ordres des de la carpeta que conté els fitxers, en este orde:

```console
xmllint --nonet --noout --schema cataleg.xsd cataleg.xml
```

```console
xsltproc --nonet --novalid --output informe.html cataleg-informe.xsl cataleg.xml
```

```console
xmllint --nonet --html --noout informe.html
```

`--nonet` demana que no s'accedisca a la xarxa en carregar recursos; en `xmllint` amb libxml2 2.15 o posterior esta opció ja no té efecte. Tampoc restringix per si sola la lectura de fitxers locals: usa fonts i fulles d'estil de confiança, sense dependències remotes. La primera ordre valida la font contra l'XSD local; `--novalid` evita que `xsltproc` carregue la DTD del document. L'última ordre fa una **anàlisi sintàctica tolerant** de l'HTML generat: és una comprovació local útil, però no una validació de conformitat amb l'HTML actual. Si una ordre acaba amb error, corregix la causa abans de passar a la següent.

La validació anterior no substituïx les comprovacions addicionals de metadades, noms i imports indicades abans de l'XML: revisa-les també en la font abans d'executar `xsltproc`.

Després, obri `informe.html` en un editor i comprova que comença amb un doctype i que té una única declaració de codificació UTF-8 dins de `head`. Revisa també que té `lang="ca"`, un `title`, un `h1`, un `caption` per a la taula, capçaleres de columna i el nom de cada producte com a capçalera de fila. Obri'l en el navegador i comprova els accents i la taula. Si tens connexió, pots completar la revisió amb un validador HTML actual, però no publiques l'informe fins que la taula siga comprensible també sense dependre del seu aspecte visual.

Amb `xsltproc`, per a esta mostra l'informe conté tres files ordenades com «Ratolí vertical», «Suport USB-C» i «Teclat compacte», i el resum mostra `Productes: 3.` i `Import total: 118.40 EUR.`

!!! note "El format numèric és una decisió de presentació"
    `format-number(sum(/c:cataleg/c:producte/c:preu), '0.00')` mostra el total amb dos decimals. XPath 1.0 usa nombres de coma flotant: el resultat formatat pot arrodonir i no és adequat com a càlcul monetari de precisió comptable. A més, un decimal vàlid en XSD amb signe `+`, com `+2.50`, pot convertir-se en `NaN` en XPath 1.0. Per a este informe usa imports sense signe `+`, amb punt decimal i com a màxim dos decimals, i comprova que el total no siga `NaN`. Validar l'XSD no garantix estes condicions ni que tots els imports siguen en EUR.

## Diagnòstic: de l'eixida inesperada a la causa

Conserva una còpia que funcione i modifica una sola cosa en cada prova. Comença pel primer error: un problema de bona formació o de namespace pot provocar molts símptomes posteriors.

| Símptoma o missatge aproximat | Causa freqüent | Estratègia de diagnòstic i correcció |
|---|---|---|
| La taula no té files, però no hi ha error | S'ha escrit `/cataleg/producte` sense prefixos. | Declara `xmlns:c="https://tecnoriu.example/ns/cataleg"` en l'XSL i usa `/c:cataleg/c:producte`. |
| `XPath error` o `Undefined namespace prefix` | Falta `xmlns:c` o `xmlns:dc` a la fulla. | Compara els URI declarats en l'XSL amb els de l'XML; els prefixos de l'XSL són locals. |
| Apareix el text d'un producte però no una fila `<tr>` | No hi ha plantilla `match="c:producte"` o `apply-templates` no la selecciona. | Revisa primer el `select` i després que el patró de la plantilla use `c:producte`. |
| Les files no estan ordenades | `xsl:sort` no és el primer fill d'`xsl:apply-templates`, o ordena una ruta incorrecta. | Situa `xsl:sort` abans de qualsevol altra instrucció dins d'`xsl:apply-templates` i usa `normalize-space(c:nom)`. |
| L'orde dels noms amb accents no és el que esperaves | El processador aplica una col·lació diferent de la valenciana. | Comprova l'orde amb les dades reals i la configuració de l'eina; si necessites col·lació valenciana, usa una eina que la suporte explícitament. |
| El total és `NaN` | Algun `preu` no es pot convertir amb les regles numèriques d'XPath 1.0, encara que siga un decimal XSD vàlid amb `+`. | Valida amb l'XSD i revisa també el text dels preus: usa, per exemple, `2.50`, sense `+`, símbols ni coma decimal. |
| Falta el títol o el total està etiquetat amb una moneda incorrecta | L'XSD local no exigix `dc:title` ni una moneda única. | Comprova les metadades concretes i que cada `@moneda` siga `EUR` abans de transformar. |
| `failed to load external entity` | Un nom o una ruta de fitxer és incorrecte. | Confirma `cataleg.xml`, `cataleg.xsd` i `cataleg-informe.xsl`, i executa des de la carpeta que els conté. |
| L'HTML mostra caràcters mal codificats | El fitxer font no està guardat en UTF-8 o la declaració de l'eixida és incorrecta. | Guarda XML i XSL com UTF-8; mantín `encoding="UTF-8"` en `xsl:output` i comprova el `meta` generat, sense duplicar-lo en la plantilla. |
| Falta el doctype o hi ha dos declaracions de codificació | Falta `doctype-system` o s'ha afegit un `meta` quan el serialitzador ja el genera. | Revisa `xsl:output` i el codi font de l'HTML produït; amb `xsltproc`, retira el `meta` redundant de la plantilla i torna a transformar. |

!!! tip "Inspecciona el context"
    Si `c:nom` no dona el resultat esperat, pregunta't quin és el node de context en eixa línia. En la plantilla arrel, la ruta és `/c:cataleg/c:producte/c:nom`; en la plantilla de producte, és només `c:nom`.

## Pràctica graduada

### 1. Consultes XPath raonades

**Objectiu:** escriure rutes XPath 1.0 que seleccionen dades concretes del catàleg.

**Punt de partida:** usa el `cataleg.xml` de l'exemple guiat i la sessió `xmllint --shell` descrita en «Prova les consultes amb namespaces», amb els prefixos declarats.

Escriu en un fitxer de text una expressió XPath i una frase que n'explique el resultat per a cada necessitat:

1. els atributs `codi` de tots els productes;
2. els noms de productes disponibles;
3. el segon producte fill del catàleg;
4. el nombre de productes;
5. els productes amb un nom que conté `USB` o un preu superior a 40 EUR (tots els preus de la mostra són EUR).

Executa cada expressió i anota'n el resultat. **Resultat observable:** tres codis; dos noms disponibles; el producte `TR-205`; el nombre 3; i el producte `TR-310`, respectivament. Les expressions usen `c:` per a cada element de TecnoRiu i `@` per als atributs sense namespace.

**Criteris d'èxit:**

- [ ] Expliques des de quin context s'avaluen les rutes i distingixes les absolutes de les relatives.
- [ ] Uses un predicat per als filtres i `or` per a l'última condició.
- [ ] Per al preu, uses `number(c:preu)` abans de comparar-lo numèricament.
- [ ] No uses `//` si una ruta explícita descriu millor l'arbre conegut.

### 2. Completar una plantilla de fila

**Objectiu:** aplicar el context d'una plantilla XSLT a un sol producte.

**Punt de partida:** conserva la plantilla arrel de `cataleg-informe.xsl`, però crea una còpia de treball on la plantilla `match="c:producte"` continga una fila buida `<tr></tr>`.

1. Afig quatre cel·les per a codi, nom, preu amb moneda i disponibilitat.
2. Obté `codi` amb `@codi` i el nom amb `normalize-space(c:nom)`.
3. Mostra el preu amb dos decimals i l'atribut `@moneda` del seu element `c:preu`.
4. Usa `xsl:choose` per mostrar «Disponible» o «No disponible» sense copiar directament el valor de l'XML.
5. Genera l'HTML amb l'ordre de la unitat i comprova'l.

**Resultat observable:** l'HTML té una fila per producte, el nom és la capçalera de la fila i cap dada de codi, nom o preu queda buida.

**Criteris d'èxit:**

- [ ] El patró és `match="c:producte"`, no `match="producte"`.
- [ ] Les expressions de la plantilla són relatives al producte actual.
- [ ] La taula conserva un `caption`, capçaleres de columna i el nom amb `scope="row"`.
- [ ] No has editat manualment `informe.html` per completar cap dada.

### 3. Ordenar i informar d'una selecció

**Objectiu:** combinar `xsl:apply-templates`, `xsl:sort`, `count()` i `sum()`.

**Punt de partida:** una còpia de la fulla que genera correctament la taula de la pràctica 2. Si ja inclou `xsl:sort` o el paràgraf de resum de l'exemple guiat, lleva'ls de la còpia abans de començar.

1. Ordena les files ascendentment per `normalize-space(c:nom)`.
2. Abans de la taula, escriu un paràgraf amb el recompte de productes i la suma dels seus preus, amb dos decimals.
3. En una còpia de l'XML de la mostra, canvia `Teclat compacte` per `Altaveu USB`.
4. Torna a transformar amb `xsltproc` i comprova que ha canviat l'orde sense modificar l'XSL.

**Resultat observable:** amb `xsltproc`, `Altaveu USB` apareix abans de `Ratolí vertical` i `Suport USB-C`; el resum coincidix amb les dades de la font. Esta prova no demostra l'orde lingüístic dels noms amb accents.

**Criteris d'èxit:**

- [ ] `xsl:sort` és el primer fill d'`xsl:apply-templates`.
- [ ] El recompte usa `count()` i el total usa `sum()` sobre `c:preu`.
- [ ] Has validat la còpia XML abans de transformar-la.

## Minirepte: informe publicable i reproduïble

**Objectiu:** generar un informe HTML de TecnoRiu a partir d'un XML validat, sense duplicar manualment les dades.

**Punt de partida:** el `cataleg.xsd` de la unitat 4 i el model de l'exemple guiat.

**Fitxers esperats:**

```text
cataleg.xml
cataleg.xsd
cataleg-informe.xsl
informe.html
registre-transformacio.txt
```

1. Crea o adapta `cataleg.xml` amb tres o més productes vàlids del vocabulari TecnoRiu, cadascun amb un nom que continga text no blanc; inclou `dc:title` i `dc:creator` no buits, `dc:language` amb valor `ca` i imports en EUR, sense signe `+` i amb com a màxim dos decimals.
2. Escriu `cataleg-informe.xsl` en XSLT 1.0. Ha de declarar `xsl`, `c`, `dc` i `exclude-result-prefixes="c dc"`; ha d'usar `xsl:output` HTML UTF-8 amb `doctype-system="about:legacy-compat"`.
3. Genera un `informe.html` amb títol procedent de `dc:title`, una taula amb codi, nom, preu i disponibilitat, i files ordenades pel nom.
4. Afig un resum amb `count()` i `sum()`. Usa `xsl:choose` per a la disponibilitat i almenys un `xsl:if` amb una condició significativa.
5. En `registre-transformacio.txt`, anota les tres ordres exactes de l'exemple guiat, el resultat observat de cadascuna i una incidència provocada i corregida relacionada amb un namespace o una ruta XPath.

**Criteris d'èxit:**

- [ ] `xmllint --nonet --noout --schema cataleg.xsd cataleg.xml` valida el document font.
- [ ] He comprovat separadament les metadades concretes, que cada nom té text no blanc i que tots els imports són EUR, tenen com a màxim dos decimals i són convertibles per XPath 1.0; l'XSD local no ho garantix.
- [ ] `xsltproc --nonet --novalid --output informe.html cataleg-informe.xsl cataleg.xml` genera l'eixida sense editar-la manualment.
- [ ] `xmllint --nonet --html --noout informe.html` completa l'anàlisi sintàctica local sense errors; sé que no substituïx una validació HTML actual.
- [ ] L'HTML generat té doctype i una única declaració de codificació UTF-8 en `head`.
- [ ] Totes les seleccions d'elements TecnoRiu usen el prefix local `c`; `@codi` i `@moneda` no en porten.
- [ ] El resum i les files de la taula coincidixen amb les dades de `cataleg.xml`.
- [ ] He comprovat manualment `lang`, `title`, `h1`, `caption`, capçaleres de columna i de fila en l'informe generat.
- [ ] El registre permet a una altra persona repetir la comprovació i entendre la incidència.

## Autoavaluació

Intenta respondre abans de desplegar cada solució.

1. Per què `/cataleg/producte` no selecciona els productes del catàleg de TecnoRiu?

    ??? success "Solució"
        Perquè `cataleg` i `producte` estan en el namespace per defecte `https://tecnoriu.example/ns/cataleg`. En XPath, un nom sense prefix busca elements sense namespace. Cal declarar un prefix local, per exemple `c`, i escriure `/c:cataleg/c:producte`.

2. Per què `@codi` no s'escriu `@c:codi`?

    ??? success "Solució"
        Perquè el namespace per defecte no s'aplica als atributs sense prefix. En `<producte codi="TR-101">`, `codi` no té namespace i XPath el selecciona amb `@codi`. El mateix passa amb `@moneda`.

3. Quina diferència hi ha entre `/c:cataleg/c:producte/c:nom` i `c:nom`?

    ??? success "Solució"
        La primera és una ruta absoluta des de l'arrel i selecciona els noms de tots els productes. La segona és relativa al node de context; dins d'una plantilla de producte selecciona solament el nom d'eixe producte.

4. Quin és el risc d'usar `//c:producte` en lloc de `/c:cataleg/c:producte`?

    ??? success "Solució"
        `//c:producte` selecciona qualsevol producte descendent, fins i tot si en el futur n'hi ha dins d'una altra secció. La ruta explícita documenta l'estructura esperada i evita seleccions involuntàries.

5. Per a què servixen `xsl:apply-templates` i `xsl:template match="c:producte"` junts?

    ??? success "Solució"
        `xsl:apply-templates` selecciona els productes i delega el processament. La plantilla que coincidix amb `c:producte` definix la fila HTML que es genera per a cadascun. Dins d'ella, el context és un producte.

6. Quines comprovacions cal fer abans de publicar l'informe?

    ??? success "Solució"
        Valida la font amb `xmllint --nonet --noout --schema cataleg.xsd cataleg.xml` i comprova les metadades, els noms i els imports que l'XSD no garantix. Transforma amb `xsltproc --nonet --novalid --output informe.html cataleg-informe.xsl cataleg.xml`, analitza l'eixida amb `xmllint --nonet --html --noout informe.html` i revisa'n les dades i l'accessibilitat de la taula. L'anàlisi tolerant no substituïx una validació HTML actual.

## Resum operatiu i recursos

**Valida l'XML font → declara `c` i `dc` en l'XSL → selecciona amb XPath segons el context → aplica plantilles i ordenació → genera l'HTML → comprova l'eixida sense editar-la a mà.**

- XPath selecciona nodes d'un arbre; una ruta pot ser absoluta o relativa al node de context.
- Els elements TecnoRiu estan en un namespace per defecte: en XPath/XSLT cal un prefix local, com `c:`. Els atributs `@codi` i `@moneda` no tenen prefix.
- Els predicats filtren nodes; `position()`, `count()`, `string()`, `normalize-space()`, `contains()`, `starts-with()`, `number()` i `sum()` resolen consultes habituals en XPath 1.0.
- XSLT separa font, regles de transformació i eixida. Les plantilles eviten repetir la mateixa estructura per a cada producte.
- Una transformació fiable valida la font, usa fitxers locals de confiança, comprova els requisits no coberts per l'XSD i revisa l'HTML produït.

### Recursos per continuar

- [W3C: XPath 1.0](https://www.w3.org/TR/1999/REC-xpath-19991116/): especificació de rutes, predicats, context i funcions.
- [W3C: XSL Transformations (XSLT) Version 1.0](https://www.w3.org/TR/1999/REC-xslt-19991116/): referència de plantilles, instruccions i transformacions.
- [Documentació de `xsltproc` a libxslt](https://gnome.pages.gitlab.gnome.org/libxslt/xsltproc.html): ús del processador XSLT en línia d'ordres.
- [Documentació de `xmllint` a libxml2](https://gnome.pages.gitlab.gnome.org/libxml2/xmllint.html): opcions per validar XML i analitzar HTML.
- [Unitat 4: Validació XML](04-validacio-xml.md): contracte XSD del document que transforma esta unitat.
