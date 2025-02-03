Cocotb's documentation system is Sphinx, http://www.sphinx-doc.org/, and thus the documentation format is restructuredText (ReST). See https://devguide.python.org/documenting/#restructuredtext-primer and https://sphinx-tutorial.readthedocs.io/cheatsheet/ for details. 

Use American English (see "spelling" below).

* "Release Notes" are handled by newsfragments in the directory of the same name (see the README there). 
* when you are not successful producing a hyperlinked reference for ``Foo``, try`` :any:`.Foo` ``
* to give something an alternative name, use ``:any:`Alt Name <.cocotb.OriginalName>` ``
* End each sentence with a period.
* use explicitly anchored references (``.. _rotating-logger:``/``:ref:`rotating-logger` ``) instead of ``:doc:`...` `` references to be robust against documentation restructuring
* write "cocotb" lowercase (except as the first word in a sentence), but "DUT", "HDL", "RTL" etc. uppercase (and "Python" like "Python")
* put in line breaks at least after every period so that later diffs are small (https://rhodesmill.org/brandon/2012/one-sentence-per-line/)
* the sources for the diagrams are in https://github.com/cocotb/cocotb/tree/master/documentation/source/diagrams/xml (the SVG files in svg/ are exported) and can be edited with https://app.diagrams.net/

## Python Docstrings 
Please document according to PEP-8 and PEP-257, and use "Google style" in docstrings (see https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html#google-vs-numpy).

The docstrings will be referenced from the Python Library Reference section where we mostly use http://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html

* Use ``.. versionadded:: 1.3`` for new features, ``.. versionchanged:: 1.3`` for changed features, ``.. deprecated:: 1.3`` for deprecated features.
* describe ``__init__`` in the docstring of its class
* https://www.sphinx-doc.org/en/master/usage/restructuredtext/domains.html#python-roles, https://www.sphinx-doc.org/en/master/usage/restructuredtext/roles.html#xref-syntax
    * do leave out the ``:py:``, the Python domain is the default

## C/C++ Doxygen Markup
This will show up in the C/C++ Library Reference section. 

## Bigger Code Examples
In case you have bigger code examples, consider making them standalone files in `examples/doc_examples/<subdir>/myfile.py`
(so that they can be autoformatted or even tested etc.) and include (parts of) them
as in the following example:
https://github.com/cocotb/cocotb/blob/3b9fee3ddbba491bd5b7267fe56989b3e6bcd95d/docs/source/quickstart.rst?plain=1#L41-L44


# Sphinx Checkers
Sphinx provides checkers that can be run from the ``documentation/`` directory:
* In order to find undocumented Python objects, run ``make clean html -b coverage``.
  The result will be in ``build/coverage/python.txt``.
  See also https://www.sphinx-doc.org/en/master/usage/extensions/coverage.html
* In order to find spelling mistakes, run ``make clean spelling``.
  The result will be in ``build/spelling/output.txt``.
  Add correct words that are not recognized to ``source/spelling_wordlist.txt``.
* ``make linkcheck``
* ``make doctest``


# Documentation Restructuring (started in early 2020) 

## Daniele Procida (Divio) about Documentation
* https://www.divio.com/blog/documentation/
* https://ep2018.europython.eu/media/conference/slides/get-your-documentation-right.pdf
* https://www.youtube.com/watch?v=t4vKPhjcMZg
  * Good example: http://docs.django-cms.org/en/latest/contributing/documentation.html#contributing-documentation

### Tutorials - lessons that take the reader by the hand through a series of steps to complete a project
(Example: kid cooking; learning-oriented)
* learning by doing 
* getting started 
* inspiring confidence 
* repeatability 
* immediate sense of achievement 
* concreteness, not abstraction 
* minimum necessary explanation 
* no distractions

### How-To Guides - guides that take the reader through the steps required to solve a common problem
(Example: recipe; problem-oriented)
* a series of steps 
* a focus on the goal 
* addressing a specific question 
* no unnecessary explanation 
* a little flexibility 
* practical usability 
* good naming 

### Reference - technical descriptions of the machinery and its operation
(Example: Wikipedia pages of ingredients; information-oriented)
* structure 
* consistency 
* description 
* accuracy

### Explanation (Background, Discussions) - discussions that clarify and illuminate a particular topic
(Example: history of cooking; understanding-oriented)
* giving context 
* explaining why 
* multiple examples, alternative approaches 
* making connections 
* no instruction or technical description
