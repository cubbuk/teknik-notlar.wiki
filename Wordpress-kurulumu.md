Wordpress'i Nginx ile kurmayı güzel bir şekilde anlatan bir makaleden yararlanacağız. [Makale](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-nginx-on-ubuntu-14-04)

Wordpress'i Ubuntu'da kullanabilmemiz için, MySQL, Nginx ve PHP sunucusuna ihtiyacımız var.


***

#MySQL kurulumu

MySQL'in son versiyonunu [MySQL APT Reposunu](http://dev.mysql.com/doc/refman/5.7/en/linux-installation-apt-repo.html) kullanarak yükleyebiliriz.

Aşağıdaki komut ile paketi indirelim:

    wget http://dev.mysql.com/get/mysql-apt-config_0.3.5-1ubuntu14.04_all.deb

`dpkg` komutu ile paketi yükleyelim:

    sudo dpkg -i mysql-apt-config_0.3.5-1ubuntu14.04_all.deb

Paketleri güncelleyelim:

    sudo apt-get update

MySQL 5.7'yi yükleyelim:

    sudo apt-get install mysql-server-5.7

Yükleme sırasında hangi sunucuyu yüklemek istediğinizi sorabilir, `Server` seçeneğini seçip, `5.7`'yi seçip, `Apply` seçeneği ile devam edebilirsiniz. Yükleme bittiğinde aşağıdaki komut ile mysql versiyonunu öğrenebilirsiniz:

    mysql --version

Aşağıdaki komutlar ile mysql sunucunuzun durumunu öğrenebilir, sunucuyu durdurabilir ve başlatabilirsiniz.

    sudo /etc/init.d/mysql status
    sudo /etc/init.d/mysql stop
    sudo /etc/init.d/mysql start
    sudo /etc/init.d/mysql restart

    #bu komut da çalışabilir
    sudo service mysql status
    sudo service mysql stop
    sudo service mysql start
    sudo service mysql restart
  
***

#WordPress Veritabanı
Wordpress ile çalışabilmek için, bir veritabanına ihtiyacımız var. Bunun için MySQL'de veritabanına erişim için bir kullanıcı oluşturup ayrı bir veritabanı yaratacağız. Aşağıdaki komut ile veritabanına bağlanacağız, şifrenizi girmeniz gerekecek:

    mysql -u root -p

Bağlandıktan sonra wordpress için ayrı bir veritabanı oluşturacağız.

    CREATE DATABASE wordpress;

Kullanıcı oluşturmak için de:

    CREATE USER wordpressuser@localhost IDENTIFIED BY 'password';

Oluşturduğmuz veritabanının haklarını bu kullanıcıya atamak için:

    GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost;

Aşağıdaki komut ile mevcut mysql seansının durumdan haberdar olmasını sağlıyoruz:

    FLUSH PRIVILEGES;

***
#Wordpress kurulumu

Wordpress sitesinden wordpress'in en güncel versiyonunu home dizinimize indireceğiz:

    cd ~
    wget http://wordpress.org/latest.tar.gz
   
Yüklemeden sonra, tar dosyasını açmak için:

     tar xzvf latest.tar.gz

`wordpress` isimli bir dizin oluşmuş olmalı. Şimdi SSH kullanarak resim yükleme ve güncelleme özelliklerini wordpresse eklemek için bazı paketler yükleyeceğiz:

    sudo apt-get update
    sudo apt-get install php5-gd libssh2-php

These two packages allow you to work with images and install/update plugins and components using SSH respectively.

Şimdi yeni yüklediğimiz `wordpress` dizinine girip, konfigürasyona başlayacağız. Örnek bir config dosyası olarak `wp-config-sample.php` dosyası var, kullanacağımız çoğu özellik bunda olduğu için, bu dosyayı kopyalayarak başlayabiliriz:

    cp wp-config-sample.php wp-config.php

Bu dosyada değiştirmemiz gereken sadece yeni yarattığımız veritabanı bilgileri olacak: `DB_NAME` `DB_USER` ve `DB_PASSWORD` alanlarını güncellememiz gerekiyor:

    nano wp-config.php

    . . .
    // ** MySQL settings - You can get this info from your web host ** //
    /** The name of the database for WordPress */
    define('DB_NAME', 'wordpress');

    /** MySQL database username */
    define('DB_USER', 'wordpressuser');

    /** MySQL database password */
    define('DB_PASSWORD', 'password');
    . . .


Şimdi wordpress dizinini Nginx'in döküman root'u olan `/usr/share/nginx/html/` dizinine taşıyabilirsiniz. Veya dizini değiştirmeyip nginx'e konfigürasyon ile buraya ulaşmasını sağlatabiliriz. Biz döküman root'u olarak `/var/www/html` dizinine aktaracağız. Bu dizini yaratmak için:

     sudo mkdir -p /var/www/html

Şimdi `rsync` komutu ile `wordpress` dizinimizdeki dosyaları buraya aktaralım, bu komut dizinlerin içine girerek bütün dosyaları varış dizinine aktaracaktır:

    sudo rsync -avP ~/wordpress/ /var/www/html/

Yarattığımız dizinlerin kullanıcı ve grup sahipliği sunucuya bağlandığımız kullanıcıya verildi. Bunda bir sakınca yok ancak web sunucumuzun bazı dizin ve dosyalara güncelleme yapabilmesi için bu izinleri değiştirmemiz gerekecek. Web sunucumuzun çalıştığı gruba bazı haklar vererek sistemimizde güvenlik açığı yaratmadan, bazı dizinlerin güncellenmesine izin vermiş olacağız. `ngnix` `www-data` grubu altında çalışıyor, kullanıcı olarak da kendi kullanıcı adınızı kullanabilirsiniz, burada `demo` isimli bir kullanıcıyla bu işlemi yapıyormuşuz gibi komutu çalıştıracağız:

    sudo chown -R demo:www-data /var/www/html/*

Kullanıcıların yükleyeceği dosyalar için bir dizin yaratmalıyız:

    mkdir wp-content/uploads

Bu dizinin de grup sahipliğini `www-data` yapmalıyız:

    sudo chown -R :www-data /var/www/html/wp-content/uploads


***

#Nginx Blok Konfigürasyonu

Nginx için default konfigürasyon dosyasını kopyalarak başlayalım:

    sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/wordpress

yeni konfigürasyon dosyasını aşağıdaki şekle getirelim:

    server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        root /var/www/html;
        index index.php index.html index.htm;

        server_name your_domain.com;

        location / {
                # try_files $uri $uri/ =404;
                try_files $uri $uri/ /index.php?q=$uri&$args;
        }

        error_page 404 /404.html;

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
                root /usr/share/nginx/html;
        }

        location ~ \.php$ {
                try_files $uri =404;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                include fastcgi_params;
        }
    }

Yaptığımız değişiklikler kısaca:
* `root` directiveinin gösterdiği dizini `/var/www/html` yaptık
* `index` parametresinin ilk olarak `index.php` dosyasına bakmasını sağladık
* `server_name` directiveini kendi sunucu alan adımıza veya IP adresimize çevirdik.
* `try_files` bölümünde `/` bloğuna gelen uymayan istekleri PHP'ye göndermesini sağladık

Bu değişikliklerimizin nginx tarafından gözükebilmesi için bu dosyayı `sites-enabled` dizinine `link` etmemiz gerekiyor:

     sudo ln -s /etc/nginx/sites-available/wordpress /etc/nginx/sites-enabled/

Ayrıca `default` configi de iptal etmeliyiz:

    sudo rm /etc/nginx/sites-enabled/default

Şimdi nginx ve php sunucumuzu baştan başlatabiliriz:

    sudo service nginx restart
    sudo service php5-fpm restart (php5-fpm yoksa indirmeniz gerekebilir sudo apt-get install php5 php5-fpm php5-mysqlnd-ms)

***
#Wordpress Erişimi

Artık wordpress erişime hazır, yarattığınız adres üzerinden wordpress'e ulaşabilirsiniz:

    http://your_domain.com