# Maintainer: Your Name <your-email@example.com>
pkgname=omarchy-styles
pkgver=1.0.0
pkgrel=1
pkgdesc="Interactive TUI theme installer for omarchy themes"
arch=('any')
url="https://github.com/yourusername/omarchy-styles"
license=('MIT')
depends=('gum' 'jq' 'curl' 'bash')
source=("omarchy-styles.sh")
sha256sums=('SKIP')

package() {
  install -Dm755 "$srcdir/omarchy-styles.sh" \
    "$pkgdir/usr/bin/ostyles"
}
