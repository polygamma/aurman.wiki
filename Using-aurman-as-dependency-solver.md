It is possible to use **aurman** as *dependency solver* only.

### Usage
Instead of calling `aurman` with the relevant options, call `aurmansolver` instead.

The operation has to be `-S` or `--sync`.

The command line options which will be used by the solver are:

- `--deep_search`
- `--aur`
- `--repo`
- `--domain name`
- `--holdpkg name`
- `--holdpkg_conf`
- `--needed`
- `--ignore`
- `--ignoregroup`
- `-u`, `--sysupgrade`

*explanations of those options are in the README.md of the GitHub repository*

### Output

#### Return code
will be **0** in case of **at least one valid solution**,

**1 otherwise**.

#### stdout
In case of **at least one valid solution**, **stdout** will contain only the solutions.

**JSON** is used in this case.

The format is the following:

`print(solutions)`

`solutions = [ solution1, solution2, ... ]`

`solution = [ package1, package2, ... ]`

`package = {  }` - for the currently possible values see `src/aurman/classes.py` -> `class Package` -> `def __init__`

Example output for `aurmansolver -S aurman-git pacman pacaur`:
```
[
  [
    {
      "name": "pacman",
      "version": "5.0.2-2",
      "depends": [
        "bash",
        "glibc",
        "libarchive",
        "curl",
        "gpgme",
        "pacman-mirrorlist",
        "archlinux-keyring"
      ],
      "conflicts": [
        "pacman-contrib"
      ],
      "optdepends": [],
      "provides": [
        "pacman-contrib"
      ],
      "replaces": [
        "pacman-contrib"
      ],
      "pkgbase": "pacman",
      "install_reason": null,
      "makedepends": null,
      "checkdepends": null,
      "type_of": "REPO_PACKAGE",
      "repo": "core",
      "groups": [
        "base",
        "base-devel"
      ]
    },
    {
      "name": "aurman-git",
      "version": "2.6.r0.g9b17a42-1",
      "depends": [
        "python",
        "expac",
        "python-requests",
        "pyalpm",
        "pacman",
        "sudo",
        "git"
      ],
      "conflicts": [],
      "optdepends": [],
      "provides": [],
      "replaces": [],
      "pkgbase": "aurman-git",
      "install_reason": null,
      "makedepends": [],
      "checkdepends": [],
      "type_of": "DEVEL_PACKAGE",
      "repo": null,
      "groups": []
    },
    {
      "name": "pacaur",
      "version": "4.7.10-1",
      "depends": [
        "cower",
        "expac",
        "sudo",
        "git"
      ],
      "conflicts": [],
      "optdepends": [],
      "provides": [],
      "replaces": [],
      "pkgbase": "pacaur",
      "install_reason": null,
      "makedepends": [
        "perl"
      ],
      "checkdepends": [],
      "type_of": "AUR_PACKAGE",
      "repo": null,
      "groups": []
    }
  ]
]

```
**Notice**: `type_of` may contain `AUR_PACKAGE`, `DEVEL_PACKAGE` or `REPO_PACKAGE`

`DEVEL_PACKAGE` packages are AUR packages, but with a development ending as it was detected by aurman.

For the possible Enum values see `src/aurman/classes.py` -> `class PossibleTypes`


***


In case of **no valid solution**, the content of **stdout** is not strictly defined. It will contain the default aurman error messages. e.g.

`aurmansolver -S plasma-git-meta` yields:

```
!! While searching for solutions the following errors occurred:
:: Not provided: botan-1.10 but needed by qca-qt5-git-v2.1.1.7.g558f819-1
:: Not provided: discover-git but needed by plasma-git-meta-20151106-1
:: Not provided: oxygen-git but needed by plasma-git-meta-20151106-1

!! we could not find a solution
!! if you think that there should be one, rerun aurman with the --deep_search flag
```

**Notice**: For parsing of those messages see `src/aurman/classes.py` -> `class DepAlgoFoundProblems` and all *subclasses*

`def __repr__` defines the error messages.