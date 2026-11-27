Kopie dokladu, tiskové sestavy a QR kódy
===============================================

Kopie dokladu
------------------

Server umí doklad zkopírovat přímo (efektivnější a spolehlivější než
načtení celého záznamu a jeho opětovné vložení klientem) — atribut
``sourceId`` na novém elementu:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - XML
     - JSON
   * - .. code-block:: xml

          <winstrom version="1.0">
            <skladovy-pohyb sourceId="1179">
              <datVyst>2022-09-11</datVyst>
            </skladovy-pohyb>
          </winstrom>
     - .. code-block:: json

          {"winstrom": {"@version": "1.0", "skladovy-pohyb": [{
              "@sourceId": "1179",
              "datVyst": "2022-09-11"
          }]}}

``sourceId`` je ID kopírovaného záznamu; libovolná další uvedená pole (zde
``datVyst``) přepíší hodnoty zkopírované z originálu. Neexistující
``sourceId`` vrací ``400`` s kódem ``NOT-FOUND``.

Je-li uvedeno ID nového záznamu, je volání **idempotentní** — opakování
jen aktualizuje existující záznam, nevytvoří další kopii. Bez ID (nebo
pokud ještě neexistuje) vznikne kopie ``sourceId``. Nejdřív ověřte
``?dry-run=true`` — v ``<content />`` uvidíte, co by se uložilo.

Export tiskových sestav (PDF / XLSX)
------------------------------------------

Tiskový dialog přes API vyvolat nelze — jen samotný vygenerovaný výstup.

.. code-block:: text

   /c/<firma>/<evidence>.pdf                     — sestava přes celý výpis
   /c/<firma>/<evidence>/<ID>.pdf                 — sestava pro jeden záznam
   /c/<firma>/<evidence>.xls
   /c/<firma>/<evidence>/<ID>.xls

Konkrétní sestava: ``?report-name=...``. Jazyk sestavy: ``?report-lang=``
(``cs``, ``sk``, ``en``, ``de``). Elektronický podpis (vyžaduje právě jeden
uložený certifikát v AbraFlexi): ``?report-sign=true``.

.. code-block:: text

   /c/firma/faktura-vydana/1.pdf?report-name=dodaciList
   /c/firma/faktura-vydana/1.pdf?report-name=dodaciList&report-lang=en
   /c/firma/faktura-vydana/1.pdf?report-name=dodaciList&report-sign=true

Přehled podporovaných sestav dané evidence: ``GET /c/{firma}/{evidence}/reports``
— výstup obsahuje ``reportId`` (hodnota pro ``report-name``), ``reportName``
(lokalizovaný název), ``isDefault``, ``predvybranyPocet`` (1 nebo N —
sestava pro jeden záznam, nebo přehledová), ``rozsiritelna`` (existuje
rozšířená verze?), ``sumovana`` (podporuje sumaci?).

.. warning::

   Neznámý ``report-name`` vrací **500** s hlášením
   ``Report '…' can't be found`` — ne prázdné PDF. Hodnotu vždy berte ze
   seznamu sestav.

Formát ISDOC.PDF: PDF výstupy faktur (ne přehledové) obsahují vložený
dokument ISDOC, který lze zpětně použít pro import faktur z ISDOC.

QR kód dokladu
-------------------

Standard schválený Českou bankovní asociací, čitelný mobilními aplikacemi
většiny českých bank přímo z obrazovky. Podporováno pro přijaté (vlastní
platba) i vydané (platba klientem) doklady; **pouze platby v rámci ČR**,
měna libovolná.

.. code-block:: text

   GET /c/<firma>/<evidence>/<ID>/qrcode.png?size=200&mode=outstanding

Parametr ``size`` určuje rozměr obrázku v pixelech (1–1500); server přidává
okraj, aby QR kód měl ostré černobílé přechody. Výchozí velikost je 200 px.
Hodnota nad 1500 se omezí na 1500, nulová nebo záporná hodnota se ignoruje
a použije se výchozí velikost. Nečíselná hodnota skončí chybou ``404``.

Parametr ``mode`` určuje částku v QR kódu:

* ``outstanding`` (výchozí) — zbývající částka k úhradě,
* ``total`` — celková částka dokladu.

U částečně uhrazeného dokladu se částky liší; u neuhrazeného dokladu jsou
shodné. Neznámá hodnota ``mode`` se bez chyby nahradí výchozím režimem
``outstanding``.

Pokud banka při načtení hlásí neshodu účtu s příjemcem, ověřte název firmy.
Některé banky vyžadují název přesně podle obchodního rejstříku, včetně
formátování (např. ``s. r. o.`` místo ``s.r.o.``).

Více informací: `QR kód dokladu
<https://podpora.flexibee.eu/cs/articles/4729213-qr-kod-dokladu>`_.
