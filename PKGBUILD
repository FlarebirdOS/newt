pkgname=newt
pkgver=0.52.25
pkgrel=2
pkgdesc="Not Erik's Windowing Toolkit - text mode windowing with slang"
arch=('x86_64')
url="https://pagure.io/newt"
license=('LGPL-2.0-or-later')
depends=(
    'gpm'
    'popt'
    'slang'
)
makedepends=('python')
options=('!makeflags')
source=(https://releases.pagure.org/newt/${pkgname}-${pkgver}.tar.gz)
sha256sums=(ef0ca9ee27850d1a5c863bb7ff9aa08096c9ed312ece9087b30f3a426828de82)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -e '/install -m 644 $(LIBNEWT)/ s/^/#/' \
        -e '/$(LIBNEWT):/,/rv/ s/^/#/'          \
        -e 's/$(LIBNEWT)/$(LIBNEWTSH)/g'        \
        -i Makefile.in
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-gpm-support
        --with-python=python3.14
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
