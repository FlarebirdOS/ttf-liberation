pkgname=ttf-liberation
pkgver=2.1.5
pkgrel=1
pkgdesc="Font family which aims at metric compatibility with Arial, Times New Roman, and Courier New"
arch=('x86_64')
url="https://github.com/liberationfonts/liberation-fonts"
license=('custom:OFL')
source=(https://github.com/liberationfonts/liberation-fonts/files/7261482/liberation-fonts-ttf-2.1.5.tar.gz)
sha256sums=(7191c669bf38899f73a2094ed00f7b800553364f90e2637010a69c0e268f25d0)

package() {
    cd liberation-fonts-ttf-${pkgver}

    install -Dm644 -t ${pkgdir}/usr/share/fonts/${pkgname#ttf-} *.ttf
}
