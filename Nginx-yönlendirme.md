Nginx'i yüklemek için aşağıdaki komut yeterli:

    sudo apt-get install nginx

Nginx için tanımlanan config dosyalarına göre gelen istekleri yönlendirme yapılabilir. Config'lerde `server_name` olarak belirtilen url ile gelindiğinde `proxy_pass` alanında yazan ip’ye yönlendirme yapar. Örnek dosyalar aşağıda bulunuyor.

`/etc/nginx/sites-available` dizini altında dosya yaratılmalı. Bu dosya `/etc/nginx/sites-enabled` dizininde link edildiği zaman nginx tarafından uygulanmaya başlar. 
    
    ln -s /etc/nginx/sites-available/abc.conf /etc/nginx/sites-enabled/abc.conf
    veya sites-enabled dizinine gidip kısaca şu komutla
    ln -s ../sites-available/abc.conf .

    #config dosyalarında yapılan değişikliklerin uygulanabilmesi için nginx restart edilmeli
    sudo service nginx restart

Nginx'de alınan hatalar `/var/log/nginx/error.log` dosyasına yazılıyor. İstek logları ise aynı dizinde '/var/log/nginx/access.log` dosyasına loglanıyor. Bu dosyalar sonlarına 1, 2 diye numaralar konularak arşivleniyor.

**Örnek configurasyon dosyası**
     
    #80 portuna panel.abc.com panel2.abc.com.tr isimlerinden birisiyle gelen istekleri http://192.168.122.103'e yönlendir
    server{
        listen 80;
        gzip_types *;
        server_name panel.abc.com panel2.abc.com.tr;
        location /{
            proxy_pass http://192.168.122.103;
            proxy_read_timeout 300s;
            client_max_body_size 512m;
            include /etc/nginx/proxy_params;
        }
    }


##Sabit dosya sunma
Aşağıdaki confige göre nginx 80 portuna gelen isteklere cevap verirken ana dizin olarak `root`’da yazan dizini kullanır. Bu sayede buraya gelen `/deneme.html` isteği root dizininde bulunan `deneme.html`’i döner. Aşağıdaki confige göre `/api` diye gelen istekleri `http://localhost:1921`’e yönlendirir. `localhost` yazmak yerine adresi yazmak daha doğru.

    
    server {
	listen 80;
        
        #sunucuya gelen ve aşağıdaki kurallara uymayan istekler /home/ubuntu/abc/tmp dizininde bulunan dosyaları sunacaktır
	root /home/ubuntu/abc/tmp;
	index index.html index.htm;

	server_name abc.com

        #abc.com/api diye gelen istekler buraya düşecek
	location /api {
              proxy_pass http://localhost:1921;
              proxy_read_timeout 300s;
              client_max_body_size 512m;
              include /etc/nginx/proxy_params;
	}

        #abc.com/images diye gelen istekler buraya düşecek, aynı yere gitmesine rağmen yan yana yazılamıyor, tek tek tanım yapmak gerekiyor her farklı path için
        location /images {
              proxy_pass http://localhost:1921;
              proxy_read_timeout 300s;
              client_max_body_size 512m;
              include /etc/nginx/proxy_params;
        }

	location /reports {
              proxy_pass http://localhost:1921;
              proxy_read_timeout 300s;
              client_max_body_size 512m;
              include /etc/nginx/proxy_params;
        }

    }
    