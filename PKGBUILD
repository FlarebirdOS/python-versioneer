pkgname=python-versioneer
pkgver=0.29
pkgrel=1
pkgdesc="A tool for managing a recorded version number in setuptools-based python projects"
arch=('x86_64')
url="https://github.com/python-versioneer/python-versioneer"
license=('custom:Unlicense')
depends=(
    'python'
    'python-setuptools'
)
makedepends=(
    'git'
    'python-build'
    'python-installer'
    'python-wheel'
)
source=(git+ssh://git@github.com/python-versioneer/python-versioneer#commit=28c613dbef5fce09dc3ba6b1baa811c2d76b2245)
sha256sums=(705dd52bb045676730c3a43587e362fafc1964e244e2effe5a81c29e627db081)

pkgver() {
    cd ${pkgname}

    git describe --tags | sed 's/^v//'
}

build() {
    cd ${pkgname}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
