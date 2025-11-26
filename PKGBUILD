pkgname=xosd
pkgver=2.2.14
pkgrel=1
pkgdesc="Displays text on your screen. On-Screen-Display-libs for some tools"
arch=('x86_64')
license=('GPL-2.0-or-later AND GPL-1.0-or-later')
url="https://sourceforge.net/projects/libxosd/"
depends=(
    'bash'
    'libxinerama'
    'libxt'
)
source=(https://downloads.sourceforge.net/libxosd/${pkgname}-${pkgver}.tar.gz
    https://deb.debian.org/debian/pool/main/x/xosd/xosd_$pkgver-2.1.debian.tar.xz)
sha256sums=(4f1fa96f4895baee6a3cba40f188a0da23bbac9d68e8c326d749e084143cb508
    ccde8324c909d75e60b124146d1e20c6a586385934dc15df02b7209f7324322d)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -p1 < ${srcdir}/debian/patches/25_fix_mangapges.diff
    patch -p1 < ${srcdir}/debian/patches/328676.diff
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --mandir=/usr/share/man
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    sed -i 's/AC_DEFUN(AM_PATH_LIBXOSD,/AC_DEFUN([AM_PATH_LIBXOSD],/' ${pkgdir}/usr/share/aclocal/libxosd.m4
}
