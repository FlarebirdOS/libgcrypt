pkgname=libgcrypt
pkgver=1.11.2
pkgrel=1
pkgdesc="General purpose cryptographic library based on the code from GnuPG"
arch=('x86_64')
url="https://www.gnupg.org"
license=('BSD-3-Clause'
    'BSD-3-Clause OR GPL-2.0-only'
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
    'LGPL-2.1-or-later'
    'X11'
    'LicenseRef-scancode-public-domain'
    'LicenseRef-OCB1')
depends=('glibc' 'libgpg-error')
options=('!emptydirs')
source=(https://www.gnupg.org/ftp/gcrypt/${pkgname}/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(6ba59dd192270e8c1d22ddb41a07d95dcdbc1f0fb02d03c4b54b235814330aac)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --disable-padlock-support
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
    make -C doc html
    makeinfo --html --no-split -o doc/gcrypt_nochunks.html doc/gcrypt.texi
    makeinfo --plaintext       -o doc/gcrypt.txt           doc/gcrypt.texi
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -v -dm755   ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -v -m644    README doc/{README.apichanges,fips*,libgcrypt*} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}

    install -v -dm755   ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/html
    install -v -m644 doc/gcrypt.html/* ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/html
    install -v -m644 doc/gcrypt_nochunks.html ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -v -m644 doc/gcrypt.{txt,texi} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
