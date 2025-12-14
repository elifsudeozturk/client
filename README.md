# AltyapiClient

### Hakkında ###
Sıfırdan Altyapı Hazırlama rehberinde hazırlanan client source dosyalarının güncellenmiş halidir.  
Adım adım nasıl hazırlandığını öğrenmek istiyorsanız rehber serimizi izleyebilirsiniz.  
https://www.mmotutkunlari.com/konu/s%C4%B1f%C4%B1rdan-altyap%C4%B1-filesi-g%C3%BCncelleme-rehberi-2025.23695/

### Kaynak kodu build etme klavuzu ###
Extern-client-win32-vs2026.rar içindeki Extern klasürünü arşivden çıkartın.  
İlk önce `Extern/cryptopp/cryptest.sln` dosyasını Visual Studio 2026 ile açın.
Daha sonra cryptlib projesini Release (MT) ve Debug (MTd) olarak build ediniz.

Build işlemleri tamamlandıktan sonra `Client/Metin2Client.sln` dosyasını Visual Studio 2026 ile açın.
Açıldıktan sonra projeyi build ediniz.

Aklınıza takılan sorular olursa sitemize gelip sormaktan çekinmeyiniz.
www.mmotutkunlari.com | Whistle