About conda-feedstock
=====================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/rc-conda-feedstock/blob/main/LICENSE.txt)

Home: https://conda.io/

Package license: BSD-3-Clause

Summary: OS-agnostic, system-level binary package and environment manager.

Development: https://github.com/conda/conda

Documentation: https://docs.conda.io/projects/conda/en/stable/

Conda is an open source package management system and environment
management system for installing multiple versions of software packages
and their dependencies and switching easily between them. It works on
Linux, OS X and Windows, and was created for Python programs but can
package and distribute any software.

Current build status
====================


<table><tr>
    <td>GitHub Actions</td>
    <td>
      <a href="https://github.com/ramona-oss/rc-conda-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/rc-conda-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-conda-green.svg)](https://anaconda.org/ramonaoptics/conda) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/conda.svg)](https://anaconda.org/ramonaoptics/conda) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/conda.svg)](https://anaconda.org/ramonaoptics/conda) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/conda.svg)](https://anaconda.org/ramonaoptics/conda) |

Installing conda
================

Installing `conda` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install conda
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install conda
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add conda
# for installing globally
pixi global install conda
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `conda` available on your platform:

<details>
<summary>With conda</summary>

```
conda search conda --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search conda --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search conda --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search conda --channel ramonaoptics

# List packages depending on `conda`:
mamba repoquery whoneeds conda --channel ramonaoptics

# List dependencies of `conda`:
mamba repoquery depends conda --channel ramonaoptics
```

</details>




Updating conda-feedstock
========================

If you would like to improve the conda recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/conda-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@beeankha](https://github.com/beeankha/)
* [@dbast](https://github.com/dbast/)
* [@isuruf](https://github.com/isuruf/)
* [@jakirkham](https://github.com/jakirkham/)
* [@jezdez](https://github.com/jezdez/)
* [@kenodegard](https://github.com/kenodegard/)
* [@mbargull](https://github.com/mbargull/)
* [@ocefpaf](https://github.com/ocefpaf/)

