Below are features and tasks the developers are working towards over the near and far future. These pertain to making [`serpentTools`](https://github.com/CORE-GATECH-GROUP/serpent-tools) a more useful tool.

# Potential API-breaking changes and deprecations
We try to provide ample notice when making changes that could potentially break existing programs. These are signified by the "API-Incompatible" label applied to [issue tickets](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues?q=is%3Aissue+is%3Aopen+label%3A%22API+-+Incompatible%22) and [pull requests](https://github.com/CORE-GATECH-GROUP/serpent-tools/pulls?q=is%3Aopen+is%3Apr+label%3A%22API+-+Incompatible%22). When features are removed or will be unsupported in the future, a deprecation notice will be, hopefully, provided. Sometimes this functionality will be replaced, and the notice *should* indicate as much. The "Deprecations" label also denotes this action, and will be applied to relevant [issue tickets](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues?q=is%3Aopen+is%3Aissue+label%3ADeprecations) and [pull requests](https://github.com/CORE-GATECH-GROUP/serpent-tools/pulls?q=is%3Aopen+is%3Apr+label%3ADeprecations).

# Near - medium term
* Export data to [HDF5](https://support.hdfgroup.org/HDF5/)
* Journal publication or technical note on the project
* Remove python 2 support - [#328](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues/328)

# Long term
* Export to other data formats, e.g. [`python-pandas`](https://pandas.pydata.org/), [VTK](https://www.paraview.org/Wiki/ParaView/Data_formats#VTK.28Visualization_ToolKit.29_files)
* C-based parsers for improved performance

# Maintenance / Upkeep
* Benchmarking / profiling
* Move MATLAB data files out of package / repository for cleaner install - [#336](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues/336)
* Improve unit test coverage ([#222](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues/222), [#223](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues/223), [#224](https://github.com/CORE-GATECH-GROUP/serpent-tools/issues/224))