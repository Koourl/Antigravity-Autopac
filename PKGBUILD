pkgname=antigravity
pkgver=0.0.0
pkgrel=1
pkgdesc="Google Antigravity"
arch=('x86_64')
url="https://antigravity.google"
license=('custom')
depends=('alsa-lib' 'at-spi2-core' 'cairo' 'dbus' 'expat' 'gcc-libs' 'glib2' 'glibc' 'gtk3' 'libcups' 'libdrm' 'libnotify' 'libsecret' 'libx11' 'libxcb' 'libxcomposite' 'libxdamage' 'libxext' 'libxfixes' 'libxkbcommon' 'libxrandr' 'mesa' 'nspr' 'nss' 'pango' 'xdg-utils')
options=('!strip' '!debug')
source=("antigravity.deb")
sha256sums=('SKIP')

package() {
    tar -xf data.tar.* -C "$pkgdir/"
    
    # 修正部分目录权限以符合 Arch 规范
    find "$pkgdir" -type d -exec chmod 755 {} +
    
    # 确保主程序有全局软链接可用
    if [ -f "$pkgdir/usr/share/antigravity/antigravity" ] && [ ! -e "$pkgdir/usr/bin/antigravity" ]; then
        mkdir -p "$pkgdir/usr/bin"
        ln -s /usr/share/antigravity/antigravity "$pkgdir/usr/bin/antigravity"
    fi
}
