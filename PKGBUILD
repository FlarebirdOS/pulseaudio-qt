pkgname=pulseaudio-qt
pkgver=1.7.0
pkgrel=1
pkgdesc="Qt bindings for libpulse"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.1-only'
    'LGPL-3.0-only'
)
depends=(
    'gcc-libs'
    'glibc'
    'libpulse'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'qt6-qtdoc'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/pulseaudio-qt/${pkgname}-${pkgver}.tar.xz)
sha256sums=(6a18db76dd2bcc3df7d9a9379c025295817264baa1f2ed8caaac7da44e04e931)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_QCH=ON
        -D BUILD_TESTING=OFF
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D QT_MAJOR_VERSION=6
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
