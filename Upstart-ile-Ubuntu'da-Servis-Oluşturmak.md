Node uygulamalarını sunucuda çalıştırırken uygulama bir hata aldığında veya sunucu kapatılıp açıldığında uygulamanın tekrar çalışmasını isteyebilirsiniz. Bunu yapabilmek için **Ubuntu**'da [Upstart](http://upstart.ubuntu.com/index.html) servisini kullanabiliriz.

Upstart sistem ayağa kalkarken çalışması veya sistem kapanırken kapatılması istenen servis ve iş tanımları yapabildiğimiz olay bazlı bir servis.

Upstart servisleri `/etc/init/` dizini altında listeleniyor. Yeni bir servis tanımı yapmak için buraya `servis-adi.conf` formatında bir dosya eklenmeli. Dosya `.conf` uzantılı olmalıdır ve dosya adı servisinizin de adıdır. Dosyada kullanılan bazı anahtar kelimeler aracılığıyla servisimizin ne zaman çalışacağını, çalışmadan önce veya çalıştıktan sonra ne yapabileceğimizi belirtebiliriz. Her dosyada ya `exec` ya da `script` bölümü olmak zorundadır. Bu anahtar kelimeler ile işin hangi uygulamayı çalıştıracağını belirtmiş oluruz. `exec` dosya sisteminde bulunan uygulamanın dizini belirtip, bu uygulamaya parametre vermemizi sağlar. Örnek olarak node için aşağıdaki komutu kullanabiliriz.

    exec /user/bin/node

`script`'i kullanarak `shell-script`i çalıştırabiliriz.

`pre-start script` ve `post-start script` bölümlerini kullanarak servis ayağa kalkmadan önce veya kapandıktan sonra yapılması gereken işleri tanımlayabilirsiniz.

`start on` bölümünü kullanarak servisimiz hangi olaylar karşısında çalışması gerektiğini belirtebiliriz. `startup` olayı `Upstart` tarafından dinlenen bir olay ve bunu kullanarak sistem ayağa kalktığı anda (dosya sistemi ve network daha hazır değildir) çalışmasını istediğimiz bir servis varsa bunu çalıştırabiliriz.

Aşağıda `node-uygulamam` adlı bir servis tanımı yapacağım. Bu tanımı `node-uygulamam.conf` adında bir dosyaya kaydedip `/etc/init/` dizinine koyduğumuz zaman, sunucumuzda `node-uygulamam` adlı bir servis oluşturmuş oluruz.

    description "node uygulamam"
    author      "yazar adı"

    start on filesystem and started networking #dosya sistemi ve network hazır olduğunda ayağa kalkacak
    stop on shutdown #sistem kapanırken kapatılacak

    # Automatically Respawn:
    respawn #uygulama bir şekilde kapanırsa tekrar çalıştırmak için konuluyor
    respawn limit 20 5 # 5 saniye için uygulamayı en fazla 20 kere çalıştıracak, bundan fazla hata alıyorsa çalıştırmayı denemeyecek.

    pre-start script
       # logları atacağımız dizin yaratılmış olmalı
       mkdir -p /var/log/node-uygulamam
    end script

    #deneme kullanıcısı ile /home/deneme/node-uygulamam/server.js dosyasını çalıştırıyor ve uygulamanın çıktısını /var/log/node-uygulamam/ dizininde çalışma saatine göre dosyalara atıyor.
    script
        exec sudo -u deneme NODE_ENV=dev /usr/bin/node /home/deneme/node-uygulamam/server.js >> /var/log/node-uygulamam/$(date +%Y%m%d_%H%M%S).log 2>&1
    end script

    #uygulama çalıştıktan sonra belirtilen mail adresine mail atıyor, mail adresleri arasında boşluk bırarak birden fazla mail adresine mail atabilirsiniz
    post-start script
        echo "node-uygulamam servisi `date +"%F %T.%N"` tarihinde yeniden başladı"| mutt -s 'Node Uygulamam Çalışmaya Başladı' --       mailadresim1@abc.com mailadresim2@abc.com
    end script

Yukarıdaki dosyayı incelersek, 

* `description` ve `author` bölümleri uygulama hakkında tanım için kullanılıyor, bilgi amaçlı kullanan bölümlerdir, servisinizi tanıtmak için kullanabilirsiniz
* `start on` komutu ile servisin hangi olay karşısında başlatılacağını belirtmiş olduk, bu örnek dosya dizini ve network hazır olduğunda servis ayağa kalkacak.
* `stop on` komutu ile hangi olay durumunda servisin kapatılacağını belirttik. Burada sunucu kapanırken uygulamamız kapatılacaktır.
* `respawn` özel bir komut ve servis olarak çalıştırdığımız uygulamamız bir şekilde kapanırsa tekrar çalışmasını sağlamak için kullanılıyor. `limit 20 5` komutu ile, tekrar çalıştırma işlemini 5 saniye içinde en fazla 20 kez yapmasını belirtmiş oluyoruz.
* `pre-start script` komutu ile servis ayağa kalkmadan önce yapmak istediğimiz işleri belirtiyoruz. Mesela burada servisimizin çıktılarını `/var/log/node-uygulamam` dizinine atmak istiyoruz, eğer bu dizin yaratılmamışsa servisimiz çalışmayacaktır. Bu dizini `pre-start` bölümünde oluşturarak servisimizin sorunsuz çalışacağından emin olabiliriz.
* `script` komutu dosyada bulunması zorunlu olan komutumuz. Burada `exec sudo -u deneme NODE_ENV=dev /usr/bin/node /home/deneme/node-uygulamam/server.js >> /var/log/node-uygulamam/$(date +%Y%m%d_%H%M%S).log 2>&1`
komutu ile `deneme` adlı bir kullanıcıyla `server.js` uygulamamızı çalıştırıyoruz. `NODE_ENV` ile node'un kullandığı environment variables'ını belirtebiliriz. Buna göre uygulamamızda konfigürasyon yapabiliriz. `server.js` uygulamasının çıktısını da yukarıda belirttiğimiz dizinde dosyalara atıyoruz. Servisimiz her çalıştığında çalışma saatini dosya adı olarak kullanıyoruz.
* `post-start script` komutu ile de uygulamamız beklenmedik bir şekilde kapandığında, belirttiğimiz mail adreslerine bu durumu belirten bir mail atmasını sağlıyoruz.

Servisimizi tanımladıktan sonra `sudo service node-uygulamam start` komutu ile servisimizi çalıştırabiliriz. `start` komutu yerine `stop` kullanarak servisimizi kapatabilir, `restart` ile servisimizi yeniden başlatabilir ve `status` ile servis durumumuzu görebiliriz.