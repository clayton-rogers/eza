# Maintainer: kpcyrd <kpcyrd[at]archlinux[dot]org>
# Maintainer: Caleb Maclennan <caleb@alerque.com>
# Maintainer: Orhun Parmaksız <orhun@archlinux.org>

pkgname=eza
pkgver=0.23.5
pkgrel=2.2
pkgdesc="A modern replacement for ls (community fork of exa)"
url="https://github.com/eza-community/$pkgname"
arch=(x86_64)
license=(EUPL-1.2)
provides=(exa)
replaces=(exa)
conflicts=(exa)
depends=(glibc # libc.so libm.so
         libgcc libgcc_s.so
         libgit2 libgit2.so)
makedepends=(cargo
             pandoc)
_archive="$pkgname-$pkgver"
source=("$url/archive/refs/tags/v$pkgver/$_archive.tar.gz"
	0001-fix-cli-require-explicit-stdin-flag-to-read-standard.patch
	0002-fix-tests-handle-potential-BrokenPipe-in-integration.patch)
sha256sums=('bbf179f2611c904014431740b559e8055276c12fcf978a7e31c271663548337f'
	'6862bb708fb10fe6f1fa3b63c455c14a2c23720fa2fb08076340570a3d843294'
	'8694d1057e9fdb707a7c0e7023706fc537b1d48b7758f1038811489a6fd92527')
b2sums=('dd5c8d231210000db2a9bbe3d4063eb1b6a00fd3336c8424861664250dd2948a4d3b1f3d2fd0a4966b0ef68151c26bf8e3236f1a64142c9ab960cf20e62cb2e3'
	'bb5470e31f453a3213d8fe5786189d700fbda7ef4a2a80b0519e5e8bad17e1a5098b077b7796096ddd1e6919c39323e92dd0ca535ce8bd62c87f215aa2187538'
	'8d4ea640987d1830339b95c4963f2fb9f28323b83cb7b292eec1e831689aba9b9ff37c2fbc58133c18a4f3885b2470d81546e97e3467aedd079305335de2116d')

_srcenv() {
	cd "$_archive"
	export CARGO_HOME="$srcdir"
	export CARGO_PROFILE_RELEASE_DEBUG=2
	export CARGO_PROFILE_RELEASE_STRIP=false
	export CARGO_PROFILE_RELEASE_LTO=true
	export CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1
	export CARGO_PROFILE_RELEASE_OPT_LEVEL=3
	CFLAGS+=' -ffat-lto-objects'
	# Make sure the build fails if our system libgit2 is out
	# of range rather than silently starting to vendor it.
	export LIBGIT2_NO_VENDOR=1
}

prepare() {
	_srcenv
	# Apply upstream PR #1923 (fixes #1568/#1725): only read paths from stdin
	# when --stdin is explicit; default to the current directory otherwise.
	patch -Np1 -i "$srcdir/0001-fix-cli-require-explicit-stdin-flag-to-read-standard.patch"
	patch -Np1 -i "$srcdir/0002-fix-tests-handle-potential-BrokenPipe-in-integration.patch"
	cargo fetch --locked --target host-tuple
}

build() {
	_srcenv
	cargo build --frozen --release
	mkdir -p target/man
	for manpage in eza.1 eza_colors.5 eza_colors-explanation.5; do
		pandoc --standalone -f markdown -t man "man/${manpage}.md" > "target/man/${manpage}"
	done
}

check() {
	_srcenv
	cargo test --frozen --release
	target/release/eza -la
}

package() {
	cd "$_archive"
	install -Dm0755 -t "$pkgdir/usr/bin/" "target/release/$pkgname"
	ln -s "$pkgname" "$pkgdir/usr/bin/exa"

	install -Dm0644 -t "$pkgdir/usr/share/bash-completion/completions/" "completions/bash/$pkgname"
	install -Dm0644 -t "$pkgdir/usr/share/zsh/site-functions/" "completions/zsh/_$pkgname"
	install -Dm0644 -t "$pkgdir/usr/share/fish/vendor_completions.d/" "completions/fish/$pkgname.fish"

	install -Dm0644 -t "$pkgdir/usr/share/man/man1/" target/man/*.1
	install -Dm0644 -t "$pkgdir/usr/share/man/man5/" target/man/*.5

	install -Dm0644 -t "$pkgdir/usr/share/licenses/$pkgname/" LICENSE.txt
}
