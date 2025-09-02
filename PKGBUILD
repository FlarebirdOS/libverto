pkgname=libverto
pkgver=0.3.2
pkgrel=1
pkgdesc="Main event loop abstraction library"
arch=('x86_64')
url="https://github.com/latchset/libverto"
license=('MIT')
depends=(
    'glibc'
    'libevent'
)
source=(https://github.com/latchset/libverto/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(8d1756fd704f147549f606cd987050fb94b0b1ff621ea6aa4d6bf0b74450468a)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-libevent
        --without-libev
        --without-glib
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

