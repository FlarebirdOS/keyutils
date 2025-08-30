pkgname=keyutils
pkgver=1.6.3
pkgrel=1
pkgdesc="Linux Key Management Utilities"
arch=('x86_64')
url="https://www.kernel.org"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'bash'
    'glibc'
)
backup=(etc/request-key.conf)
source=(https://git.kernel.org/pub/scm/linux/kernel/git/dhowells/keyutils.git/snapshot/${pkgname}-${pkgver}.tar.gz
    request-key.conf.patch
    reproducible.patch)
sha256sums=(a61d5706136ae4c05bd48f86186bcfdbd88dd8bd5107e3e195c924cfc1b39bb4
    203c602c61ed94ccd423a0a453d74143d678c641a9a4486367576ee8af2cb8d6
    7bb7400b2b8c8f0288c86ec9191f8964a1e682745a204013d5fc7c2e1a253d8e)

prepare() {
    cd ${pkgname}-${pkgver}

    # fix paths of binaries in /etc/request-key.conf
    patch -Np0 -i ${srcdir}/request-key.conf.patch

    # make keyutils reproducible
    patch -Np1 -i ${srcdir}/reproducible.patch

    sed -e 's/^\(USR\)\?LIBDIR\s*:=.*$/\1LIBDIR=\/usr\/lib64/' -i Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    make CC="${CHOST}-gcc" CFLAGS="${CFLAGS}" LDFLAGS="${LDFLAGS}" SBINDIR=/usr/sbin BINDIR=/usr/bin
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} NO_ARLIB=1 SBINDIR=/usr/sbin BINDIR=/usr/bin install
}
