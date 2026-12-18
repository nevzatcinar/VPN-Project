# VPN-Project

Kişisel WireGuard VPN kurulumu için temel dosyalar ve yönergeler.

> GitHub deposu herkese açık. Gerçek sunucu adresini, `.conf` bağlantı profillerini, QR kodlarını veya özel anahtarları buraya ekleme. Bu depodaki konum dosyası yalnızca örnek şablondur.

## Kişisel WireGuard VPN — çok konumlu kurulum paketi

Bu paket, kendi yönettiğin Linux VPS'lerde [WireGuard Easy](https://github.com/wg-easy/wg-easy) çalıştırır. Her çıkış ülkesi için ayrı bir VPS kullanılır. Aynı `compose.yaml` dosyasını her VPS'e kur; ardından o sunucuda cihaz profilleri oluştur. WireGuard uygulamasında istediğin ülkenin profilini açarak internet çıkış konumunu seçersin.

**İlk planlanan çıkış konumu: Almanya.** Sunucuyu seçtiğinde adres ve sağlayıcı bilgilerini `locations.example.yaml` dosyasına ekleyebilirsin. Başka bir ülke eklemek için ayrıca o ülkede bir VPS gerekir.

## Nasıl çalışır?

- Seyahat ederken, o sırada bulunduğun ağ WireGuard UDP bağlantısına izin veriyorsa, profillerinden birine bağlanırsın.
- Trafiğin, seçtiğin profilin sunucusundan internete çıkar. Örneğin Almanya'daki VPS profili, Almanya çıkışı sağlar.
- Her konumun yönetim paneli ve cihaz profilleri ayrıdır. Aynı cihaz için her konumda ayrı bir profil oluşturup WireGuard uygulamasına ekle.
- Tüm ülkelerde bağlanma garantisi verilemez. Bazı ağlar WireGuard UDP trafiğini kısıtlayabilir. Daha sonra bu ağlar için farklı bir erişim katmanı eklemek gerekebilir.

Her ülkeye ayrı VPS koymak, o ülkede ayrı sunucu ve bakım maliyeti demektir. Bu başlangıç paketi ülke listesini veya sunucu kiralamayı içermez; önce istenen konumlar belirlenir.

## Her VPS için gerekenler

- Yönetebildiğin, genel IP adresi veya alan adı olan bir Linux sunucu
- Sunucuda Docker ve Docker Compose
- Sağlayıcı güvenlik duvarında `51820/UDP` izni

WG Easy'nin resmi kurulum belgesi genel IP/alan adı ve uyumlu `arm64` veya `x86_64` sunucu gerektiğini belirtiyor. Sürümler için `latest` yerine `15` ana sürüm etiketi kullanılıyor.

## Her konumda kurulum

1. `compose.yaml` dosyasını o VPS'e, örneğin `/opt/kisisel-vpn/compose.yaml` konumuna kopyala.
2. VPS'in güvenlik duvarında WireGuard için `51820/UDP` portunu aç. UFW kullanıyorsan:

   ```sh
   sudo ufw allow 51820/udp
   ```

3. Sunucuda proje klasörüne geçip hizmeti başlat:

   ```sh
   cd /opt/kisisel-vpn
   sudo docker compose up -d
   ```

4. Yönetim ekranı yalnızca sunucunun kendi yerel arayüzünde dinler. Kendi bilgisayarında bu VPS'e SSH tüneli aç:

   ```sh
   ssh -L 51821:127.0.0.1:51821 sunucu-kullanicisi@SUNUCU_IP
   ```

5. Tarayıcıda `http://127.0.0.1:51821` adresini aç. İlk yönetici hesabını oluştur, o VPS'in genel IP adresini/alan adını ayarla ve cihazın için profil oluştur.
6. Diğer konumların VPS'lerinde de aynı adımları uygula; her sunucuda o konumu belirten bir profil adı kullan.
7. Profilleri WireGuard uygulamana ekle. Ülke değiştirmek için uygulamada istediğin profilin tünelini etkinleştir. QR kodu ve `.conf` dosyası özel anahtar içerir; bunları mesajlaşma uygulamalarında veya GitHub'da paylaşma.

## Bakım

- Her sunucuda yeni sürüme geçmek için `sudo docker compose pull` ve ardından `sudo docker compose up -d` çalıştır.
- `docker compose down -v` kullanma; `-v` o sunucunun kalıcı VPN verisini ve anahtarlarını siler.
- Her sunucudaki `/etc/wireguard` verisi ayrı Docker kalıcı hacminde saklanır. Her konumun verisini şifreli yedekle.
- `51821/TCP` yönetim portunu internet güvenlik duvarında açma. Bu pakette sadece WireGuard'ın `51820/UDP` portu internete yönlendirilmiştir.

## Kaynak ve sınırlar

Kurulum modeli, resmi [WG Easy deposundaki Compose örneğini](https://github.com/wg-easy/wg-easy/blob/master/docker-compose.yml) temel alır. Yönetim paneli portu bu pakette dış ağa kapatılıp yerel arayüzle sınırlandırılmıştır.

Bu dosyalar VPN sunucularını barındırmaz veya VPS kiralamaz; her seçilen çıkış ülkesi için sana ait bir sunucu gerekir. Ülke sayısı, maliyet ve erişilebilirlik seçilen sağlayıcıya ve bağlandığın ağın kurallarına bağlıdır.

