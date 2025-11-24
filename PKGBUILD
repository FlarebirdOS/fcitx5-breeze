pkgname=fcitx5-breeze
pkgver=3.1.0
pkgrel=1
pkgdesc="Fcitx5 theme to match KDE's Breeze style."
arch=('x86_64')
url="https://gitlab.com/scratch-er/fcitx5-breeze"
license=('GPL-3.0-or-later')
makedepends=(
    'git'
    'inkscape'
    'python'
)
source=(git+https://gitlab.com/scratch-er/fcitx5-breeze.git#tag=v${pkgver})
sha256sums=(df6e1877e0bbb53563f20ac3a35184f92521649a5e73c36b407a31475959d017)

build() {
    cd ${pkgname}

    ./build.py
}

package() {
    cd ${pkgname}

    install -dm755 ${pkgdir}/usr/share/fcitx5/themes

    ./install.sh ${pkgdir}/usr
}
