This document is a work-in-progress documentation of our release process. (The goal is to move this document into the in-tree documentation once it's sufficiently stable.)

1. Open a tracking bug for the release, outlining the rough timeline for it.
2. Triage bugs and issues to find blockers. Use the "Milestone" field to mark them for the upcoming release.

   a. Use the Sphinx ``versionadded``/``versionchanged``/``deprecated`` directives in the documentation (https://www.sphinx-doc.org/en/2.0/usage/restructuredtext/directives.html?highlight=version#directive-versionadded)

   b. Optionally run ``make changes`` in ``documentation/`` to get a file ``build/changes/changes.html`` which has these directives extracted
3. Tag release candidate release
4. Test RC release (test plan TBD)
5. Tag final release + update github releases page
6. Announce on the mailing list
