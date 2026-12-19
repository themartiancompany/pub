[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)


# Pub

[Ur](
  https://ur.humaninstrumentalityproject.org)
reference publishing tool.


##  Installation

The progams in this repository can be installed
from source using GNU Make:

```bash
$ make
# make \
   install
```

By default the application expects to be run from a
[FHS /usr tree](
  https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard)
but you can also run it standalone.

The
[universal build recipe](
  https://ur.docs.humaninstrumentalityproject.org/UniversalRecipes.md),
seamlessly compatible with all
[pacman](
  https://man.archlinux.org/man/pacman.8.en)
environments on virtually all operating systems,
is available on the Ur itself (so if you got this
repository intact you should be able to recover it
from the
[Ethereum Virtual Machine File System](
  https://github.com/themartiancompany/evmfs)
at any time).
HTTP mirrors are made available on
The Martian Company's Github at the
[`pub-ur`](
  https://github.com/themartiancompany/pub-ur).

To upgrade the software from with `ur` you
can type

```bash
ur \
  pub
```

The universal recipe can be built with
[reallymakepkg](
  https://reallymakepkg.humaninstrumentalityproject.org)
and depending on the OS platform even using the standard
[makepkg](
  https://man.archlinux.org/man/makepkg.8.en).

Missing dependencies will be reported to user at runtime
so if you're looking for a complete list we strongly
suggest consulting the universal build recipe.

Javascript port initial builds are available on the
[NPM](
  https://npmjs.com/package/publishing-program).

A mirror of the source code is published on
The Martian Company's Github namespace on
[`themartiancompany/pub`](
  https://github.com/themartiancompany/pub).


### Documentation

Ur application store documentation in HTML format
can be consulted on the
[`ur-docs`](
  https://github.com/themartiancompany/ur-docs)
repository's
[Github Pages](
  https://themartiancompany.github.io/ur-docs).


#### Manuals

Manual entries for the `pub`
can be consulted using the `man` utility and are
automatically installed with the program.

```bash
man \
  pub
```

The program manuals can be browsed in HTML format on
[`pub.man.humaninstrumentalityproject.org`](
  https://pub.man.humaninstrumentalityproject.org).

A mirror of the
[`man`](
  https://github.com/themartiancompany/pub-man)
submodule repository containing manuals' source
code is on The Martian Company's
[Github Pages](
  https://themartiancompany.github.io/pub-man). 


## License

The `pub` Ur application store publishing program
is released by Pellegrino Prevete under the terms of the
[GNU Affero General Public License version 3](
  COPYNG).
