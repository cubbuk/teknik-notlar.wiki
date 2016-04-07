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

**Dovecot ve Postfix bağlantısı
Biz yukarıda `mail-stack-delivery` paketini yükleyerek zaten Dovecot ve Postfix bağlantısını yaptık. Ama bu iki uygulamayı ayrı ayrı yüklediğinizde aşağıdaki bölümleri postfix'in konfigürasyon dosyası olan ` /etc/postfix/main.cf` dosyasına yüklemeniz gerekiyor. Postfix parametrelerini bu dosyası elle güncelleyerek veya `postconf` komutunu kullanarak değiştirebilirsiniz.
Komut ile home_mailbox parametresini Maildir yapmak için (mail kutusu formatı default mbox, biz Maildir yapıyoruz): 
    
    sudo postconf -e 'home_mailbox = Maildir/'

    Veya dosyayı açıp da parametreleri değiştirebilirsiniz.

    home_mailbox = Maildir/
    smtpd_sasl_type = dovecot
    smtpd_sasl_path = private/auth
    smtpd_sasl_local_domain =
    smtpd_sasl_security_options = noanonymous
    broken_sasl_auth_clients = yes
    smtpd_sasl_auth_enable = yes
    smtpd_recipient_restrictions = permit_sasl_authenticated,permit_mynetworks,reject_unauth_destination
    smtp_tls_security_level = may
    smtpd_tls_security_level = may
    smtp_tls_note_starttls_offer = yes
    smtpd_tls_loglevel = 1
    smtpd_tls_received_header = yes

Yukarıda mail kutusu formatımızı değiştirdik. Bunu yaptığımızda /home/username/Maildir dizini oluşturuldu. SMTP'ye SASL ile doğrulamayla bağlanmayı belirttik (SASL (saslauthd) satırları). tls komutları ile tls parametrelerimizi belirttik. Şimdi TLS şifrelemesi için dijital bir sertifika oluşturacağız. Aşağıdaki komutlar bunu yapacak, server.key adını değiştirebilirsiniz.

    touch smtpd.key
    chmod 600 smtpd.key
    openssl genrsa 1024 > smtpd.key
    openssl req -new -key smtpd.key -x509 -days 3650 -out smtpd.crt # has prompts
    openssl req -new -x509 -extensions v3_ca -keyout cakey.pem -out cacert.pem -days 3650 # has prompts
    sudo mv smtpd.key /etc/ssl/private/
    sudo mv smtpd.crt /etc/ssl/certs/
    sudo mv cakey.pem /etc/ssl/private/
    sudo mv cacert.pem /etc/ssl/certs/


Dosyamızı oluşturdaktan sonra postfix'e tls için bu sertifikayı kullanmasını belirtmemiz lazım. `postconf` komutu ile yarattığımız sertifikayı kullandırabiliriz. (server.key ismini kendi verdiğiniz isimle değiştirmeyi unutmayınız)

    sudo postconf -e 'smtpd_tls_key_file = /etc/ssl/private/server.key'
    sudo postconf -e 'smtpd_tls_cert_file = /etc/ssl/certs/server.crt'


Şimdi  `/etc/postfix/master.cf` dosyasını açarak aşağıdaki parametrelerin başındaki `#` işaretini kaldırarak, bu parametreleri aktif hale getirmeliyiz. (# ile belirtilen satırlar etkin değiller)

    submission inet n       -       -       -       -       smtpd
    -o syslog_name=postfix/submission
    -o smtpd_tls_security_level=encrypt
    -o smtpd_sasl_auth_enable=yes
    -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
    -o milter_macro_daemon_name=ORIGINATING
    smtps     inet  n       -       n       -       -       smtpd
    -o syslog_name=postfix/smtps
    -o smtpd_tls_wrappermode=yes
    -o smtpd_sasl_auth_enable=yes
    -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
    -o milter_macro_daemon_name=ORIGINATING

**Dovecot**
Aşağıdaki komut ile dovecot SASL'i yükleyelim (`mail-stack-delivery` ile yükleme yaptıysanız bu satıra gerek olmayabilir ama komutu çalıştırmaktan zarar gelmez, yüklenmiş ise zaten yükle uyarısı verilecektir)
SASL "Simple Authentication and Security Layer"'in kısaltması. Yani Basit Doğrulama ve Güvenlik Katmanı. RFC 4422 gereksinimlerine göre SASL-uyumlu olunabilmesi için gereki doğrulama mekanizma ve protokollerini içeriyor.

    sudo apt-get install dovecot-common    

Yükleme sırasında Evet, ve kendi domain adınızı kullanarak mail.domain.com diyebilirsiniz.

`/etc/dovecot/conf.d/10-master.conf` adlı dosyaya aşağıdaki değişiklikleri eklemelisiniz (# Postfix smtp-auth satırını bulunuz):

    # Postfix smtp-auth
    unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
    }

`/etc/dovecot/conf.d/10-auth.conf` dosyasında `auth_mechanisms = plain` satırını bulup `auth_mechanisms = plain login` ile değiştirin. Bu işlemleri yaptıktan sonra postfix dovecotu restart etmelisiniz.

    sudo service postfix restart
    sudo service dovecot restart
