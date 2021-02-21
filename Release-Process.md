This document is a work-in-progress documentation of our release process. (The goal is to move this document into the in-tree documentation once it's sufficiently stable.)

1. Open a tracking bug for the release, outlining the rough timeline for it.
2. Triage bugs and issues to find blockers. Use the "Milestone" field to mark them for the upcoming release.

   a. Use the Sphinx `versionadded`/`versionchanged`/`deprecated` directives in the documentation (https://www.sphinx-doc.org/en/2.0/usage/restructuredtext/directives.html?highlight=version#directive-versionadded)

   b. Optionally run `tox -e docs-changes` (https://github.com/cocotb/cocotb/pull/2411) to get a file `.tox/docs_out/changes.html` which has these directives extracted

3. Run `towncrier` (in the root directory) which pull the newsfragments into `release_notes.rst`,
delete the newsfragments themselves, and create new commits.
4. Tag release candidate release
5. Test RC release (test plan TBD)
6. Tag final release + update github releases page
7. Announce on the mailing list
