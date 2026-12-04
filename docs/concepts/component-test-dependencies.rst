.. _component-test-dependencies:

Test dependencies between earthkit components
=============================================

The :ref:`component-dependencies` page shows how the seven earthkit components depend on each other when a
user installs them. This page adds the dependencies that only the tests use, and looks at the circular
dependencies between the components. Like that page, it describes the ``develop`` branches as of early
December 2026, from the same commits (listed in the note there).

In the graphs, an arrow ``A → B`` means "A depends on B".


The four kinds of dependency
----------------------------

**Hard dependency.** Listed under ``dependencies`` in ``pyproject.toml``. It is always installed with the
component.

**Optional dependency.** Listed under an *extra*: a named group in ``optional-dependencies``. It is only
installed when you ask for it, e.g. ``pip install "earthkit-meteo[regimes]"`` adds earthkit-geo.

**Used but not declared.** The code uses another component, but ``pyproject.toml`` does not require it, or
requires it only for tests or documentation. pip does not install it. Depending on the code, the feature is
skipped when the component is missing, or an ``ImportError`` is raised.

**Test dependency.** A component that the package's own tests need: it is listed in a ``test`` or ``ci``
extra of ``pyproject.toml`` (following extras that refer back to the package itself), or its name appears in
an import in ``tests/`` or ``conftest.py``. A test dependency is not installed for a user. Extras that only
build the documentation are not counted here, even though three of them list another component.


Summary
-------

The last column lists a component that the tests need although it is not a hard or optional dependency of
the package.

.. list-table::
    :header-rows: 1
    :widths: 14 24 24 19 19

    * - Component
      - Hard
      - Optional (extra)
      - Used, not declared
      - Also needed by tests
    * - :xref:`earthkit-data`
      - ``earthkit-geo``, ``earthkit-utils``
      - --
      - ``earthkit-meteo``
      - --
    * - :xref:`earthkit-geo`
      - ``earthkit-utils``
      - --
      - ``earthkit-data``
      - ``earthkit-data`` (guarded, in no extra)
    * - :xref:`earthkit-hydro`
      - ``earthkit-utils``
      - ``earthkit-data`` (``readers``, ``all``)
      - --
      - --
    * - :xref:`earthkit-meteo`
      - ``earthkit-utils``
      - ``earthkit-geo`` (``regimes``)
      - ``earthkit-data``
      - ``earthkit-data`` (``test``)
    * - :xref:`earthkit-plots`
      - ``earthkit-utils``, ``earthkit-data``
      - ``earthkit-geo`` (``regridding``)
      - --
      - --
    * - :xref:`earthkit-transforms`
      - ``earthkit-utils``
      - ``earthkit-data`` (``all``)
      - --
      - --
    * - `earthkit-utils <https://earthkit-utils.readthedocs.io>`_
      - --
      - --
      - ``earthkit-data``
      - ``earthkit-data`` (``test``)

Everything else the tests use repeats a runtime edge: earthkit-plots declares earthkit-geo in its ``test``
extra next to ``regridding``, earthkit-meteo declares earthkit-geo in ``test`` next to ``regimes``, the
``ci`` extra of earthkit-transforms pulls earthkit-data through its ``all`` extra, and the ``all`` extra of
earthkit-hydro is also its test environment. The tests of earthkit-data and earthkit-plots import the
components they already require.


Graphs
------

The first graph shows the runtime and test dependencies together. Every arrow is drawn once, in the
strongest kind that applies to it: hard beats optional, optional beats test, and test beats "used but not
declared". The arrow labels name the extras, for example "regridding / test". With this rule earthkit-meteo
→ earthkit-data and earthkit-utils → earthkit-data are test arrows, because their ``test`` extra declares
earthkit-data. earthkit-geo → earthkit-data and earthkit-data → earthkit-meteo stay "used but not
declared": no extra declares them.

.. image:: images/deps-test.svg
    :alt: Hard, optional, undeclared and test dependencies between the seven earthkit components.

The second graph shows the same arrows, but the ones that are part of a cycle are drawn thick red, and all
the other arrows are faded.

.. image:: images/deps-cycles.svg
    :alt: All runtime and test arrows, with the arrows on the seven cycles drawn thick red and the others faded.


Circular dependencies
---------------------

A cycle is a chain of arrows that leads back to the component where it started.

**No cycle among the installed dependencies.** Among the hard dependencies there is no cycle, and there is
no cycle among the hard and optional dependencies either. All of them point away from the four application
packages (earthkit-plots, earthkit-meteo, earthkit-transforms, earthkit-hydro), down to earthkit-data and
earthkit-geo, and on to earthkit-utils, which depends on no other component. Nothing points back. So a
plain install of a component, without extras, has no cycle.

**Seven cycles.** When the "used but not declared" edges are added, seven cycles appear. All of them go
through earthkit-data. These are the red arrows of the second graph.

1. earthkit-data → earthkit-geo → earthkit-data: hard; undeclared (the code and the tests guard the
   import, and no extra declares earthkit-data).
2. earthkit-data → earthkit-utils → earthkit-data: hard; undeclared in the code, declared in the ``test``
   extra.
3. earthkit-data → earthkit-meteo → earthkit-data: undeclared (a soft import with a fallback); undeclared
   in the code, declared in the ``test`` extra.
4. earthkit-data → earthkit-geo → earthkit-utils → earthkit-data: hard; hard; undeclared in the code,
   declared in the ``test`` extra.
5. earthkit-data → earthkit-meteo → earthkit-utils → earthkit-data: undeclared; hard; undeclared in the
   code, declared in the ``test`` extra.
6. earthkit-meteo → earthkit-geo → earthkit-data → earthkit-meteo: optional (``regimes``); undeclared;
   undeclared (the soft import with a fallback).
7. earthkit-data → earthkit-meteo → earthkit-geo → earthkit-utils → earthkit-data: undeclared; optional
   (``regimes``); hard; undeclared in the code, declared in the ``test`` extra.

**Test dependencies add no new cycle.** The three test edges that go beyond the runtime ones —
earthkit-geo → earthkit-data, earthkit-utils → earthkit-data and earthkit-meteo → earthkit-data — connect
the same pairs of components as the undeclared edges above. So the graph of runtime plus test dependencies
has the same seven cycles. What changes is that earthkit-utils and earthkit-meteo now declare their link to
earthkit-data in a ``test`` extra; earthkit-geo still declares it in no extra at all.

**Every cycle closes through an undeclared or a test edge.** Each of the seven cycles needs at least one of
the four arrows that point back towards earthkit-data: earthkit-geo → earthkit-data, earthkit-utils →
earthkit-data, earthkit-meteo → earthkit-data, or the soft earthkit-data → earthkit-meteo. None of these
four is a hard or optional dependency: two are declared only for tests, one is guarded and declared
nowhere, and one is a soft import with a fallback.

**A test extra can turn a cycle on.** For example, ``pip install "earthkit-utils[test]"`` installs
earthkit-data, and earthkit-data requires earthkit-utils: the cycle earthkit-utils → earthkit-data →
earthkit-utils is now part of the install. pip handles this: it installs each package only once, and it
does not turn on the ``test`` extras of the other components it installs.


How CI works with the cycles
----------------------------

CI does not remove the cycles: when all the components of a cycle are installed, the cycle is still there.
What makes testing workable is that a job tests one component and takes the other components it needs
from a mix of sources: some from a git ``develop`` branch, others as released versions from PyPI. So most
jobs do not build the develop branch of every component at once. Three examples:

* The HPC CI of earthkit-data installs earthkit-utils from ``ecmwf/earthkit-utils@develop`` and takes
  earthkit-geo from PyPI. This job does build both sides of the earthkit-data ⇄ earthkit-utils cycle from
  develop: it works as long as the two sides agree on how they use each other.
* The CI of earthkit-utils has no git dependencies at all: its ``test`` extra takes earthkit-data from
  PyPI (``earthkit-data~=1.0``).
* The GitHub CI of earthkit-geo does not install earthkit-data: no extra declares it, and the tests that
  need it guard the import, so those tests skip. The HPC CI of earthkit-geo is the exception: it installs
  earthkit-data from ``develop``.

Guarded and unguarded imports matter here. With guarded test imports (earthkit-geo, and parts of
earthkit-utils), the test suite still runs, minus those tests, in an environment without the component.
With unguarded ones (earthkit-meteo, and ``tests/test_dispatch.py`` of earthkit-utils), the import fails,
so the CI of those components installs earthkit-data from PyPI before running the tests.


Risks
-----

* The test imports of earthkit-data are unguarded in earthkit-meteo (its fieldlist test suite) and in
  ``tests/test_dispatch.py`` of earthkit-utils: without earthkit-data, those tests fail instead of skip.
* A breaking release, or a breaking change on ``develop``, of earthkit-data can break the tests of
  earthkit-utils, earthkit-geo and earthkit-meteo, and a change in those can break earthkit-data. Some
  changes are only safe when the components are changed and released together, in a coordinated way.
* The tests of earthkit-geo check that importing earthkit-geo does not load earthkit-data
  (``tests/test_imports.py``). If that stops being true, the undeclared dependency becomes real for every
  user of earthkit-geo.
* The guarded earthkit-data tests of earthkit-geo do not run on its GitHub CI, because earthkit-data is
  not installed there. They only run on platforms that add it, such as the HPC CI.
