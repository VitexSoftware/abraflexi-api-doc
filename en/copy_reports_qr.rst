Document copy, printed reports and QR codes
==================================================

Copying a document
------------------------

The server can copy a document directly (more efficient and reliable than
loading the full record client-side and re-inserting it) — via the
``sourceId`` attribute on the new element:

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

          {
              "winstrom": {
                  "skladovy-pohyb": [
                      {
                          "@sourceId": "1179",
                          "datVyst": "2022-09-11"
                      }
                  ]
              }
          }

``sourceId`` is the id of the record to copy; any other fields given (here
``datVyst``) override the copy's values. A non-existent ``sourceId``
returns ``400`` with code ``NOT-FOUND``.

If the new record's identifier is given, the call is **idempotent** —
repeating it updates the existing record instead of creating another copy.
Without an id (or if it does not exist yet), a copy of ``sourceId`` is
created. Verify with ``?dry-run=true`` first — the ``<content />`` shows
what would be saved.

Printed report export (PDF / XLSX)
----------------------------------------

There is no print dialog via the API — only the generated output itself.

.. code-block:: text

   /c/<company>/<evidence>.pdf                     — report over the whole listing
   /c/<company>/<evidence>/<ID>.pdf                 — report for one record
   /c/<company>/<evidence>.xls
   /c/<company>/<evidence>/<ID>.xls

Specific report: ``?report-name=...``. Report language: ``?report-lang=``
(``cs``, ``sk``, ``en``, ``de``). Electronic signature (requires exactly one
certificate stored in AbraFlexi): ``?report-sign=true``.

.. code-block:: text

   /c/company/faktura-vydana/1.pdf?report-name=dodaciList
   /c/company/faktura-vydana/1.pdf?report-name=dodaciList&report-lang=en
   /c/company/faktura-vydana/1.pdf?report-name=dodaciList&report-sign=true

Discover a given evidence's supported reports:
``GET /c/{company}/{evidence}/reports`` — output includes ``reportId``
(value to use for ``report-name``), ``reportName`` (localized name),
``isDefault``, ``predvybranyPocet`` (1 or N — single-record vs. overview
report), ``rozsiritelna`` (does an extended version exist?), ``sumovana``
(supports summation?).

.. warning::

   An unknown ``report-name`` returns **500** with
   ``Report '…' can't be found`` — not an empty PDF. Always take the value
   from the reports list.

ISDOC.PDF format: PDF outputs of invoices (non-listing type) implicitly
embed the ISDOC document, which can be used to re-import invoices from ISDOC.

QR code
-----------

A standard approved by the Czech Banking Association, readable by most
Czech banks' mobile apps directly from a screen. Supported for both issued
documents (payment TO the company) and received documents (payment BY the
company); **CZ payments only** (any currency).

.. code-block:: text

   GET /c/<company>/<evidence>/<ID>/qrcode.png?size=200&mode=outstanding

``size`` sets the image dimension in pixels (1–1500); the server adds a
quiet-zone margin for sharp black-and-white transitions. The default size
is 200 px. Values above 1500 are capped at 1500; zero or negative values are
ignored and the default size is used. A non-numeric value returns ``404``.

``mode`` selects the amount encoded in the QR code:

* ``outstanding`` (default) — the remaining amount to be paid,
* ``total`` — the document's total amount.

The amounts differ for a partially paid document; they are the same for an
unpaid document. An unknown ``mode`` value silently falls back to
``outstanding``.

If a bank reports that the account does not match the recipient, check the
company name. Some banks require the name to match the commercial register
exactly, including formatting (for example, ``s. r. o.`` instead of
``s.r.o.``).

More information: `QR code for a document
<https://podpora.flexibee.eu/cs/articles/4729213-qr-kod-dokladu>`_ (Czech).
