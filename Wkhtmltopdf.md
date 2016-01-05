The version of wkhtmltopdf available in Debian/Ubuntu repositories does not support headers and footers (requires patched QT version), so it must be downloaded from the project's page. Moreover, as there is no official release of 0.12.1 for Debian Jessie in the [official downloads page](http://download.gna.org/wkhtmltopdf/0.12/0.12.1/), we've built one [here](http://nightly.odoo.com/extra/).

* ``0.12.0[.*]``: not recommended, minimal supported version as of Odoo 8.
  - Several known issues fixed in 0.12.1.
* **``0.12.1[.*]``**: **recommended** version - In production on Odoo Online ([.deb](http://nightly.odoo.com/extra/) for Debian jessie).  
  Known problems:
  - Some rare crashes during layout of multi-page tables (workaround: play with margins and/or dpi settings: 96, 100, 110dpi). Appears to be fixed in 0.12.2, but this version has worse problems.
  - Known exponential memory usage and file descriptors usage when rendering documents with many pages (500+). Workaround: increase fd limit with `ulimit`, remove header/footers (internal layout). Experimental horrible  patch: [split the long table in smaller chunks and use `pyPdf` to merge the pages](https://github.com/odoo-dev/odoo/commits/8.0-report-pagination-sle).
* ``0.12.2[.*]``: not recommended.  
  Known problems:
  - `--dpi` parameter [broken](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2156), causes ugly/broken layout (using `zoom` could be a partial workaround but requires complex ratio computations on win32 due to default dpi)
  - [fails to execute external JS file in header/footer](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2183)  (Supposedly fixed in 0.12.3)
* ``0.12.3[.*]``: not released yet, as of 1/1/2016  
  Known problems:
  - `--dpi` parameter still [broken](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2156), see 0.12.2