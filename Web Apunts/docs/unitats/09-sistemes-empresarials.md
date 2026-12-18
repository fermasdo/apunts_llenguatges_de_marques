# 9. Sistemes de gestió empresarial i integració

En esta unitat prepararàs una integració del catàleg fictici de TecnoRiu amb **Odoo Community 18** en un laboratori local. La vinculació amb **RA7** és la correspondència docent provisional de l'[itinerari](index.md), no una citació normativa. Les **tres setmanes orientatives** són una decisió metodològica: una per a processos i entorn, una per al mapatge i la importació, i una per a permisos, recuperació i repte.

Partim de namespaces i validació XML, XPath i transformacions de la [unitat 5](05-xpath-xslt.md), i dels dos catàlegs i la persistència de la [unitat 8](08-consulta-emmagatzematge.md). Se suposa que saps usar un terminal, guardar fitxers UTF-8 i validar amb `xmllint`. Docker i Odoo no són coneixements previs imprescindibles. Esta unitat prepara el [repte 4](../reptes/index.md#repte-4-integracio-de-sistemes).

!!! warning "Guia pendent de prova en funcionament"
    La configuració Compose s'ha revisat sintàcticament, però el servei Docker no estava disponible en preparar la guia. **No s'han verificat l'arrancada, la interfície ni les operacions d'Odoo.** Els passos d'interfície es basen en documentació i codi oficials; el professorat ha de validar-los en l'entorn abans de fer-los servir. Si falla una dependència, registra el bloqueig i deixa pendents les proves reals: una simulació no és una importació ni una restauració executada.

## Propòsit i resultats observables

En acabar podràs:

- [ ] diferenciar ERP i CRM i descriure un procés que compartix dades entre àrees;
- [ ] preparar un laboratori local amb dades fictícies, identificant-ne els límits de seguretat;
- [ ] validar dos XML, documentar-ne el mapatge i generar un CSV amb identificadors estables;
- [ ] planificar i comprovar una importació, una exportació i una possible actualització sense confondre proves amb resultats observats;
- [ ] contrastar permisos efectius i documentar una incidència;
- [ ] distingir persistència, còpia i restauració, i provar la recuperació d'un adjunt en una base nova.

## Activació: una venda, diverses àrees

TecnoRiu rep dos catàlegs XML. L'equip comercial vol preparar ofertes amb els mateixos productes que consulta el magatzem. Si cada equip copia noms i preus, què passa quan només un dels dos actualitza un preu? El valor `disponible=sí` diu quantes unitats hi ha físicament?

Un **procés de negoci** és una seqüència d'activitats amb un objectiu i responsables: per exemple, atendre una oportunitat, preparar una oferta, confirmar una comanda i gestionar-ne el lliurament. Un **ERP** (*Enterprise Resource Planning*) integra dades i operacions de diverses àrees; un **CRM** (*Customer Relationship Management*) se centra en la relació comercial, oportunitats i seguiment. Un ERP pot incloure un CRM: no són necessàriament productes separats.

| Aspecte | ERP | CRM |
|---|---|---|
| Pregunta típica | Quins productes i processos intervenen en una comanda? | En quina fase està una oportunitat comercial? |
| Àrees habituals | Vendes, compres, inventari i finances, segons mòduls. | Contactes, oportunitats i activitats comercials. |
| Dada compartida | Producte i preu de venda. | Contacte i oportunitat que poden originar una oferta. |

Compartir dades reduïx còpies manuals, però una dada incorrecta també pot propagar-se. Un **mapatge** establix correspondències, conversions i regles entre origen i destinació. Un CSV és un intercanvi per lots; una **API** és una interfície programable que pot automatitzar consultes o operacions, amb autenticació i control d'errors. Ací usem CSV, no una API ni una connexió directa a PostgreSQL.

```text
XML validats → controls de negoci → CSV → importació Odoo → consulta/exportació
```

En paraules: validem els dos catàlegs, comprovem regles que l'XSD no cobrix, transformem les dades i contrastem el resultat del sistema destinatari. Els documents XML continuen sent la font d'esta pràctica.

## 1. Laboratori local

Un **contenidor** executa un servei a partir d'una imatge; Docker Compose descriu els serveis i la seua connexió. Un **volum** conserva dades fora del contenidor. Necessites macOS o Linux, **Python 3.11 o posterior**, `xmllint`, Docker Desktop instal·lat i **en marxa**, Docker Engine **servidor 28.0.0 o posterior**, Compose i connexió per descarregar les imatges. En Windows, consulta una adaptació de rutes i permisos: estes ordres són de shell macOS/Linux.

```console
docker version
docker compose version
python3 --version
xmllint --version
```

En `docker version`, busca **Server: Docker Engine → Version** i comprova que siga 28.0.0 o posterior; la versió de **Client** no demostra la del servidor. Si no mostra el servidor, o és anterior, para i consulta el professorat. Segons [Docker](https://docs.docker.com/engine/network/port-publishing/), en versions anteriors altres equips del mateix segment de xarxa L2 poden arribar a ports publicats en localhost. La versió exigida reduïx eixe risc, però no garantix aïllament amb qualsevol configuració. Comprova que el port local 8069 està lliure i que disposes d'espai per a les imatges i volums. Les imatges fixades són les oficials d'[Odoo](https://hub.docker.com/_/odoo) i [PostgreSQL](https://hub.docker.com/_/postgres); el digest fixa el contingut, però la disponibilitat de la imatge i l'arquitectura s'han de verificar al laboratori.

### Aïllament i secrets

Treballa en un ordinador de pràctiques propi, amb sessió protegida i **només informació pública o fictícia, mai dades personals ni confidencials**. La publicació `127.0.0.1` pretén limitar l'**entrada** web a la màquina amfitriona; PostgreSQL no publica cap port. No obstant això, la xarxa bridge d'este Compose **no bloqueja l'eixida**: Odoo i els serveis poden connectar amb l'exterior, segons la xarxa disponible. No configures correu, integracions ni serveis externs reals. Consulta les condicions del centre abans d'executar-lo.

Això **no** aïlla d'altres usuaris o processos locals, d'administradors, del daemon Docker ni d'altres contenidors amb accés a la xarxa. La configuració de Docker, encaminament directe, xarxa o sistema pot canviar l'abast efectiu; no assumisques que hi ha un tallafoc protector. HTTP local no és HTTPS. No uses este muntatge com a producció ni en un ordinador compartit sense autorització.

Els secrets de Compose ací són **fitxers locals no xifrats**, no un gestor segur de secrets. La carpeta privada limita l'accés per permisos del sistema; un administrador del host o del daemon encara pot llegir-los, i Docker Desktop pot tractar els permisos de manera diferent. El procés d'Odoo també pot exposar arguments de connexió a qui administre l'entorn. No compartisques, publiques, captures ni lliures secrets, còpies de base o registres que els continguen.

Crea una carpeta **nova**, fora del repositori i de carpetes sincronitzades, i entra-hi amb el terminal. Abans del **primer `up`**, amb el servidor Docker connectat, enumera els noms exactes de projectes, volums i xarxes. Les ordres només consulten; executa-les separadament i comprova que totes acaben sense error:

```console
docker compose ls -a --quiet
docker volume ls --format '{{.Name}}'
docker network ls --format '{{.Name}}'
```

Busca una coincidència **exacta** amb el projecte `tecnoriu9`, els volums `tecnoriu9_db_data` i `tecnoriu9_web_data` i la xarxa `tecnoriu9_default`. `docker compose ls -a` per si sol no detecta necessàriament volums o xarxes orfes després de `down`. Si qualsevol nom existix, o alguna consulta falla, **no inicies el projecte i no esborres res**. Tria un nom nou, per exemple `tecnoriu9a`, i repetix les tres consultes buscant exactament `tecnoriu9a`, `tecnoriu9a_db_data`, `tecnoriu9a_web_data` i `tecnoriu9a_default`. Usa un nom exclusivament teu, amb minúscules, dígits, guions o guions baixos, que comence per lletra minúscula o dígit. Substituïx `tecnoriu9` pel nom triat en **totes** les ordres `-p` posteriors. No compartisques el daemon amb altres persones que puguen crear estos noms simultàniament: la comprovació i `up` no són atòmics.

Guarda els tres fitxers següents en eixa carpeta. El primer inicialitza una sola vegada el rol de PostgreSQL que usa Odoo. Té `CREATEDB` per crear i restaurar bases de pràctica, però no és superusuari; este privilegi continua sent potent i no és adequat sense restriccions addicionals en producció.

```bash title="init-odoo-role.sh"
#!/bin/bash
set -e
export ODOO_ROLE_PASSWORD="$(< /run/secrets/odoo_db_password)"
psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<'SQL'
\getenv role_password ODOO_ROLE_PASSWORD
CREATE ROLE odoo WITH LOGIN CREATEDB NOSUPERUSER NOCREATEROLE NOREPLICATION PASSWORD :'role_password';
SQL
unset ODOO_ROLE_PASSWORD
```

```python title="prepare-secrets.py"
from pathlib import Path
import os
import secrets

private = Path(__file__).resolve().parent / "private"
private.mkdir(mode=0o700)  # Falla si ja existix: no substituïx secrets.
os.chmod(private, 0o700)
pg_password = secrets.token_urlsafe(32)
odoo_password = secrets.token_urlsafe(32)
master_password = secrets.token_urlsafe(32)

for name, content in {
    "pg_admin_password": pg_password,
    "odoo_db_password": odoo_password,
    "odoo.conf": (
        "[options]\n"
        "addons_path = /mnt/extra-addons\n"
        "data_dir = /var/lib/odoo\n"
        "max_cron_threads = 0\n"
        f"admin_passwd = {master_password}\n"
    ),
}.items():
    path = private / name
    path.write_text(content + "\n", encoding="utf-8")
    os.chmod(path, 0o644)
print("Secrets creats en private/. La clau mestra està en private/odoo.conf.")
```

Els fitxers interiors són llegibles pel procés no privilegiat del contenidor; la protecció local depén de la carpeta `private` amb mode `700`. Les tres contrasenyes són generades independentment. La **contrasenya mestra** administra bases Odoo; no és la contrasenya del compte administrador de la interfície. Conserva-la confidencialment i no la canvies des de la interfície amb este fitxer muntat en mode només lectura. `max_cron_threads = 0` desactiva els fils de tasques programades d'esta instància durant tota la pràctica, també abans de les còpies. No desactiva altres processos o escriptures manuals.

```yaml title="compose.yaml"
services:
  db:
    image: postgres:15.20-bookworm@sha256:d92c2f848f70d30145b07216c61e4c92554ad21e9e71d501a9a508c88dc59982
    environment:
      POSTGRES_USER: pg_admin
      POSTGRES_DB: postgres
      POSTGRES_PASSWORD_FILE: /run/secrets/pg_admin_password
    volumes:
      - db_data:/var/lib/postgresql/data
      - ./init-odoo-role.sh:/docker-entrypoint-initdb.d/init-odoo-role.sh:ro
    secrets:
      - pg_admin_password
      - odoo_db_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U pg_admin -d postgres"]
      interval: 5s
      timeout: 3s
      retries: 30
  web:
    image: odoo:18.0-20261215@sha256:e8a19805ceb349f5b0755516a49adb367b95e40be1f479dd49a5c431c632a2aa
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8069:8069"
    environment:
      HOST: db
      USER: odoo
      PASSWORD_FILE: /run/secrets/odoo_db_password
    volumes:
      - web_data:/var/lib/odoo
      - ./private/odoo.conf:/etc/odoo/odoo.conf:ro
    secrets:
      - odoo_db_password

volumes:
  db_data:
  web_data:

secrets:
  pg_admin_password:
    file: ./private/pg_admin_password
  odoo_db_password:
    file: ./private/odoo_db_password
```

En la carpeta nova, executa una sola vegada `prepare-secrets.py`; no el tornes a executar per «arreglar» una base existent. El script d'inicialització de PostgreSQL només s'executa en un volum de dades **buit**. Canviar els fitxers de contrasenya després no canvia els rols ja creats.

```console
python3 prepare-secrets.py
docker compose -p tecnoriu9 config --quiet
docker compose -p tecnoriu9 up -d
docker compose -p tecnoriu9 ps
```

`config --quiet` comprova la configuració, no descarrega imatges ni prova serveis. `up -d` pot tardar; `ps` ha de mostrar els serveis en execució i la base saludable abans de seguir. Si fallen, consulta `docker compose -p tecnoriu9 logs` en privat: poden contindre informació sensible. No copies eixides amb secrets al lliurament.

Quan funcione, verifica amb el professorat la publicació efectiva del port i la configuració de xarxa. Si és factible i està autoritzat, prova des d'un altre equip de la mateixa xarxa l'accés a l'adreça de xarxa de l'amfitrió al port 8069 i, quan hi haja ruta, a l'adreça del contenidor; no introduïsques credencials des d'eixe equip. Registra adreces d'una manera no identificable i èxit, denegació o prova no realitzada. Una sola prova fallida no demostra aïllament en totes les rutes o configuracions. Si hi ha accés inesperat, detín la pràctica i consulta el centre.

### Primera entrada i persistència

Obri `http://127.0.0.1:8069/web/database/manager`. Segons el formulari d'Odoo 18, crea una base nova `tecnoriu_lab`, sense dades de demostració: introduïx la contrasenya mestra de `private/odoo.conf` de manera privada, un identificador fictici de laboratori i una contrasenya d'administració pròpia, forta i **diferent**. No uses correus ni telèfons reals; no actives serveis externs. Selecciona país/empresa amb moneda **EUR** i comprova-la abans d'importar; si no és EUR, detín-te i consulta el professorat. Verifica els noms i opcions reals del formulari abans de confirmar.

Instal·la l'aplicació **Sales** (Vendes), si no està instal·lada. La baixada inicial pot requerir xarxa. Anota versió i mòduls, sense credencials. L'entorn guarda PostgreSQL en `db_data` i el *filestore* —els fitxers d'adjunts d'Odoo— en `web_data`. Per comprovar persistència després de crear dades pròpies:

```console
docker compose -p tecnoriu9 down
docker compose -p tecnoriu9 up -d
docker compose -p tecnoriu9 ps
```

Torna a entrar i comprova les dades. `down` sense `-v` conserva els volums; no és una còpia independent. **No uses `docker compose down -v`**: elimina els volums del projecte i les dades que contenen. Tampoc uses ordres globals de neteja Docker. En acabar la pràctica, acorda amb el professorat la conservació o eliminació selectiva; abans d'eliminar res, identifica projecte i volums i comprova una còpia recuperable. La neteja és destructiva i no és necessària per seguir la unitat.

## 2. Mapatge: dels catàlegs al CSV

En una carpeta de treball pròpia, copia `cataleg.xml` de l'[exemple guiat de la unitat 5](05-xpath-xslt.md#3-exemple-guiat-informe-html-del-cataleg), `cataleg-hivern.xml` de la [unitat 8](08-consulta-emmagatzematge.md#2-preparar-i-validar-les-fonts) i l'[XSD de la unitat 4](04-validacio-xml.md#lesquema-complet) com a `cataleg.xsd`. No uses el catàleg alternatiu de la unitat 4: conté un preu en USD. Valida els dos documents locals de confiança, sense DTD ni entitats externes:

```console
xmllint --nonet --noout --schema cataleg.xsd cataleg.xml
xmllint --nonet --noout --schema cataleg.xsd cataleg-hivern.xml
```

Les dos ordres han d'indicar `validates`. `--nonet` no limita la lectura de fitxers locals i pot no tindre efecte en versions recents de libxml2. L'XSD no garantix codis únics entre documents ni moneda única. El programa següent aplica estes regles addicionals; **no substituïx la validació XSD**.

| Origen, respecte de cada `c:producte` | Columna candidata Odoo | Regla de la pràctica |
|---|---|---|
| `@codi` | `Internal Reference` | Codi no buit, únic entre els dos documents. |
| `@codi` | `External ID` | Prefix `tecnoriu.producte_` més el codi en minúscules, amb guió baix en lloc de guió. Clau estable i exclusiva d'esta integració. |
| `c:nom` | `Name` | Text no buit; el parser convertix `&amp;` en `&` i el mòdul CSV s'encarrega de citar-lo si cal. |
| `c:preu` | `Sales Price` | Decimal no negatiu amb punt i fins a dos decimals, sense símbols ni separador de milers. |
| `c:preu/@moneda` | Cap columna | Exigim `EUR` en totes les files **i** moneda de l'empresa EUR. No convertim divises. |
| `c:disponible` | Cap columna | Es comprova `sí`/`no`, però no es convertix en quantitat, estoc ni estat de venda. |
| `../dc:title`, `../dc:creator`, `../dc:language` | Cap columna | `..` puja al catàleg. Les metadades es conserven en les fonts XML. |

En estos XPath, `c` representa `https://tecnoriu.example/ns/cataleg` i `dc` representa `http://purl.org/dc/terms/`. Els atributs `@codi` i `@moneda` no tenen namespace.

Un identificador extern és una clau de correspondència amb Odoo, diferent de la referència comercial i de l'identificador intern de base de dades. No canvies la regla entre càrregues ni reutilitzes les claus per a altres registres. Les capçaleres són **candidates**: confirma el camp exacte en la pantalla d'importació d'esta instal·lació i idioma.

Tractem el preu com a preu de venda en EUR a efectes didàctics, sense impostos ni conversió; l'XML no especifica política fiscal. El separador decimal d'Odoo pot dependre de les opcions d'importació i de l'idioma: comprova la previsualització. Un valor com `39.90` no ha d'interpretar-se com `3990`. `Decimal` evita càlculs amb coma flotant en la transformació; no implica que tots els càlculs interns d'Odoo siguen decimals exactes. La disponibilitat comercial no informa de quantitat, ubicació ni moviments: no inventes estoc.

### Exemple guiat: generar quatre productes

La selecció és `/c:cataleg/c:producte`, com en XPath de la unitat 5, però ací usem `ElementTree` de Python per llegir **els dos** fitxers i `csv` per serialitzar les files. No filtrem per disponibilitat: també exportem `TR-205` perquè és un producte del catàleg, sense afirmar que es puga vendre o que hi haja existències.

Guarda `xml-a-csv.py` en la carpeta de treball. Usa només els fitxers de confiança descrits i no crees prèviament `productes-odoo.csv`: el mode `x` impedix sobreescriure'l. Si necessites regenerar-lo, conserva el resultat anterior amb un altre nom propi i torna a executar; no edites a mà el CSV generat.

```python title="xml-a-csv.py"
import csv
from decimal import Decimal
from pathlib import Path
import re
import xml.etree.ElementTree as ET

ns = {"c": "https://tecnoriu.example/ns/cataleg"}
fonts = [Path("cataleg.xml"), Path("cataleg-hivern.xml")]
files = []
codis = set()

for font in fonts:
    arrel = ET.parse(font).getroot()
    if arrel.tag != f"{{{ns['c']}}}cataleg":
        raise SystemExit(f"Arrel o namespace incorrecte: {font}")
    productes = arrel.findall("c:producte", ns)
    if not productes:
        raise SystemExit(f"Sense productes: {font}")
    for producte in productes:
        codi = producte.get("codi", "")
        nom = (producte.findtext("c:nom", default="", namespaces=ns)).strip()
        preu_node = producte.find("c:preu", ns)
        disponible = producte.findtext("c:disponible", default="", namespaces=ns).strip()
        if not re.fullmatch(r"TR-[0-9]{3}", codi) or codi in codis:
            raise SystemExit(f"Codi invàlid o duplicat: {codi}")
        if not nom or preu_node is None or preu_node.get("moneda") != "EUR":
            raise SystemExit(f"Nom, preu o moneda incorrectes: {codi}")
        preu = (preu_node.text or "").strip()
        if not re.fullmatch(r"[0-9]+(?:\.[0-9]{1,2})?", preu):
            raise SystemExit(f"Format de preu incorrecte: {codi}")
        if disponible not in {"sí", "no"}:
            raise SystemExit(f"Disponibilitat incorrecta: {codi}")
        codis.add(codi)
        identificador = "tecnoriu.producte_" + codi.lower().replace("-", "_")
        files.append([identificador, codi, nom, f"{Decimal(preu):.2f}"])

with open("productes-odoo.csv", "x", encoding="utf-8", newline="") as eixida:
    escriptor = csv.writer(eixida)
    escriptor.writerow(["External ID", "Internal Reference", "Name", "Sales Price"])
    escriptor.writerows(files)
print(f"Files generades: {len(files)}")
```

```console
python3 xml-a-csv.py
```

Amb les fonts indicades, s'esperen quatre files, en este orde; la terminació de línia pot variar:

```csv title="productes-odoo.csv: resultat esperat"
External ID,Internal Reference,Name,Sales Price
tecnoriu.producte_tr_101,TR-101,Teclat compacte,39.90
tecnoriu.producte_tr_205,TR-205,Ratolí vertical,29.50
tecnoriu.producte_tr_310,TR-310,Suport USB-C,49.00
tecnoriu.producte_tr_410,TR-410,Hub USB & HDMI,19.90
```

La suma dels **quatre preus unitaris** és 138.30 EUR; no és un valor d'inventari ni el total de disponibles de la unitat 8, que filtra `TR-205`. El CSV no conté la disponibilitat. Comprova també noms, codis, imports i els quatre identificadors, no sols el recompte.

## 3. Importar, contrastar i exportar

La [guia oficial d'importació de productes](https://www.odoo.com/documentation/18.0/applications/sales/sales/products_prices/products/import.html) situa l'operació en **Sales → Products → Products**. Els noms exactes poden variar amb l'idioma, permisos i mòduls. El procediment següent és una **candidatura a verificació**, no una execució observada:

1. Entra com a administració de la base personal, comprova EUR i obri la llista de productes de Sales. Usa una base sense productes de TecnoRiu previs; cerca els quatre codis abans de començar.
2. Des del menú d'accions de la llista, selecciona **Import records**, carrega `productes-odoo.csv` i comprova UTF-8, separador coma i punt decimal. Revisa la previsualització, especialment `Ratolí` i `Hub USB & HDMI`.
3. Associa explícitament les quatre columnes a **External ID**, **Internal Reference**, **Name** i **Sales Price** del producte, no a camps de variants o camps relacionats. Si no trobes una correspondència inequívoca, para i consulta el professorat. No importes cap columna d'estoc.
4. Executa **Test** abans d'**Import**. Si apareixen errors o valors inesperats, no importes: conserva el missatge sense dades sensibles, corregix la font o el mapatge, torna a validar i genera un CSV nou. Després d'un Test satisfactori, confirma **Import** una sola vegada.
5. Busca els quatre codis en la llista i compara noms i preus amb la taula anterior. Registra quants productes hi ha abans i després, filtres, resultat i incidències. Un Test satisfactori no substituïx esta comprovació posterior.

Per a l'informe, en la vista de llista selecciona explícitament els quatre registres amb referències `TR-101`, `TR-205`, `TR-310` i `TR-410`. Verifica que la selecció comprén exactament estes quatre referències abans d'usar l'acció d'exportació; si el filtre o la paginació ho impedix, exporta seleccions separades i comprova el conjunt, sense incloure registres aliens. Selecciona els camps referència, nom, preu i identificador extern; si està disponible, marca l'exportació compatible amb importació. Guarda el CSV amb un nom nou i compara les quatre files amb l'origen. Això és una **extracció/informe de productes**, no una còpia completa de la base. Si algun camp o acció no apareix, registra-ho en lloc d'atribuir-ho a un permís concret sense investigar.

### Conciliar els dos CSV per ID extern

**Conciliar** és comprovar que cada registre esperat té una única correspondència en l'exportació i que els camps coincidixen. L'orde de les files no importa. Dos fitxers amb quatre files i la mateixa suma poden tindre preus intercanviats.

Conserva l'exportació original. Prepara `exportacio.csv` en la carpeta de `productes-odoo.csv` amb estes regles:

- Usa UTF-8, coma entre camps i cometes dobles per als textos amb comes. Si reunixes diverses exportacions, conserva totes les files i una sola capçalera.
- Identifica els camps pel mapatge i ordena les columnes exactament així: `External ID,Internal Reference,Name,Sales Price`. Si cal, adapta les etiquetes traduïdes en la còpia. No substituïsques l'ID extern per l'ID intern.
- Usa preus no negatius amb punt decimal i fins a dos decimals, sense milers ni símbol de moneda. Si Odoo usa coma decimal, convertix només la columna de preu després de verificar el format regional. No arredonisques ni corregisques valors per fer-los coincidir. Anota les conversions.

Guarda este programa com a `concilia.py`. Indexa les files per clau abans de comparar els camps. Si una clau es repetix, no tria arbitràriament una de les files.

```python title="concilia.py"
import csv
from decimal import Decimal
import re
import sys

camps = ["External ID", "Internal Reference", "Name", "Sales Price"]

def indexa(ruta):
    dades = {}
    with open(ruta, encoding="utf-8-sig", newline="") as fitxer:
        lector = csv.reader(fitxer, strict=True)
        if next(lector, None) != camps:
            raise SystemExit(f"{ruta}: revisa la capçalera i el separador")
        for fila in lector:
            if len(fila) != 4 or not fila[0].strip():
                raise SystemExit(f"{ruta}:{lector.line_num}: fila incorrecta o ID buit")
            clau, ref, nom, preu = fila
            if not re.fullmatch(r"[0-9]+(?:\.[0-9]{1,2})?", preu):
                raise SystemExit(f"{ruta}:{lector.line_num}: format de preu incorrecte")
            dades.setdefault(clau, []).append((ref, nom, Decimal(preu)))
    return dades

if len(sys.argv) != 3:
    raise SystemExit("Ús: python3 concilia.py esperat.csv exportacio.csv")
esperat, observat = map(indexa, sys.argv[1:])
errors = []
for ruta, dades in zip(sys.argv[1:], (esperat, observat)):
    for clau, files in dades.items():
        if len(files) > 1:
            errors.append(f"{ruta}: clau duplicada: {clau}")
for clau in sorted(esperat.keys() - observat.keys()):
    errors.append(f"Clau absent en l'exportació: {clau}")
for clau in sorted(observat.keys() - esperat.keys()):
    errors.append(f"Clau sobrant en l'exportació: {clau}")
for clau in sorted(esperat.keys() & observat.keys()):
    a, b = esperat[clau], observat[clau]
    if len(a) == len(b) == 1:
        for camp, origen, desti in zip(camps[1:], a[0], b[0]):
            if origen != desti:
                errors.append(f"{clau} · {camp}: esperat {origen!r}, observat {desti!r}")
if errors:
    raise SystemExit("\n".join(errors))
if not esperat:
    raise SystemExit("No hi ha dades per a conciliar")
print(f"Claus conciliades: {len(esperat)}")
```

```console
python3 concilia.py productes-odoo.csv exportacio.csv
```

Per a TecnoRiu espera `Claus conciliades: 4`. El programa compara referència i nom literalment i preus numèricament (`39.9` equival a `39.90`). Si falla o el recompte no és quatre, conserva el diagnòstic i revisa la selecció, el format i el mapatge abans de continuar. La conciliació només comprova les files exportades: busca també possibles duplicats en la llista d'Odoo.

### Reimportació controlada

La [documentació oficial](https://www.odoo.com/documentation/18.0/applications/essentials/export_import_data.html) descriu l'actualització per identificador extern. Torna ací **només en la base restaurada i neutralitzada**, després dels apartats 4 i 5 i amb els noms originals verificats. Com a administrador, registra el recompte abans i després de cada prova. Si hi ha errors, conflictes o duplicats, para i conserva les evidències.

1. **Actualització:** en una carpeta nova, copia les fonts, canvia només el nom de `TR-410` a `Hub USB & HDMI compacte` (escriu `&amp;` en l'XML), valida i genera el CSV. Conserva els mateixos ID externs. Fes **Test** i **Import**. Comprova que hi ha un sol producte per referència, que només ha canviat eixe nom i que els altres tres productes es mantenen. Exporta i concilia `despres-1.csv` amb el CSV modificat.
2. **Idempotència:** repetix **Test** i **Import** amb **exactament el mateix CSV modificat**, sense regenerar-lo ni canviar el mapatge. Exporta de nou i executa `python3 concilia.py despres-1.csv despres-2.csv` amb les exportacions en el format anterior. El recompte, les quatre claus i tots els camps comparats han de quedar igual. Això comprova la idempotència per a les dades observades, no per a altres efectes interns d'Odoo.

## 4. Permisos i proves negatives

El **mínim privilegi** consistix a concedir només les capacitats necessàries. **Reutilitza el compte administrador** creat amb `tecnoriu_lab`. Abans del ZIP de l'apartat 5, consulta [Access rights](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html) i crea només un compte intern fictici amb el perfil més restringit disponible per consultar Sales.

Des de la fitxa del compte restringit, busca **Accions → Canvia la contrasenya** i assigna-li una contrasenya local forta, diferent de la de l'administrador i de la mestra. No compartisques credencials ni envies invitacions o correus reals. Si no pots crear el compte i establir la contrasenya sense enviaments externs, para i consulta el professorat. Fes les proves següents en la **base restaurada i neutralitzada**, no en l'original.

En sessions separades, registra perfil, configuració exacta i resultat, sense credencials. Els grups i regles poden canviar segons mòduls: **no suposem** que un perfil estàndard siga de només lectura.

| Prova | Expectativa a contrastar | Si no es complix |
|---|---|---|
| Administrador consulta i exporta els quatre productes propis. | Operació permesa per a administrar la pràctica. | Revisa mòdul, filtres i compte; registra el resultat. |
| Compte restringit consulta la llista. | Lectura desitjada. | Documenta la denegació; revisa els grups amb el professorat. |
| Compte restringit intenta obrir configuració d'usuaris. | Denegació desitjada. | Si hi accedix, no canvies res: revisa permisos i repetix. |
| Compte restringit canvia el nom de `TR-101` a `Teclat prova permisos` i intenta **guardar**. | Denegació desitjada, no garantida pel perfil. | Si es guarda, registra que el perfil és massa ampli; l'administrador ha de restituir `Teclat compacte` o restaurar el ZIP en una altra base nova. |

Abans de la prova d'escriptura, com a administrador comprova que `TR-101` té el nom original en la base recuperada. Amb el compte restringit, intenta guardar el canvi fictici i registra el missatge; després, en una sessió d'administrador separada, **recarrega** el registre i comprova quin nom ha quedat realment guardat. Entrar en mode d'edició o veure un botó no demostra que el servidor autoritze l'escriptura; un canvi visible però no guardat tampoc. Si no pots arribar al desament, registra-ho com a prova no completada, no com a denegació de desament. Si s'ha guardat, corregix amb l'administrador i torna a carregar per verificar el nom original; si no pots corregir-lo, restaura el ZIP en una altra base nova i comprova-la. No modifiques l'original.

Una opció absent, una denegació i una acció permesa són observacions diferents. Si cal una regla personalitzada per aconseguir lectura sense escriptura, configura-la només amb el professorat i torna a provar; no afirmes que el mínim privilegi s'ha assolit fins a verificar-ho. No intentes accedir a dades alienes.

### Pla de proves negatives de dades

Treballa en carpetes separades amb còpies de les fonts i noms nous; valida abans de generar. No importes els casos invàlids. Registra entrada alterada, ordre, resultat esperat i observat:

| Cas | Resultat esperat | Acció |
|---|---|---|
| XML mal format o preu amb text no numèric | `xmllint` falla. | Corregix la còpia abans de transformar. |
| Repetir `TR-101` en el document d'hivern | L'XSD pot validar cada document; el programa rebutja el duplicat entre documents. | No produïx cap CSV nou; resol la col·lisió a l'origen. |
| Canviar una moneda a `USD` | L'XSD pot admetre-la; el programa la rebutja. | No tractes USD com EUR; acorda una política de canvi abans d'integrar. |
| Preu `19.999` | El programa rebutja més de dos decimals, encara que l'XSD l'admeta. | No arrodonisques silenciosament. |
| CSV de prova amb columna o separador mal reconegut | Previsualització o Test inesperats, segons Odoo. | No faces Import; revisa codificació, separador i mapatge. |

## 5. Persistència, còpia i restauració

**Persistència:** els volums poden sobreviure a la recreació dels contenidors; una pèrdua del disc o un esborrat del volum encara pot destruir-los. **Còpia de seguretat:** una còpia independent permet intentar recuperar un estat anterior. **Restauració:** només després d'obrir-la i contrastar-ne dades i fitxers sabem que aquella còpia s'ha pogut recuperar en eixe entorn.

### Procediment candidat de recuperació

1. En la base de pràctica, adjunta al producte `TR-101` un fitxer de text **fictici**, per exemple `fitxa-ficticia.txt`, amb el contingut `Fitxa de prova TecnoRiu`. Anota on l'has adjuntat i comprova que el pots obrir. No afegisques dades personals. Si el mòdul o la vista no permet adjuntar-lo, consulta el professorat i deixa pendent esta prova; no la substituïsques per l'existència del volum.
2. Prepara la **quiescència**, és a dir, un interval sense altres escriptures: una sola persona controla el laboratori; tanca les altres sessions i espera que acaben importacions, càrregues d'adjunts i qualsevol operació en curs. No hi ha d'haver altres instàncies Odoo, clients SQL ni processos que escriguen en esta base o filestore. Si no pots garantir-ho, no faces la còpia com si fora coherent: consulta el professorat.
3. Comprova localment, sense mostrar la contrasenya mestra, que la configuració privada generada conté l'opció esperada:

    ```console
    python3 - <<'PY'
    import configparser

    config = configparser.ConfigParser(interpolation=None)
    try:
        with open("private/odoo.conf", encoding="utf-8") as fitxer:
            config.read_file(fitxer)
        fils = config.getint("options", "max_cron_threads")
    except (OSError, configparser.Error, ValueError):
        raise SystemExit("No s'ha pogut verificar max_cron_threads") from None
    if fils != 0:
        raise SystemExit("Atura la còpia: max_cron_threads no és zero")
    print("max_cron_threads = 0")
    PY
    ```

    Si falla, para i consulta el professorat; no regeneres els secrets. Esta lectura prova el fitxer, no el valor efectiu en un procés ja iniciat. El [codi de configuració d'Odoo 18](https://github.com/odoo/odoo/blob/18.0/odoo/tools/config.py) reconeix `max_cron_threads` i el [servidor](https://github.com/odoo/odoo/blob/18.0/odoo/service/server.py) usa eixe límit per iniciar els fils de cron. Per aplicar la configuració al procés, des de la carpeta Compose i amb el projecte propi, detín i torna a iniciar només Odoo:

    ```console
    docker compose -p tecnoriu9 stop -t 120 web
    docker compose -p tecnoriu9 start web
    docker compose -p tecnoriu9 ps
    ```

    Espera que cada ordre acabe i que `web` torne a estar en execució. No forces l'aturada: si hi ha indicis d'una tasca interrompuda, error, terminació forçada o una altra instància activa, para i consulta el professorat abans de copiar. Confirma que no s'ha afegit cap opció de línia d'ordres que sobreescriga el valor i que el fitxer muntat és l'esperat. Mantín la quiescència fins que acabe la baixada del ZIP. Este procediment és una proposta per al laboratori descrit, **no una prova executada ni una garantia universal**.
4. Sense altres operacions simultànies d'escriptura, obri `http://127.0.0.1:8069/web/database/manager`. En **Backup** de `tecnoriu_lab`, usa la contrasenya mestra i tria **zip (includes filestore)**. Guarda el ZIP en un lloc privat separat dels volums, sense pujar-lo al repositori. L'opció `pg_dump` sense filestore no és suficient per a esta prova. El [codi oficial d'Odoo 18](https://github.com/odoo/odoo/blob/18.0/odoo/service/db.py) copia el filestore i fa el bolcat en passos diferents: el ZIP no assegura per si mateix una captura coherent si hi ha escriptures entre estos passos. La seua presència i recuperabilitat s'han de comprovar en la còpia concreta.
5. En el mateix gestor, **Restore Database**, selecciona el ZIP i un nom **nou**, per exemple `tecnoriu_recuperacio`, després de comprovar que no existix. Tria **This database is a copy** i activa **Neutralize**: és el mode segur de neutralització de la còpia, no una garantia d'aïllament complet. Si no apareix, para i consulta el professorat; no restaures amb automatismes o integracions actives. Introduïx la clau mestra en privat. No uses Delete ni sobreescrigues la base original.
6. Entra en la base restaurada amb el compte d'administració de la còpia, comprova els quatre productes, preus i claus exportables, i obri i compara el contingut de l'adjunt fictici. Anota data, versió, nom de la base de prova, quiescència, resultat i incidències, sense secrets. Si l'adjunt no s'obri o falta, la recuperació **no** està demostrada. Després ja pots fer les proves de permisos i reimportació en la còpia.

Neutralitzar desactiva determinades funcions automàtiques segons els mòduls; no substituïx comprovar correu, tasques programades, connexions i aïllament abans d'usar una còpia. Si falla la restauració, conserva ZIP i originals, registra l'error i consulta el professorat. No esborres bases ni volums per repetir-la. Les còpies poden contindre credencials i requerixen protecció i una política de conservació separada.

## Diagnòstic

| Símptoma | Diagnòstic i acció segura |
|---|---|
| Docker no connecta o `web` no arranca | Comprova Docker Desktop, `ps` i registres privats; una configuració vàlida no prova que la imatge funcione. |
| Error de rol o contrasenya de base | Revisa que els secrets originals i el volum inicial siguen els mateixos. No regeneres secrets ni elimines volums; consulta el professorat. |
| Port ocupat | Identifica el servei amb el professorat. No el pares ni canvies la publicació a totes les interfícies. |
| XML vàlid però programa rebutja un codi o moneda | L'XSD no imposa totes les regles de negoci. Revisa duplicats entre fonts i EUR. |
| CSV sense files o accents incorrectes | Comprova namespace, fitxers, UTF-8 i previsualització. No importes fins a entendre la causa. |
| Preu o camp diferent després d'importar | Comprova separadors, moneda, mapatge i configuració; conserva evidències i usa una base restaurada per provar correccions. |
| Base recuperada sense adjunt | Comprova que s'ha triat ZIP amb filestore i que s'obri el fitxer correcte; no declares recuperació completa. |

## Pràctica graduada

Les evidències de l'exemple guiat, la pràctica i el minirepte **s'acumulen**. Reutilitza els fitxers i registres de cada pas ja completat. Fes la importació inicial **una sola vegada** en `tecnoriu_lab`; les dos reimportacions són proves diferents i només es fan en la còpia restaurada.

### 1. Dibuixar el procés

**Objectiu:** distingir CRM, ERP i dades compartides. **Punt de partida:** el cas TecnoRiu de l'activació. Descriu una oportunitat fictícia fins a una oferta i un possible lliurament, indicant quina àrea crea o consulta cada dada i un risc de duplicació. **Resultat observable:** una taula o diagrama amb almenys tres passos i una explicació textual. **Èxit:** distingixes disponibilitat del catàleg i quantitat en magatzem.

### 2. Validar i transformar

**Objectiu:** aplicar regles de negoci abans de carregar. **Punt de partida:** les dos fonts i el programa de l'exemple guiat. Executa validació i generació en una carpeta nova; després executa els casos de duplicat i USD del pla negatiu en còpies separades. **Resultat observable:** un CSV de quatre files i dos errors documentats. **Èxit:** les fonts originals no canvien i cap cas invàlid produïx un CSV nou.

### 3. Comprovar el sistema

**Objectiu:** contrastar dades i permisos efectius. **Punt de partida:** laboratori preparat, CSV validat i pla de permisos. Completa els passos pendents de l'apartat 3 fins a la conciliació inicial. Reutilitza l'administrador i prepara el compte restringit abans de la còpia i restauració de l'apartat 5. Prova els permisos en la base restaurada. **Resultat observable:** exportació, conciliació i registre de resultats observats o pendents. **Èxit:** compares quatre claus, referències, noms i preus i contrastes el resultat real de guardar, no sols l'opció d'editar.

## Minirepte: integració reproduïble

**Objectiu:** preparar una evidència revisable per al [repte 4](../reptes/index.md#repte-4-integracio-de-sistemes). **Punt de partida:** els dos XML, l'XSD, el programa i una base personal de laboratori.

1. Reunix la validació, el CSV i el mapatge amb les regles de moneda, disponibilitat i identificadors.
2. Incorpora versions, projecte, configuració no secreta i evidències de Test, Import inicial, recomptes, consulta, exportació i conciliació.
3. Documenta almenys dos proves negatives de dades, la recuperació del ZIP en quiescència amb verificació de productes i adjunt, i les proves de permisos amb desament controlat. Indica correccions o riscos pendents.
4. En la còpia neutralitzada, completa la reimportació controlada de l'apartat 3. Registra per separat l'actualització i la repetició idèntica, amb recomptes i conciliacions.
5. Lliura els dos programes de transformació i conciliació, els CSV inicial i modificat, la taula de mapatge, les exportacions fictícies i el registre de proves i recuperació. Indica com obtindre els XML i l'XSD; **no lliures** secrets, configuració privada, ZIP, credencials, dades personals ni registres sensibles.

**Criteris d'èxit:** una altra persona entén com repetir cada pas, pot detectar discrepàncies sense revisar dades alienes i sap què s'ha comprovat realment. Si Docker o alguna funció no està disponible, lliura el treball local i el pla amb proves **pendents** i causa; no el presentes com una integració real completada.

## Autoavaluació

Intenta respondre abans de desplegar les solucions.

1. Per què ERP i CRM no són necessàriament alternatives excloents?

    ??? success "Solució"
        Un ERP pot integrar un CRM amb altres mòduls; el CRM se centra en la relació comercial i l'ERP integra processos de diverses àrees.

2. Per què `disponible=sí` no equival a una unitat en estoc?

    ??? success "Solució"
        És un indicador comercial sense quantitat ni ubicació. Inventar una quantitat alteraria el significat de la font.

3. L'XSD garantix codis únics entre els dos XML i que tots els imports siguen EUR?

    ??? success "Solució"
        No. Cal comprovar estes regles separadament abans de generar i importar.

4. Per què guardar una clau externa estable no demostra per si mateix una reimportació segura?

    ??? success "Solució"
        Cal verificar el camp assignat, l'absència de conflictes i el resultat en la instal·lació concreta, incloent recompte i valors després de reimportar.

5. Un volum persistent és una còpia de seguretat? I un CSV exportat?

    ??? success "Solució"
        No. El volum pot perdre's i el CSV només conté camps exportats. Una còpia independent i una restauració comprovada complixen funcions diferents.

6. Si el compte restringit pot obrir l'edició, ja saps que pot guardar? I si el canvi es guarda?

    ??? success "Solució"
        Obrir l'edició no prova l'autorització del servidor: intenta guardar un canvi fictici en la base restaurada i comprova el resultat després de recarregar com a administrador. Si es guarda, el perfil és massa ampli; corregix el valor o restaura en una base nova, revisa els grups i repetix la prova.

## Resum operatiu i recursos

**Identifica procés → valida XML i regles → genera CSV → comprova mapatge i Test → importa i contrasta → exporta → copia en quiescència → restaura en una base nova → prova permisos i reimportació en la còpia.**

- Les dades de mostra són fictícies; el port local i els contenidors no garantixen aïllament complet.
- Moneda i precisió són part del contracte; disponibilitat no és estoc.
- La clau externa ajuda a relacionar registres, però la reimportació s'ha de verificar en una còpia.
- Persistència, ZIP independent i restauració amb adjunt són comprovacions diferents.

### Recursos per continuar

- [Odoo 18: importar productes](https://www.odoo.com/documentation/18.0/applications/sales/sales/products_prices/products/import.html) i [importar/exportar dades](https://www.odoo.com/documentation/18.0/applications/essentials/export_import_data.html).
- [Odoo 18: drets d'accés](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html) i [configuració i seguretat](https://www.odoo.com/documentation/18.0/administration/on_premise/deploy.html).
- [Odoo 18: bases neutralitzades](https://www.odoo.com/documentation/18.0/administration/neutralized_database.html) i [codi del gestor de bases](https://github.com/odoo/odoo/blob/18.0/addons/web/static/src/public/database_manager.qweb.html).
- [Imatge oficial d'Odoo](https://hub.docker.com/_/odoo), [imatge oficial de PostgreSQL](https://hub.docker.com/_/postgres), [Docker Compose](https://docs.docker.com/compose/) i [publicació de ports i encaminament](https://docs.docker.com/engine/network/port-publishing/).
- [Unitat 5: XPath i XSLT](05-xpath-xslt.md) i [unitat 8: consulta i emmagatzematge](08-consulta-emmagatzematge.md).
