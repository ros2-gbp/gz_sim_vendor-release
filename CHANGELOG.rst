^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package gz_sim_vendor
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

0.0.14 (2026-12-06)
-------------------
* Bump version to 8.16.0 (`#45 <https://github.com/gazebo-release/gz_sim_vendor/issues/45>`_)
* Contributors: Addisu Z. Taddese

0.0.13 (2026-09-03)
-------------------
* Enable Python bindings (`#39 <https://github.com/gazebo-release/gz_sim_vendor/issues/39>`_)
  * Enable Python bindings
  * Rerun gz_vendor
  ---------
* Contributors: Addisu Z. Taddese

0.0.12 (2026-08-13)
-------------------
* Bump version to 8.15.0 (`#35 <https://github.com/gazebo-release/gz_sim_vendor/issues/35>`_)
* Contributors: Arjo Chakravarty

0.0.11 (2026-06-19)
-------------------
* Bump version to 8.14.0 (`#32 <https://github.com/gazebo-release/gz_sim_vendor/issues/32>`_)
* Contributors: Addisu Z. Taddese

0.0.10 (2026-03-18)
-------------------
* Bump version to 8.11.0 (`#24 <https://github.com/gazebo-release/gz_sim_vendor/issues/24>`_)
  * Bump version to 8.11.0
  * Fix linter
  ---------
* Contributors: Addisu Z. Taddese

0.0.9 (2025-10-24)
------------------
* Bump version to 8.10.0 (`#21 <https://github.com/gazebo-release/gz_sim_vendor/issues/21>`_)
* Contributors: Addisu Z. Taddese

0.0.8 (2025-02-19)
------------------
* Bump version to 8.9.0 (`#8 <https://github.com/gazebo-release/gz_sim_vendor/issues/8>`_)
* Contributors: Addisu Z. Taddese

0.0.7 (2025-01-16)
------------------
* Bump version to 8.8.0 (`#7 <https://github.com/gazebo-release/gz_sim_vendor/issues/7>`_)
* Contributors: Addisu Z. Taddese

0.0.6 (2024-11-08)
------------------
* Bump version to 8.7.0
* Contributors: Addisu Z. Taddese

0.0.5 (2024-08-08)
------------------
* Update vendored package version to 8.6.0
* Contributors: Addisu Z. Taddese

0.0.4 (2024-07-15)
------------------
* Update vendored package version to 8.5.0
* Contributors: Addisu Z. Taddese

0.0.3 (2024-04-25)
------------------
* Use an alias target for root library
* Contributors: Addisu Z. Taddese

0.0.2 (2024-04-12)
------------------
* Remove python3-distutils dependency
  This dependency is only needed in the vendored package for CMake
  versions less than 3.12. It is also failing to install on Noble
  currently preventing the whole vendor package from building.
* Update vendored version, add support for the `<pkg>::<pkg>` and `<pkg>::all` targets, fix sourcing of dsv files
* Require calling find_package on the underlying package
* Fix linter (`#1 <https://github.com/gazebo-release/gz_sim_vendor/issues/1>`_)
* Initial import
* Contributors: Addisu Z. Taddese
