* we mostly use http://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html
* useful: https://sphinx-tutorial.readthedocs.io/cheatsheet/
* document according to PEP-8, PEP-257
* use Google style (http://www.sphinx-doc.org/en/1.6/ext/example_google.html)
* coroutines, being a decorated method, must get their signature documented in ReST
* mention "This is a coroutine." in docstring of coroutines
* Gotcha: "The ``Returns`` section may span multiple lines and paragraphs. Following lines should be indented to match the first line." (i.e. not be indented relative to the line before)
* Use ``.. versionadded:: 1.1`` for new features.
* Use ``.. versionchanged:: 1.1`` for changed features.
* add/update "Release Notes"
* when you are not successful producing a hyperlinked reference for ``Foo``, try`` :any:`.Foo` ``
* to give something an alternative name, use ``:any:`Alt Name <.cocotb.OriginalName>` ``
* End each sentence with a period.
* Library Reference - is a bit "didactic", so not merely a list  of automodules
* describe ``__init__`` in docstring of its class
* use ``:synopsis:`` for descriptions (only shows up in the Module Index)
* older versions of Sphinx may not render more complex markup correctly, e.g. https://github.com/sphinx-doc/sphinx/issues/2688
* https://www.sphinx-doc.org/en/master/usage/restructuredtext/domains.html#python-roles, https://www.sphinx-doc.org/en/master/usage/restructuredtext/roles.html#xref-syntax
    * do leave out the ``:py:``, the Python domain is the default
* use ``make linkcheck`` from time to time
* write "cocotb" lowercase (except as the first word in a sentence), but "DUT", "HDL", "RTL" etc. uppercase (and "Python" like "Python")
* do not update the copyright year (see https://github.com/potentialventures/cocotb/issues/804)

## Open Points
* How to document kwargs where some are consumed and some not

## Misc
* Daniele Procida (Divio) about documentation: https://www.divio.com/blog/documentation/, https://ep2018.europython.eu/media/conference/slides/get-your-documentation-right.pdf, https://www.youtube.com/watch?v=t4vKPhjcMZg
