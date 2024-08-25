# What is it
It is a compilation of Docker compose files for starting TON node, API, database, indexer and NGinx. 

# Structure of the project
In this project ton-compose file deploys a TON node on the host network. Other applications are deploying by docker-compose file that will be generated during deploying. 

The scheme of connections between containers: 

<img src="img/img1.png" alt="Structure" title="Structure"/>
-<!diff --git a/README.md b/README.md
dizin 026785e..8223a00 100644
--- a/README.md
+++ b/README.md
@@ -6,24 +6,28 @@ Bu projede ton-compose dosyası ana bilgisayar ağında bir TON düğümü dağıtır. Diğer bir
 
 Konteynerler arası bağlantı şeması:
 
-<img src="img/img1.png" alt="Yapı" title="Yapı"/>
+<img src="img![Ekran_Görüntüsünün_20240825-003525_Samsung Notları](https://github.com/user-attachments/assets/0cec9e76-7e24-4796-b67c-e6732b8bf57b)
+/img1.png" alt="Yapı" title="Yapı"/>
 
 # Başlangıç
 Başlamadan önce ton.env dosyasına bir proje için tüm yapılandırma parametrelerini yazmalı ve geri alma tuşları olmadan biçimlendirmelisiniz. Bundan sonra projeyi oluşturmaya ve dağıtmaya başlayabilirsiniz:
 
-`./başlat.sh`
+`./start.sh[zkmerkle_cex_20231110.tar.gz](https://github.com/user-attachments/files/16738509/zkmerkle_cex_20231110.tar.gz)
+`
 
 Bu ilk olarak TON projesini derleyecek ve farklı kapsayıcılara koyacaktır. TON düğümü ilk olarak başlayacaktır çünkü bağlanmak için genel anahtarlara ihtiyacımız var.
 
 # Bitiş
 Docker konteynerlerini durdurmanız gerekirse şunu yazdırabilirsiniz:
 
-`./stop.sh`
+`./stop.sh'[rezervlerin-kanıtı-1.0.0.tar.gz](https://github.com/user-attachments/files/16738512/rezervlerin-kanıtı-1.0.0.tar.gz)
+`
 
 **_Dikkat_**: Bu, toplanan verilerin bulunduğu tüm birimleri silecektir! Silmenize gerek yoksa, sadece şunu çalıştırın:
 
 ``` vuruş
-docker-compose -f "ton-compose.yaml" aşağı && \
+docker-compose -f "bitcoin yml[79ab698a4485d82c8f9bef2318e5679d46c558f6f3728499046e4761e599f76d_en_usd.pdf](https://github.com/user-attachments/files/16738514/79ab698a4485d82c8f9bef2318e5679d46c558f6f3728499046e4761e599f76d_en_usd.pdf)
+" aşağı && \
 docker-compose -f "docker-compose.yaml" [zkmerkle_cex_20240305.tar.gz](https://github.com/user-attachments/files/16738550/zkmerkle_cex_20240305.tar.gz)

 ```
 

# Starting
Before start you should write in the ton.env file all config params for a project and style it without backspaces. After that you can start building and deploying project:

`./start.sh`

This will firstly build TON project and put it in different containers. The TON node will start first because we need public keys to connect.

# Ending
If you need to stop Docker containers you can simply print:

`./stop.sh`

**_Attention_**: this will delete all volumes with collected data! If you don't need to delete it, just execute:

``` bash
docker-compose -f "ton-compose.yaml" down && \
docker-compose -f "docker-compose.yaml" down
```

# License

See [LICENSE.md](LICENSE.md) for more information.

By contributing to this repository, you agree to license your work under the MIT license unless specified otherwise at the top of the file itself. Any work contributed where you are not the original author must contain its license header with the original author and source.
