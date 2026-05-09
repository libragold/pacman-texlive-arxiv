# texlive-arxiv

`texlive-arxiv` is a small Arch package that installs a controller command for
managing a TeX Live tree matched to the TeX Live release you want to target for
arXiv submissions.

The pacman package does not contain TeX Live itself. It installs:

- `/usr/bin/texlive-arxiv`
- `/etc/texlive-arxiv/texlive-arxiv.conf`
- `/usr/share/texlive-arxiv/profiles/texlive-arxiv-full.profile.in`

The helper installs TeX Live separately under `/opt`:

```text
/opt/texlive-arxiv/
  current -> /opt/texlive-arxiv/versions/2025
  versions/
    2025/
    2026/
```

This keeps each TeX Live release isolated, makes switching a symlink update, and
makes old-version removal a bounded directory delete.

## Build and Install the Controller Package

From this repository:

```sh
makepkg -si
```

This only installs the controller package. It does not download or install the
full TeX Live tree.

## Install TeX Live 2025

```sh
sudo texlive-arxiv install
```

The default version is configured in `/etc/texlive-arxiv/texlive-arxiv.conf`:

```sh
TLARXIV_DEFAULT_VERSION=2025
```

By default the helper uses the historic TeX Live final repository for the chosen
year:

```text
https://ftp.math.utah.edu/pub/tex/historic/systems/texlive/{version}/tlnet-final
```

You can override the version or repository:

```sh
sudo texlive-arxiv install --version 2025
sudo texlive-arxiv install --version 2025 --repository https://example.invalid/tlnet-final
```

## Use a Version

```sh
sudo texlive-arxiv use 2025
```

`switch` is accepted as an alias:

```sh
sudo texlive-arxiv switch 2025
```

## Shell Setup

For an interactive shell:

```sh
eval "$(texlive-arxiv env)"
```

For a persistent setup, add that line to your shell startup file, or add the
current TeX Live bin directory explicitly:

```sh
export PATH=/opt/texlive-arxiv/current/bin/x86_64-linux:$PATH
```

The helper can print the active bin directory:

```sh
texlive-arxiv path
```

## List Installed Versions

```sh
texlive-arxiv list
```

Example:

```text
Root: /opt/texlive-arxiv
Current: /opt/texlive-arxiv/versions/2025
Installed versions:
  * 2025
    2026
```

## Uninstall an Old Version

```sh
sudo texlive-arxiv uninstall 2025
```

The helper refuses to remove the currently selected version unless you pass
`--force`:

```sh
sudo texlive-arxiv uninstall 2025 --force
```

The removal logic only deletes directories inside
`/opt/texlive-arxiv/versions`.

## Updating Later

When arXiv moves from TeX Live 2025 to TeX Live 2026:

1. Edit `/etc/texlive-arxiv/texlive-arxiv.conf` or this repository's
   `texlive-arxiv.conf` and set `TLARXIV_DEFAULT_VERSION=2026`.
2. Install the new tree:

   ```sh
   sudo texlive-arxiv install --version 2026
   ```

3. Switch to it:

   ```sh
   sudo texlive-arxiv use 2026
   ```

4. After confirming your documents build, remove the older tree:

   ```sh
   sudo texlive-arxiv uninstall 2025
   ```

## TeX Live Profile

The included profile uses `scheme-full`, disables source and documentation
payloads, and leaves path integration to this controller. This is intended to be
similar in spirit to a full non-GUI TeX Live install: most LaTeX packages are
available up front, while the generated `/opt/texlive-arxiv/current` symlink
controls which release your shell sees.

`tlmgr` remains present inside each versioned tree for rare emergency use, but
the intended workflow is to install a complete yearly tree and avoid frequent
package-by-package updates.
