pkgname=apr-util
pkgver=1.6.3
pkgrel=1
pkgdesc="The Apache Portable Runtime"
arch=('x86_64')
url="https://apr.apache.org/"
license=('Apache-2.0')
depends=(
    'apr'
    'expat'
    'glibc'
    'libxcrypt'
)
makedepends=(
    'db'
    'gdbm'
    'libldap'
    'mariadb-libs'
    'nss'
    'openssl'
    'postgresql-libs'
    'python'
    'sqlite'
    'unixodbc'
)
source=(https://www.apache.org/dist/apr/${pkgname}-${pkgver}.tar.bz2
    disable-failing-nss-tests.patch)
sha256sums=(a41076e3710746326c3945042994ad9a4fcac0ce0277dd8fea076fec3c9772b5
    fa1646e1d9fa579dfe3cb91fa3acb3d699111e656eb12bfc057d48e7dae9015b)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/disable-failing-nss-tests.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-apr=/usr
        --with-ldap
        --with-crypto
        --with-gdbm=/usr
        --with-sqlite3=/usr
        --with-nss=/usr
        --with-odbc=/usr
        --with-berkeley-db=/usr
        --with-pgsql=/usr
        --with-mysql=/usr
        --with-oracle=/usr
        --with-openssl=/usr
        ${configure_options}
    )

    export CFLAGS="$CFLAGS -std=gnu89"

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
