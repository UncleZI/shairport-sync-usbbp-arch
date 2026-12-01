# Maintainer: UncleZI
_pkgname=shairport-sync
pkgname=$_pkgname-usbbp-git
pkgver=5.6.3.r0.g7ce90d89
pkgrel=1
pkgdesc="Classic AirPlay 1 (RAOP) bit-perfect audio player compiled strictly for ALSA USB DACs"
arch=('x86_64')
url="https://github.com/UncleZI/shairport-sync-usbbp-arch"
license=('MIT')
makedepends=('autoconf' 'automake' 'libtool' 'xxd' 'git')
depends=('openssl' 'avahi' 'popt' 'libconfig' 'alsa-lib' 'libsoxr' 'ffmpeg')
provides=('shairport-sync')
conflicts=('shairport-sync' 'shairport-sync-git')
options=('!debug')
backup=('etc/shairport-sync.conf')
source=("$_pkgname::git+https://github.com/mikebrady/shairport-sync#branch=master"
        "shairport-sync.sysusers")
sha256sums=('SKIP'
            'bc2d92254910996e837d1c4c7dd81eddfb96a9f5f0cb2faad9fcb0414ea79a1d')

prepare() {
  cd "$srcdir/$_pkgname"
  sed -i 's|\sgetent| # getent|g' Makefile.am
}

pkgver() {
  cd "$srcdir/$_pkgname"
  git describe --long --tags | sed 's/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
  cd "$srcdir/$_pkgname"
  autoreconf -i -f
  ./configure \
    --prefix=/usr \
    --sysconfdir=/etc \
    --with-alsa \
    --with-avahi \
    --with-pkg-config \
    --with-configfiles \
    --with-ssl=openssl \
    --with-metadata \
    --with-soxr \
    --with-ffmpeg \
    --with-systemd-startup
  make
}

package() {
  cd "$srcdir/$_pkgname"
  make DESTDIR="$pkgdir" install
  install -D -m644 "$srcdir"/shairport-sync.sysusers "$pkgdir"/usr/lib/sysusers.d/shairport-sync.conf
  install -D -m644 LICENSES "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

