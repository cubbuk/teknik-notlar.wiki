#Kendi email sunucunuzu kurmak
Bu sayfada iki makaleden okuduğum bilgilere Türkçe'ye çevirerek, Ubuntu 14.04 sunucunda mail sunucusu nasıl kurulur bunu anlatmaya çalışacağım. Kullandığım iki makalenin linkleri için: [İlk Makale](http://arstechnica.com/information-technology/2014/02/how-to-run-your-own-e-mail-server-with-your-own-domain-part-1/2/) [İkinci Makale](http://www.krizna.com/ubuntu/setup-mail-server-ubuntu-14-04/) (1.makale yarım kalmış ama güzel bir özet içeriyor, sadece 2. makaleyi okuyarak da kurulum yapabilirsiniz)
Email sunucusu için pek çok ayrı uygulamanın kurulup birbiriyle anlaşabilmesi gerekiyor. Bu parçaları tanıtmakla başlayalım:

MUA: Mail User Agent: Son kullanıcının maillerini görmek için kullandığı uygulamardır. Thunderbird, Outlook örneklerden birkaçıdır.

MTA: Mail Transfer Agent: Emailleri sunucular arası transfer eden esas uygulama MTA'dir. Biz Postfix'i kullanıyor olacağız.

MDA: Mail Delivery Agent. Email istemcinizle email sunucunuz arasındaki mailleri senkronize eden uygulama MDA'dir. Mail sunucunuzdan mailleri alıp kullanıcın posta kutusuna kaydeder. Bu işlem için en çok kullanılan iki protokol POP ve IMAP'dir. Burada MDA için Dovecot'ı kullanacağız. Postfix ve Dovecot bu wiki'de bilgilerini kullandığım makalede söylendiğine göre iyi bir ikili oluyor. 
[1. Makale](http://arstechnica.com/information-technology/2014/02/how-to-run-your-own-e-mail-server-with-your-own-domain-part-1/2/)

Bu noktada IMAP ve POP arasında ne fark var diye sorabilirsiniz: Kısaca söylemek gerekise IMAP daha iyi olan ve tavsiye edilen yöntemdir. Emaillerinizi birden fazla cihazdan kontrol etmek istediğinizde (ev bilgisayarınızdan, ofisten, telefonunuzdan) IMAP'ı kullanmanız gerekir. Bütün cihazlarınıza senkronizasyonu sağlayacaktır. POP3 ise sunucudan aldığı emailleri tek bir bilgisayara senkronize ettikten sonra ana sunucudan mailleri siler, bu sebeple başka bir istemciden maillerinizi kontrol ettiğinizde maillerinizi bulamayabilirsiniz. Bu sebeple IMAP çok daha kullanışlı ve etkili bir protokol.


***


Mail sunucunuzu kurabilmeniz için bir sunucuya ve domain adresine ihtiyacınız var. Sunucu satın almak için Amazon veya OWH'ı kullanabilirsiniz. Domain için de [GoDaddy](http://www.godaddy.com)'i deneyebilirsiniz.

Kullanacağımız sunucu'ya Ubuntu 14.04 yüklü. Ubuntu Postfix ve Dovecot'un yanı sıra ihtiyaç duyacağımız pek çok programı kolaylıkla yükleyebileceğimiz bir işletim sistemi.

**İhtiyaç duyacağımız araçlar:**

* Postfix, email gönderip almak için
* Dovecot, IMAP için
* SpamAssassin spam maillerden kurtulmak için [Ubuntu için](https://help.ubuntu.com/community/PostfixAmavisNew)
* ClamAV virüslerden korunmak için
* Sieve, mail filtresi ve kurallar tanımlamak için
* Roundcube web üzerinden maillerinize ulaşabilmek için
* PostgreSQL (veya MySQL/MariaDB), Roundcube veritabanı olarak kullanıyor
* Nginx and PHP-FPM, RoundCube'ü web üzerinden sunabilmek için gerekli web sunucusu


***

##Ubuntu Kurulum paketleri

Öncelikle ihtiyaç duyduğumuz paketleri yüklememiz gerekiyor. Dovecot ve Postfix'i yükleyerek başlayalım, bu iki paketi beraber yükleyip birbirleriye bağlantısını yapan bir paket var, aşağıdaki komut bu paketi yükleyecek:

    $ sudo apt-get install mail-stack-delivery


Yükleme sırasında Postfix sizi bir ekranla karşılayacaktır, burada `Internet site` seçeneğini seçmelisiniz, çünkü maillerimizi Postfix aracılığı ile gönderip çekeceğiz. Burada farklı bir seçenekle devam ettiyseniz ve bunu değiştirmek istiyorsanız aşağıdaki komutla ayarları güncelleyebilirsiniz:

    sudo dpkg-reconfigure postfix

Şimdi postfix'i yüklemeyle devam edelim (ok tuşlarını kullanarak seçenekler üzerine gelebilirsiniz):

* Nasıl bir mail konfigürasyonu yapılacağı sorulacak, `Internet Site` seçeneğini işaretleyin
* Sistem mail adı soruluyor: Mail sunucunuza vermek istediğiniz ve satın almış olduğunuz domain'i burada kullanabilirsiniz, abc.com gibi.
* Postmaster ve root maillerinin hangi kullanıcının mail kutusuna düşeceğini soruyor. Sunucunuza login olduğunuz kullanıcı adını veya tanımlı herhangi başka bir kullanıcınızın adını burada kullanabilirsiniz.
* Sunucunun cevaplayacağı yani başka yere yönlendirmeyeceği domain isimlerini soruyor. Sistem mail adında kullandığınız adı buraya ekleyerek devam edebilirsiniz,   │ abc.com, ... ekranda kalanları silmenize gerek yok
* Mailler senkron mu kaydedilsin diye soruyor, hayır diyin, senkron yaparsanız yavaşlıkla karşılaşabilirsiniz.
* Bu sunucunun mail göndermesi gereken network blocklarını yazın diyor, çıkan sonucu kaydetmeniz yeterli.
* Maillere verilecek disk miktarı, 0 diyerek limitsiz geçebilirsiniz.
* Adres uzatmak için hangi karakteri kullanacağınızı soruyor, + ile devam edebilirsiniz. (Bu sembole göre tanımladığınız mail adresinde +'dan önce kullandığınız adrese mail atılacaktır, yani deneme+neyazarsanyaz@abc.com mailleri deneme@abc.com'a gönderilecektir, bu sayede aynı mail kutusuna birden fazla adresle ulaşabilirsiniz )
* Hangi internet protokolleri kullanılsın diye soracak? `all` hepsi diyerek geçebilirsiniz.

