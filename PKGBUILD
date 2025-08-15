# Maintainer: Your Name <youremail@domain.com>
pkgname=checkdog
pkgver=1.0.0
pkgrel=1
pkgdesc="A simple health monitor"
arch=('any')
url="https://github.com/ftiasch/checkdog"
license=('MIT')
depends=('python')
source=("checkdog")
sha256sums=('SKIP')

package() {
	install -Dm755 "$srcdir/checkdog" "$pkgdir/usr/bin/checkdog"
}
