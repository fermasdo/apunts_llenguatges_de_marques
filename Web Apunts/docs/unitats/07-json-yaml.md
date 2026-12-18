# 7. JSON, YAML, esquemes i APIs

En esta unitat, de **tres setmanes orientatives**, representaràs dades en JSON, descriuràs una configuració YAML i interpretaràs una resposta HTTP. És una proposta metodològica de l'[itinerari](index.md), no una temporalització oficial. Partim de l'XML i els namespaces de la unitat 3, la validació de la 4, les transformacions de la 5 i la publicació estàtica de la 6.

<div class="grid cards" markdown>

-   **Punt de partida**

    ---

    Coneixes el catàleg XML de TecnoRiu i la diferència entre sintaxi, contracte i transformació.

-   **Producció final**

    ---

    Publicaràs individualment dades JSON fictícies, amb un esquema i un registre de proves; també interpretaràs una resposta HTTP simulada localment.

</div>

## Propòsit i resultats observables

JSON i YAML són formats de serialització: representen dades com a text per guardar-les o intercanviar-les. No són llenguatges de marques com XML. **JSON Schema** descriu restriccions sobre dades JSON; una **API** és una interfície amb regles perquè programes intercanvien informació. Esta unitat es relaciona orientativament amb el **RA1** i incorpora ampliacions pràctiques segons l'itinerari: no establix requisits curriculars ni criteris oficials.

En acabar podràs:

- [ ] representar objectes, llistes i valors tipats en JSON i comparar-los amb XML;
- [ ] explicar un mapatge de dades i conservar imports exactes i monedes;
- [ ] escriure configuració YAML i identificar ambigüitats de tipus;
- [ ] validar amb JSON Schema Draft 2020-12 i provar errors i límits del contracte;
- [ ] distingir sintaxi, validació i regles addicionals de negoci;
- [ ] interpretar una petició GET i una resposta HTTP sense confondre un fitxer publicat amb una API dinàmica.

## Activació: les mateixes dades en un altre format

TecnoRiu vol compartir el seu catàleg XML amb una aplicació que espera JSON. L'aplicació necessita el codi, el nom, el preu amb moneda i la disponibilitat de cada producte. Abans de continuar: com representaries diversos productes, com distingiries `no` de l'absència d'una dada i què passaria si copiàrem un preu sense la moneda?

Primer acordem el mapatge; després comprovem la sintaxi, validem el contracte i revisem les regles que l'esquema no cobrix. El fet que un text es puga llegir no garantix que les dades siguen correctes.

## 1. JSON: dades estructurades

Un **objecte** JSON associa noms de propietat a valors; una **llista** o *array* conté valors ordenats. Les claus dels objectes i les cadenes usen cometes dobles. Els valors poden ser objectes, llistes, cadenes, números, `true`, `false` o `null`. `null` és un valor explícit; no equival a una propietat absent. JSON no admet comentaris ni comes finals, i els noms de propietat han de ser únics per evitar interpretacions diferents.

| XML | JSON en esta unitat | Decisió |
|---|---|---|
| `producte` repetit | objectes en `productes` | La llista representa la repetició. |
| atribut `codi` | cadena `codi` | Conserva l'identificador, no la seua forma d'atribut. |
| `nom` | cadena `nom` | Conserva el text. |
| `preu` i atribut `moneda` | enter `preu_centims` i cadena `moneda` | Conserva import i unitat conjuntament. |
| `disponible` amb `sí` / `no` | booleà `true` / `false` | És una conversió acordada, no automàtica. |
| `dc:title`, `dc:creator`, `dc:language` | `titol`, `creador`, `idioma` | Es conserven els valors; les claus no tenen namespaces XML. |

JSON no distingix atributs d'elements ni té un mecanisme de namespaces equivalent al d'XML. El mapatge anterior és una decisió del nostre contracte, no una conversió universal; cal documentar les equivalències i possibles pèrdues.

### Exemple guiat: del catàleg XML al JSON

Seleccionem explícitament la **mostra de la unitat 5**, no la de la unitat 4: en esta última, el segon producte té moneda USD; en la 5 els tres preus són EUR. No estem convertint USD a EUR. Compara el [catàleg font de la unitat 5](05-xpath-xslt.md#3-exemple-guiat-informe-html-del-cataleg) amb el fitxer següent.

Per a cada preu de la mostra, expressem manualment l'import en cèntims sencers: `39.90 EUR` → `3990 EUR`, `29.50 EUR` → `2950 EUR` i `49.00 EUR` → `4900 EUR`. Així evitem errors d'arredoniment binari en operacions habituals amb decimals i conservem la moneda; el contracte limita esta representació a EUR i USD, amb dos decimals en esta pràctica. No s'ha de generalitzar a totes les monedes sense conéixer-ne la unitat menor.

En JavaScript, `Number` només representa amb seguretat tots els enters fins a `2^53 - 1` (`9007199254740991`): per damunt d'este límit, valors diferents poden confondre's. El nostre esquema fixa un màxim didàctic molt menor, **100000000 cèntims per producte** (1000000.00 EUR o USD). Un import individual acceptat es pot representar exactament com a enter en `Number`, però això no garantix que totes les operacions siguen exactes: les sumes o multiplicacions poden superar el límit segur, i dividir per 100 pot produir aproximacions binàries. Comprova els límits dels resultats i usa aritmètica adequada abans de presentar o operar amb imports.

Guarda este contingut UTF-8 com a `cataleg.json` en una carpeta de treball:

```json title="cataleg.json"
{
  "titol": "Catàleg de tardor de TecnoRiu",
  "creador": "TecnoRiu",
  "idioma": "ca",
  "productes": [
    {
      "codi": "TR-101",
      "nom": "Teclat compacte",
      "preu_centims": 3990,
      "moneda": "EUR",
      "disponible": true
    },
    {
      "codi": "TR-205",
      "nom": "Ratolí vertical",
      "preu_centims": 2950,
      "moneda": "EUR",
      "disponible": false
    },
    {
      "codi": "TR-310",
      "nom": "Suport USB-C",
      "preu_centims": 4900,
      "moneda": "EUR",
      "disponible": true
    }
  ]
}
```

La primera entrada conserva el codi i el nom de l'XML; `sí` passa al booleà `true`, no a la cadena `"true"`. La segona passa de `no` a `false`. L'objecte arrel agrupa metadades i llista. Esta transcripció manual és útil per aprendre i comparar valors, però **no és una transformació automatitzada ni una font única**: si canvia l'XML, el JSON no s'actualitzarà. En producció caldria decidir una font de veritat, generar l'altra representació de manera reproduïble i provar-ne el mapatge.

### Comprovar la sintaxi

Amb Python 3.10 o posterior, obri una terminal en la carpeta del fitxer. Usa **Terminal** en macOS/Linux o **PowerShell** en Windows; no uses estes instruccions de PowerShell en `cmd`. En macOS/Linux:

```console
python3 --version
python3 -m json.tool cataleg.json
```

En PowerShell, amb el llançador `py` de Python instal·lat:

```powershell
py -3 --version
py -3 -m json.tool cataleg.json
```

Comprova que la versió mostrada és 3.10 o posterior. Si `py` no està disponible o no troba Python, consulta el professorat per configurar-lo abans de continuar.

La segona ordre mostra el JSON formatat si pot analitzar-lo; en cas d'error indica la posició aproximada. **No valida el contracte** i el parser estàndard de Python accepta extensions com `NaN` i claus duplicades: una eixida correcta de `json.tool` no garantix JSON interoperable. Més avant usarem una lectura estricta que rebutja els dos casos.

## 2. YAML: configuració llegible

YAML és habitual per a configuració. Un **escalar** és un valor individual, com una cadena o un número. La sagnia d'espais expressa estructura: no uses tabuladors per a sagnar. Els guions introduïxen elements d'una llista. Fora de cadenes entre cometes, `#` inicia un comentari quan està en posició de separació, per exemple després d'un espai: `abc#def` és un únic valor de text, mentre que `abc # comentari` té el valor `abc` seguit d'un comentari.

```yaml title="configuracio.yaml"
# Configuració fictícia de lectura local
cataleg: "cataleg.json"
idioma: "ca"
mode: "no"
versio: "1.0"
data_revisio: "2026-10-14"
mostrar_no_disponibles: false
columnes:
  - "nom"
  - "preu_centims"
  - "moneda"
```

`mode`, `versio` i `data_revisio` són cadenes perquè estan entre cometes; `mostrar_no_disponibles` és un booleà. Cita escalars que puguen semblar booleans, dates o números, com `"no"`, `"2026-10-14"` i `"1.0"`, quan vulgues text. YAML 1.1 i 1.2 diferixen en la interpretació d'alguns escalars: per exemple, `no` sense cometes pot ser booleà en implementacions basades en regles 1.1. No pressuposes que tots els parsers tracten igual el mateix text; consulta la versió i les regles de l'eina.

Per a la pràctica, instal·larem **PyYAML 6.0.2** en un entorn aïllat a la secció següent. El seu `safe_load` utilitza resolucions de tipus pròpies, incloent-hi comportaments de YAML 1.1, i no garantix compatibilitat completa amb YAML 1.2. Guarda també este programa com a `llig_yaml.py` en la mateixa carpeta:

```python title="llig_yaml.py"
from pathlib import Path

import yaml

configuracio = yaml.safe_load(Path("configuracio.yaml").read_text(encoding="utf-8"))
print(configuracio)
```

Després de preparar i activar l'entorn de la secció següent, executa des de la carpeta dels fitxers:

```console
python llig_yaml.py
```

El resultat és un diccionari de Python: `mode` és la cadena `'no'` i `mostrar_no_disponibles` és `False`. `safe_load` evita construir objectes Python arbitraris mitjançant les etiquetes habitualment perilloses; usa'l en lloc de carregadors insegurs i treballa amb fitxers de confiança. **Segura no vol dir validada**: no comprova si existix el catàleg, si les claus són les esperades o si els valors tenen sentit. Per a dades externes calen també límits de recursos i validació apropiada.

## 3. JSON Schema: un contracte verificable

Un esquema JSON és un document JSON que declara regles sobre altres dades. Com un XSD, separa el contracte de la mostra, però utilitza el model de dades JSON. Usarem **JSON Schema Draft 2020-12** i la biblioteca Python `jsonschema` **4.23.0**. L'esquema següent exigix metadades, almenys un producte i camps de producte coneguts; els preus han de ser enters entre 0 i 100000000 cèntims, inclosos.

Guarda'l en la mateixa carpeta com a `cataleg.schema.json`:

```json title="cataleg.schema.json"
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["titol", "creador", "idioma", "productes"],
  "additionalProperties": false,
  "properties": {
    "titol": {"type": "string", "minLength": 1},
    "creador": {"type": "string", "minLength": 1},
    "idioma": {"const": "ca"},
    "productes": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["codi", "nom", "preu_centims", "moneda", "disponible"],
        "additionalProperties": false,
        "properties": {
          "codi": {"type": "string", "pattern": "^TR-[0-9]{3}$", "minLength": 6, "maxLength": 6},
          "nom": {"type": "string", "minLength": 1},
          "preu_centims": {"type": "integer", "minimum": 0, "maximum": 100000000},
          "moneda": {"enum": ["EUR", "USD"]},
          "disponible": {"type": "boolean"}
        }
      }
    }
  }
}
```

| Paraula clau | Funció en el contracte |
|---|---|
| `$schema` | Identifica el dialecte de l'esquema, no valida les dades per si sol. |
| `required`, `properties` | Exigixen propietats i definixen les seues regles. |
| `additionalProperties: false` | Rebutja propietats no declarades en eixe objecte. |
| `items`, `minItems` | Restringixen els elements de la llista i exigixen almenys un producte. |
| `type`, `minimum`, `maximum`, `pattern`, `enum`, `const` | Restringixen tipus, mínim i màxim, forma del codi i valors permesos. |

Per exemple, `"preu_centims": "3990"` és una cadena i falla: no és un enter. `minLength: 1` rebutja una cadena buida, però no una cadena només d'espais. L'esquema tampoc comprova que dos productes tinguen codis diferents: `uniqueItems` compararia objectes complets, no sols el camp `codi`.

En esta aplicació afegim una regla de **lectura del catàleg**: tots els seus números s'han d'escriure com a literals enters, sense punt decimal ni exponent. Així `3990` s'accepta en la lectura, però `3990.0` i `399e1` es rebutgen abans de validar. No és una regla de JSON ni de JSON Schema: els tres són literals JSON vàlids i JSON Schema considera `3990.0` un enter matemàtic. La restricció és adequada a este catàleg, l'únic camp numèric del qual representa cèntims sencers; no és una regla general per a altres documents.

La distinció importa perquè el `json.loads` habitual convertix els literals amb fracció o exponent a `float` abans que el validador els veja. Per exemple, pot arredonir `100000000.000000001` a `100000000.0` i `-1e-400` a `-0.0`: així una comprovació posterior podria acceptar valors que en el text original sobrepassen el màxim o són negatius. Els rebutjarem en la lectura, sense passar-los a `float`.

### Preparar les eines sense modificar MkDocs

En la carpeta de treball separada del projecte MkDocs que conté els fitxers, comprova Python i crea un entorn virtual. Cal `pip`, accés als paquets i versions compatibles; si no estan disponibles, consulta el professorat. En macOS/Linux, executa en Terminal:

```console
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jsonschema==4.23.0 PyYAML==6.0.2
python -m pip show jsonschema PyYAML
```

En Windows, executa en **PowerShell**, no en `cmd`:

```powershell
py -3 --version
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
python -m pip install jsonschema==4.23.0 PyYAML==6.0.2
python -m pip show jsonschema PyYAML
```

La versió ha de ser 3.10 o posterior. Si PowerShell bloqueja `Activate.ps1` per la seua política d'execució, consulta el professorat; no canvies la política sense autorització. En qualsevol de les dos terminals, les ordres posteriors amb `python` pressuposen este entorn activat i la carpeta de treball actual. Les versions fixades són les utilitzades en estos exemples; `pip show` permet comprovar-les. No afegisques estes dependències als requisits de MkDocs. Quan acabes, `deactivate` ix de l'entorn.

### Validació estricta i proves negatives

Guarda este programa com a `comprova.py` junt amb els dos JSON. Llig en UTF-8, rebutja `NaN` i claus duplicades en els dos fitxers, i rebutja literals amb fracció o exponent **només en el catàleg**. Comprova l'esquema i valida les dades i la unicitat dels codis abans d'executar les proves. Les proves usen documents independents o còpies de les dades en memòria: no modifiquen els fitxers.

```python title="comprova.py"
import copy
import json
from pathlib import Path

from jsonschema import Draft202012Validator, FormatChecker


def rebutja_constant(valor):
    raise ValueError(f"Constant no permesa en JSON: {valor}")


def objecte_sense_duplicats(parells):
    resultat = {}
    for clau, valor in parells:
        if clau in resultat:
            raise ValueError(f"Clau duplicada: {clau}")
        resultat[clau] = valor
    return resultat


def rebutja_fraccio_o_exponent(literal):
    raise ValueError(f"El catàleg només admet literals enters: {literal}")


def llig_json(text, *, es_cataleg=False):
    opcions = {
        "parse_constant": rebutja_constant,
        "object_pairs_hook": objecte_sense_duplicats,
    }
    if es_cataleg:
        opcions["parse_float"] = rebutja_fraccio_o_exponent
    return json.loads(text, **opcions)


esquema = llig_json(Path("cataleg.schema.json").read_text(encoding="utf-8"))
text_cataleg = Path("cataleg.json").read_text(encoding="utf-8")
cataleg = llig_json(text_cataleg, es_cataleg=True)
Draft202012Validator.check_schema(esquema)
validador = Draft202012Validator(esquema, format_checker=FormatChecker())
validador.validate(cataleg)
print("Catàleg: vàlid segons l'esquema")

codis = [producte["codi"] for producte in cataleg["productes"]]
if len(codis) != len(set(codis)):
    raise ValueError("Hi ha codis de producte duplicats")
print("Codis: únics")

for literal in ["100000000.000000001", "-1e-400"]:
    text_prova = f'{{"preu_centims": {literal}}}'
    try:
        llig_json(text_prova, es_cataleg=True)
    except ValueError as error:
        if str(error) != f"El catàleg només admet literals enters: {literal}":
            raise
        print(f"Error de lectura esperat: {error}")
    else:
        raise AssertionError(f"No s'ha rebutjat el literal {literal}")

for camp, valor in [
    ("preu_centims", -1),
    ("preu_centims", 100000001),
    ("disponible", "true"),
    ("moneda", "GBP"),
]:
    mostra = copy.deepcopy(cataleg)
    mostra["productes"][0][camp] = valor
    errors = list(validador.iter_errors(mostra))
    if not errors:
        raise AssertionError(f"No s'ha detectat l'error en {camp}")
    print(f"Prova negativa {camp}={valor!r}: rebutjada")

for limit in [0, 100000000]:
    mostra = copy.deepcopy(cataleg)
    mostra["productes"][0]["preu_centims"] = limit
    validador.validate(mostra)
    print(f"Límit {limit}: acceptat")
```

```console
python comprova.py
```

Primer es comprova el catàleg real contra l'esquema i se'n comproven els codis. Després, el programa prova la mateixa funció de lectura amb **dos documents JSON mínims independents**, construïts en memòria. No són catàlegs complets i no s'envien a validar contra l'esquema: comproven només que cada literal es rebutja en la lectura, abans de qualsevol validació d'eixe document. Esperem estos errors, capturats expressament perquè la resta de proves continue:

```text
Error de lectura esperat: El catàleg només admet literals enters: 100000000.000000001
Error de lectura esperat: El catàleg només admet literals enters: -1e-400
```

Les quatre proves negatives de l'esquema han de ser rebutjades i els dos límits acceptats. Les proves de lectura no depenen dels preus ni dels espais del catàleg real. Si falla la lectura real, la validació o la unicitat, Python mostra un error i acaba abans d'executar les proves.

`parse_float` rep el literal original amb punt o exponent i el rebutja abans que es convertisca a `float`; els literals enters es processen com a `int`. L'esquema es llig separadament **sense** esta prohibició de literals decimals. Si un esquema futur usa decimals, cal triar i provar una estratègia de precisió adequada també per a eixos nombres: la lectura ordinària de Python amb `float` no garantix precisió decimal exacta.

Per provar la regla addicional d'unicitat:

1. Crea una carpeta de proves separada i copia-hi **els tres fitxers** `cataleg.json`, `cataleg.schema.json` i `comprova.py` sense canviar-ne els noms.
2. En la còpia de `cataleg.json`, repetix `TR-101` en un altre producte. Mantín intacta la mostra original.
3. Amb l'entorn virtual encara activat, canvia el directori actual de la terminal a la carpeta de proves i executa `python comprova.py` allí: el programa llig els dos JSON del directori actual.

L'esquema accepta els codis repetits, però la comprovació addicional falla amb `Hi ha codis de producte duplicats`. Torna a la carpeta de treball original per a la resta d'ordres.

El nostre esquema no conté dates. En un altre esquema, `"format": "date"` **no necessàriament s'exigix automàticament**: depén del dialecte i del validador. En `jsonschema` 4.23.0 cal activar `FormatChecker`, com fa el programa anterior, i disposar del suport del format; prova tant una data real com una d'impossible. Guarda esta comprovació independent com a `comprova_dates.py`:

```python title="comprova_dates.py"
from jsonschema import Draft202012Validator, FormatChecker

esquema = {"type": "string", "format": "date"}
validador = Draft202012Validator(esquema, format_checker=FormatChecker())
print(validador.is_valid("2026-10-14"))
print(validador.is_valid("2026-02-30"))
```

Amb l'entorn activat, executa-la des de la carpeta on l'has guardada:

```console
python comprova_dates.py
```

Ha d'imprimir `True` i `False`, en línies separades. El format comprova la data com a valor, però no que siga una data d'alta raonable per al negoci. Una validació reeixida tampoc confirma que un preu siga el real o que una URL siga accessible.

## 4. HTTP GET: interpretar una resposta

Una API HTTP pot definir URL, mètodes, formats i significat dels resultats. **HTTP** és el protocol d'intercanvi; `GET` demana una representació d'un recurs. Una resposta inclou un codi d'estat, capçaleres i, habitualment, un cos. Per exemple, `200 OK` indica èxit; `404 Not Found`, que el servidor no ha trobat el recurs. `Content-Type` comunica el tipus del cos, com `application/json`; no garantix que el cos siga JSON vàlid ni que complisca l'esquema.

### Simulació local amb un fitxer estàtic

En una terminal, des de la carpeta que conté `cataleg.json`, inicia un servidor local de Python:

```console
python -m http.server 8000 --bind 127.0.0.1
```

En una altra terminal, amb `curl` disponible, consulta el recurs i després un nom inexistent. En Terminal de macOS/Linux:

```console
curl -i http://127.0.0.1:8000/cataleg.json
curl -i http://127.0.0.1:8000/inexistent.json
```

En PowerShell usa `curl.exe`, per evitar que `curl` es resolga com un àlies d'una altra ordre:

```powershell
curl.exe -i http://127.0.0.1:8000/cataleg.json
curl.exe -i http://127.0.0.1:8000/inexistent.json
```

Si `curl` o `curl.exe` no està disponible, consulta el professorat per instal·lar-lo o usar una alternativa que mostre estat i capçaleres.

La primera resposta ha d'indicar `200`, `Content-Type: application/json` i el cos del catàleg; la segona, `404`, habitualment amb una pàgina HTML d'error. Les capçaleres exactes depenen de la versió i el sistema. `-i` mostra capçaleres i cos. Atura el servidor amb `Ctrl+C` en la primera terminal. Si el port està ocupat, tria'n un altre i canvia'l també en les dos URL.

El servidor servix un **fitxer estàtic**: simula una resposta HTTP amb JSON, però no implementa una API dinàmica ni consultes d'inventari. Escolta només en `127.0.0.1`, l'adreça local, i exposa els fitxers de la carpeta servida: usa només dades fictícies i cap secret. Amb serveis remots, consulta la documentació i els permisos, comprova estat i `Content-Type`, utilitza HTTPS amb verificació de certificat i no envies dades personals ni credencials a serveis desconeguts. La resposta `200` no substituïx la validació del cos.

## 5. Diagnòstic: de l'error a la causa

| Símptoma | Causa possible | Comprova primer |
|---|---|---|
| Error de lectura JSON | Coma final, cometes simples, clau repetida o literal decimal/exponencial prohibit en este catàleg | Missatge i lectura estricta; la restricció de literals és pròpia de l'aplicació, no de JSON. |
| L'esquema rebutja un valor | Número escrit com a cadena, camp absent o moneda no permesa | Ruta de l'error, tipus real i `required`/`enum`. |
| Un YAML dona un tipus inesperat | Escalar ambigu o sagnia incorrecta | Cometes, espais i versió/regles del parser. |
| Dos codis iguals passen l'esquema | No hi ha una regla sobre eixe camp entre objectes | Executa la comprovació addicional d'unicitat. |
| `404` o cos HTML | Ruta incorrecta o fitxer absent | URL, carpeta servida, estat i `Content-Type` abans de parsejar. |
| No es pot connectar | Servidor parat o port diferent | Terminal del servidor, port i adreça local. |

Conserva l'ordre, el missatge i la ruta del fitxer; canvia una cosa cada vegada i repetix la prova. No publiques captures amb dades privades.

## 6. Pràctica graduada

### Activitat 1. Llegir i comparar

**Objectiu:** identificar el mapatge i els tipus. **Punt de partida:** l'XML de la unitat 5 i el `cataleg.json` guiat. **Resultat:** una taula amb els cinc camps de cada producte i la seua correspondència XML/JSON. Explica per què `false` no és `"false"` i per què el segon preu no s'ha convertit de USD. **Èxit:** els tres codis, imports i disponibilitats coincidixen amb la mostra seleccionada.

### Activitat 2. Modificar i diagnosticar

**Objectiu:** distingir lectura i validació. **Punt de partida:** còpies dels dos JSON i `comprova.py`. **Resultat:** registre de quatre proves: fitxer original, preu negatiu, camp obligatori absent i codi duplicat. Per a cada prova, anota canvi, ordre, resultat esperat i resultat real. **Èxit:** l'original passa; les dos primeres alteracions les rebutja l'esquema i l'última la rebutja la comprovació d'unicitat. No alteres l'original.

### Activitat 3. Configurar i consultar

**Objectiu:** interpretar tipus YAML i HTTP. **Punt de partida:** `configuracio.yaml` i el servidor local. **Resultat:** explica el tipus de `mode` i de `mostrar_no_disponibles`; registra estat, `Content-Type` i significat de les dos respostes GET. **Èxit:** distingixes resposta correcta, recurs absent i validació del cos.

## Minirepte: dades pròpies publicades

**Objectiu:** publicar una representació JSON pròpia i demostrar-ne la qualitat. **Punt de partida:** un projecte web individual fictici i els exemples de la unitat. Tria dades no personals i documenta la seua font o el seu caràcter fictici. Si reutilitzes XML, explica el mapatge i com mantindràs una font de veritat; no afirmes que una còpia manual es regenera automàticament.

**Producte observable:** fitxer JSON amb almenys tres registres, esquema Draft 2020-12 adaptat, mostra invàlida o proves negatives, i registre amb ordres, versions, resultats, URL pública i comprovacions. Publica el JSON en el teu lloc individual, accessible sense iniciar sessió, i posa-hi un enllaç visible. Comprova la URL real, l'estat i el `Content-Type`; obtín el cos i valida'l contra l'esquema local. Pots adaptar `comprova.py` als noms i camps propis i executar-lo en una carpeta de proves amb el cos descarregat. Anota qualsevol discrepància entre el fitxer local i el publicat. Una URL que servix JSON estàtic **no és per això una API dinàmica**.

**Criteris d'èxit:** dades i tipus coherents, lectura estricta, esquema vàlid, mostra bona acceptada i almenys una alteració rebutjada per la causa prevista; les regles no cobertes, com la unicitat d'IDs, es proven a banda. No inclogues dades personals, credencials ni contingut privat; revisa també si la URL o el compte t'identifiquen.

**Contingència:** si no pots publicar, consulta el professorat, conserva els fitxers i proves locals i registra el problema. Marca com a pendents la URL real i les comprovacions remotes; la simulació local no equival a una publicació. Completa-les quan siga possible.

### Connexió amb el repte 3

El [repte 3: catàleg interoperable](../reptes/index.md#repte-3-cataleg-interoperable) demana **sis dispositius** amb identificador, categoria, fabricant, model, estat, data d'alta i persona o ubicació responsable no identificable. No són els tres productes ni els camps del catàleg de TecnoRiu. Adapta el teu mapatge i esquema a eixos camps, amb dades fictícies pròpies; no inventes valors com si foren dades ja proporcionades. Comprova els identificadors únics i les dates reals amb proves negatives, i conserva les transformacions reproduïbles exigides pel repte.

## Autoavaluació

Abans de consultar les respostes, explica-les amb les teues paraules:

1. Per què `json.tool` no és suficient per garantir un JSON interoperable?
2. Què es perd si representem un preu sense moneda? Per què usem cèntims sencers?
3. Quina diferència hi ha entre carregar YAML amb `safe_load` i validar-ne el contingut?
4. L'esquema del catàleg impedix codis duplicats? I `format: date` sempre comprova la data?
5. Què pots concloure d'un `200` amb `Content-Type: application/json`? És necessàriament una API dinàmica?

Si vols imprimir les respostes, obri primer el desplegable següent en el navegador i després inicia la impressió.

??? success "Comprova les respostes"
    1. Analitza el text però accepta `NaN` i claus duplicades; tampoc aplica un esquema.
    2. Falta la unitat monetària; els enters dins del límit acordat representen exactament cada import en unitats menors, però no garantixen que totes les operacions posteriors siguen exactes.
    3. `safe_load` limita la construcció d'objectes, però no verifica l'estructura ni el significat de la configuració.
    4. No: cal una comprovació addicional dels codis. La comprovació de dates depén del validador i la configuració; amb `jsonschema` cal activar `FormatChecker`.
    5. El servidor declara èxit i tipus JSON; encara cal llegir i validar el cos. Pot ser un fitxer estàtic.

## Resum operatiu i recursos

1. Acorda camps, tipus, monedes i mapatge amb la font.
2. Llig el JSON estrictament; valida'l amb l'esquema i prova casos invàlids.
3. Comprova a banda les regles no cobertes i documenta les transformacions.
4. En HTTP, revisa estat i capçaleres abans de validar el cos; no confundisques publicació amb API.

- [JSON: RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) i [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12).
- [Documentació de `jsonschema` 4.23.0](https://python-jsonschema.readthedocs.io/en/v4.23.0/) i [formats](https://python-jsonschema.readthedocs.io/en/v4.23.0/validate/#validating-formats).
- [Especificació YAML 1.2.2](https://yaml.org/spec/1.2.2/) i [documentació de PyYAML](https://pyyaml.org/wiki/PyYAMLDocumentation).
- [Semàntica HTTP: RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) i [servidor HTTP de Python](https://docs.python.org/3/library/http.server.html).
