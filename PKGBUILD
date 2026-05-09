# Maintainer: Your Name <you@example.com>

pkgname=texlive-arxiv
pkgver=2025.0
pkgrel=1
pkgdesc='Controller package for an arXiv-versioned TeX Live installation'
arch=('any')
url='https://github.com/zilin/pacman-texlive-arxiv'
license=('MIT')
depends=('bash' 'coreutils' 'findutils' 'gawk' 'grep' 'perl' 'sed' 'tar' 'wget' 'xz')
optdepends=(
  'sudo: run helper actions as root from an unprivileged shell'
  'rsync: optional mirror-friendly download tooling'
)
backup=('etc/texlive-arxiv/texlive-arxiv.conf')
source=(
  'texlive-arxiv'
  'texlive-arxiv.conf'
  'texlive-arxiv-full.profile.in'
  'README.md'
  'LICENSE'
)
sha256sums=('SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP')

package() {
  install -Dm755 texlive-arxiv "$pkgdir/usr/bin/texlive-arxiv"
  install -Dm644 texlive-arxiv.conf "$pkgdir/etc/texlive-arxiv/texlive-arxiv.conf"
  install -Dm644 texlive-arxiv-full.profile.in \
    "$pkgdir/usr/share/texlive-arxiv/profiles/texlive-arxiv-full.profile.in"
  install -Dm644 README.md "$pkgdir/usr/share/doc/texlive-arxiv/README.md"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
