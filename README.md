[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1niUih_B)
| Name | NRP | Kelas |
| --- | --- | ----------|
| Lucky Himawan Prasetya | 5025241147 | C |



## Put your topology config image here!

![WhatsApp Image 2025-10-01 at 11 44 54_e75a408a](https://github.com/user-attachments/assets/5476d393-a450-4239-8358-7478cf922b3e)

## Put your GNS3 Project file here!

[`GNS 3 PROJECT`](https://drive.google.com/drive/folders/1g7nM4Mn6UuTz2l7LN0i_g2VrtbiWDM4t?usp=sharing)

<br>

## Soal 1

> Dokumentasikan hasil pengelompokan subnet yang telah dibuat.

> _Document the results of the subnet grouping that has been created._

**Answer:**

- Screenshot

  Subnet 1
  
  <img width="640" height="273" alt="image" src="https://github.com/user-attachments/assets/96a12150-dc33-4caf-b614-83f8e574a11c" />

  Subnet 2
  
  <img width="607" height="191" alt="image" src="https://github.com/user-attachments/assets/f6a91996-caf5-43de-88aa-af47fede6856" />

  Subnet 3
  
  <img width="519" height="787" alt="image" src="https://github.com/user-attachments/assets/b405803a-79e1-49f7-969f-3420ee516862" />

  Subnet 4
  
  <img width="464" height="696" alt="image" src="https://github.com/user-attachments/assets/6ebd0e8a-0920-4785-b08e-2e15f79dceac" />

  Subnet 5
  
  <img width="630" height="491" alt="image" src="https://github.com/user-attachments/assets/6cb7eaef-a4be-4a4b-9438-ce08e3a799a8" />

  Subnet 6
  
  <img width="685" height="421" alt="image" src="https://github.com/user-attachments/assets/b7be8ef4-8a68-4d27-a1a1-43a6e02111a4" />

  Subnet 7
  
  <img width="452" height="469" alt="image" src="https://github.com/user-attachments/assets/2dcdf5af-843f-4f59-a106-29ccfaf9732b" />

- Explanation

  Subnet 1: Ironman (10.214.1.1), BlackPanther (10.214.1.2)
  
  Subnet 2: Ironman (10.214.2.1), BlackWidow (10.214.2.2)
  
  Subnet 3: BlackPanther (10.214.3.1), CaptainAmerica (10.214.3.2), Falcon (10.214.3.x)
  
  Subnet 4: BlackPanther (10.214.4.1), WinterSoldier (10.214.4.2), Hawkeye (10.214.4.x)
  
  Subnet 5: BlackWidow (10.214.5.1), Thor (10.214.5.x), ScarletWitch (10.214.5.x)
  
  Subnet 6: BlackWidow (10.214.6.1), Vision (10.214.6.2), Hulk (10.214.6.x)
  
  Subnet 7: Vision (10.214.7.1), SpiderMan (10.214.7.x), DoctorStrange (10.214.7.x)

<br>

## Soal 2

> Lakukan konfigurasi routing agar setiap node dapat saling berkomunikasi. Pastikan setiap router dapat mengirimkan paket ke jaringan lain melalui tabel routing yang sesuai. Sertakan bukti bahwa Falcon bisa melakukan ping ke SpiderMan, DoctorStrange, dan ScarletWitch.

> _Configure routing so that each node can communicate with each other. Ensure each router can forward packets to other networks through the appropriate routing table. Include proof that Falcon can ping SpiderMan, Doctor Strange, and ScarletWitch._

**Answer:**

- Konfigurasi

  Ironman

  ```
   auto eth0
   iface eth0 inet dhcp  
     up echo nameserver 192.168.122.1
     up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.214.0.0/16
     up echo net.ipv4.ip_forward=1 >> etc/sysctl.conf

   auto eth1
   iface eth1 inet static
     address 10.214.1.1
     netmask 255.255.255.0

   auto eth2
   iface eth2 inet static
     address 10.214.2.1
     netmask 255.255.255.0
     up ip route add 10.214.3.0/24 via 10.214.1.2
     up ip route add 10.214.4.0/24 via 10.214.1.2
     up ip route add 10.214.5.0/24 via 10.214.2.2
     up ip route add 10.214.6.0/24 via 10.214.2.2
     up ip route add 10.214.7.0/24 via 10.214.2.2 
  ```

  BlackPanther

  ```
   auto eth0
   iface eth0 inet static
     address 10.214.1.2
     netmask 255.255.255.0
     up echo nameserver 192.168.122.1 > /etc/resolv.conf
     up ip route add default via 10.214.1.1
     up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.214.0.0/16

   auto eth1
   iface eth1 inet static
     address 10.214.3.1
     netmask 255.255.255.0
     gateway 10.214.1.1

   auto eth2
   iface eth2 inet static
     address 10.214.4.1
     netmask 255.255.255.0
     gateway 10.214.1.1
  ```

  BlackWidow

  ```
  auto eth0
  iface eth0 inet static
     address 10.214.2.2
     netmask 255.255.255.0
     up echo nameserver 192.168.122.1 > /etc/resolv.conf
     up ip route add default via 10.214.2.1
     up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.214.0.0/16

  auto eth1
  iface eth1 inet static
     address 10.214.6.1
     netmask 255.255.255.0
     gateway 10.214.2.1

  auto eth2
  iface eth2 inet static
     address 10.214.5.1
     netmask 255.255.255.0
     gateway 10.214.2.1
     up ip route add 10.214.7.0/24 via 10.214.6.2
  ```

  Vision

  ```
  auto eth0
  iface eth0 inet static
     address 10.214.6.2
     netmask 255.255.255.0
     gateway 10.214.6.1
     up echo nameserver 192.168.122.1 > /etc/resolv.conf
     up iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE -s 10.214.0.0/16
     up ip route add default via 10.214.6.1

  auto eth1
  iface eth1 inet static
     address 10.214.7.1
     netmask 255.255.255.0
  ```

- Screenshot

  Falcon --> Spiderman
  
  <img width="728" height="246" alt="Screenshot 2025-10-02 165531" src="https://github.com/user-attachments/assets/f8761352-f1ba-464a-b042-f6c935fca642" />

  SpiderMan --> Falcon
  
  <img width="711" height="279" alt="Screenshot 2025-10-02 170340" src="https://github.com/user-attachments/assets/8b3bbded-742c-44a4-aeb5-f54441da593a" />

  Falcon --> DoctorStrange
  
  <img width="718" height="247" alt="Screenshot 2025-10-02 165633" src="https://github.com/user-attachments/assets/d05e5078-3a79-4838-afd0-203ca9e16c10" />

  DoctorStrange --> Falcon
  
  <img width="734" height="283" alt="Screenshot 2025-10-02 170412" src="https://github.com/user-attachments/assets/6872f2c6-7213-4530-8b69-aafa3ea85c3e" />

  Falcon --> ScarletWitch
  
  <img width="708" height="269" alt="Screenshot 2025-10-02 170259" src="https://github.com/user-attachments/assets/d03a9d77-d504-4b3e-9804-cb8684ee5a38" />

  ScarletWitch --> Falcon

  <img width="700" height="276" alt="Screenshot 2025-10-02 170447" src="https://github.com/user-attachments/assets/994992ab-2cf9-4692-a435-1af576c8f151" />

- Explanation

  - Ironman → Gateway utama & koneksi ke internet.
  - BlackPanther → Menangani subnet 3 & 4.
  - BlackWidow → Menangani subnet 5 & 6, serta menghubungkan ke Vision.
  - Vision → Menangani subnet 7 (ujung jaringan).

<br>

## Soal 3

> Lakukan konfigurasi agar semua node dapat terhubung ke internet. Sertakan hasil uji coba dengan melakukan ping ke google.com dari node Falcon, CaptainAmerica, SpiderMan, dan Thor.

> _Configure all nodes to connect to the internet. Include test results by pinging google.com from the Falcon, CaptainAmerica, SpiderMan, and Thor nodes._

**Answer:**

- Screenshot

  Falcon
  
  <img width="882" height="530" alt="Screenshot 2025-10-02 155350" src="https://github.com/user-attachments/assets/3af6898e-5da2-472c-a12b-f83fce269944" />

  CaptainAmerica

  <img width="881" height="397" alt="Screenshot 2025-10-02 155450" src="https://github.com/user-attachments/assets/3997d5f3-e72c-4646-8158-c5cf5661f7f9" />

  SpiderMan
  
  <img width="876" height="510" alt="Screenshot 2025-10-02 164055" src="https://github.com/user-attachments/assets/e2f0edd2-7ffd-4415-8e88-41495332061a" />

  Thor

  <img width="876" height="359" alt="Screenshot 2025-10-02 164213" src="https://github.com/user-attachments/assets/1e4b7d76-b1ea-4fb1-a4f2-f9b610e47034" />

- Explanation

  Client Falcon, CaptainAmerica, SpiderMan, dan Thor berhasil ping ke google.com karena setiap router mengarahkan trafik ke router pusat (IronMan), lalu Router Pusat menyambungkan internet dari NAT, dan dikirim kembali sesuai route statis.

<br>

## Soal 4

> Berikan Falcon alamat IP dalam rentang [Prefix IP].3.20 - [Prefix IP].3.25
> <br> </br>
> Berikan Hawkeye alamat IP dalam rentang [Prefix IP].4.30 - [Prefix IP].4.35
> <br> </br>
> Berikan Hulk alamat IP dalam rentang [Prefix IP].6.50 - [Prefix IP].6.55

<br>

> _Give Falcon an IP address in the range [IP Prefix].3.20 - [IP Prefix].4.35_
> <br> </br>
> _Give Hawkeye an IP address in the range [IP Prefix].4.30 - [IP Prefix].4.35_
> <br> </br>
> _Give Hulk an IP address in the range [IP Prefix].6.50 - [IP Prefix].6.55_

**Answer:**

- Konfigurasi

  ```
  subnet 10.214.3.0 netmask 255.255.255.0 {
      range 10.214.3.20 10.214.3.25;
      option routers 10.214.3.1;
      option broadcast-address 10.214.3.255;
      option domain-name-servers 192.168.122.1;
      default-lease-time 120;
      max-lease-time 6000;
  }

  subnet 10.214.4.0 netmask 255.255.255.0 {
      range 10.214.4.30 10.214.4.35;
      option routers 10.214.4.1;
      option broadcast-address 10.214.4.255;
      option domain-name-servers 192.168.122.1;
      default-lease-time 300;
      max-lease-time 7200;
  }

  subnet 10.214.6.0 netmask 255.255.255.0 {
      range 10.214.6.50 10.214.6.55;
      option routers 10.214.6.1;
      option broadcast-address 10.214.6.255;
      option domain-name-servers 192.168.122.1;
      default-lease-time 300;
      max-lease-time 7200;
  }
  ```

- Screenshot

  Falcon

  <img width="768" height="180" alt="image" src="https://github.com/user-attachments/assets/b40da37a-7941-4daf-819d-6799387f564b" />

  HaweEye

  <img width="783" height="171" alt="image" src="https://github.com/user-attachments/assets/ff77d4ab-96da-42fd-a8c1-00bca784f751" />

  Hulk

  <img width="775" height="150" alt="image" src="https://github.com/user-attachments/assets/aa0b8f28-7c10-41ac-9339-e4bf86f31bcf" />

- Explanation

  - subnet → mendefinisikan network yang akan dilayani DHCP.
  - range → pool IP yang dibagikan ke client.
  - option routers → gateway default untuk keluar dari subnet.
  - option broadcast-address → alamat broadcast subnet.
  - option domain-name-servers → server DNS untuk resolve domain.
  - default-lease-time & max-lease-time → mengatur lama waktu peminjaman IP oleh client.

<br>

## Soal 5

> Berikan ScarletWitch dan Thor alamat IP dalam rentang [Prefix IP].5.40 - [Prefix IP].5.45 dan [Prefix IP].5.100 - [Prefix IP].5.105

> _Give ScarletWitch and Thor IP addresses in the range [IP Prefix].5.40 - [IP Prefix].5.45 and [IP Prefix].5.100 - [IP Prefix].5.105_

**Answer:**

- Konfigurasi

  ```
  class "thor-class" {
    match if hardware = 02:42:45:cf:70:00;
  }

  subnet 10.214.5.0 netmask 255.255.255.0 {
    option routers 10.214.5.1;
    option broadcast-address 10.214.5.255;
    option domain-name-servers 192.168.122.1;
    default-lease-time 120;
    max-lease-time 6000;

    pool {
        range 10.214.5.40 10.214.5.45;
    }

    pool {
        range 10.214.5.100 10.214.5.105;
        allow members of "thor-class";
    }
  }
  ```
  
- Screenshot

  Thor

  <img width="776" height="149" alt="image" src="https://github.com/user-attachments/assets/565960ac-2c89-4028-8c84-cea60a6bc6dc" />

  ScarletWitch
  
  <img width="769" height="144" alt="image" src="https://github.com/user-attachments/assets/28722c53-fdb9-4ae4-a5d1-6b881f35b8b8" />

- Explanation

  - Client biasa → dapat IP dari 10.214.5.40–45.
  - Client dengan MAC 02:42:45:cf:70:00 (Thor) → dapat IP dari 10.214.5.100–105.

<br>

## Soal 6

> Berikan SpiderMan dan DoctorStrange alamat IP dalam rentang [Prefix IP].7.60 - [Prefix IP].7.65 dan [Prefix IP].7.110 - [Prefix IP].7.115

> _Give SpiderMan and DoctorStrange IP addresses in the ranges [IP Prefix].7.60 - [IP Prefix].7.65 and [IP Prefix].7.110 - [IP Prefix].7.115_

**Answer:**

- Konfigurasi

  ```
  class "doctor-class" {
    match if hardware = 02:42:c1:56:cb:00;
  }

  subnet 10.214.7.0 netmask 255.255.255.0 {
    option routers 10.214.7.1;
    option broadcast-address 10.214.7.255;
    option domain-name-servers 192.168.122.1;
    default-lease-time 600;
    max-lease-time 7200;

    pool {
        range 10.214.7.60 10.214.7.65;
    }

    pool {
        range 10.214.7.110 10.214.7.115;
        allow members of "doctor-class";
    }
  }
  ```

- Screenshot

  SpiderMan
  
  <img width="786" height="152" alt="image" src="https://github.com/user-attachments/assets/7b425f4a-0343-4bdb-9325-77a3bdca5c63" />

  DoctorStrange

  <img width="783" height="172" alt="image" src="https://github.com/user-attachments/assets/de5171a9-512f-44ac-b4f3-d2a120d84859" />

- Explanation

  - Client biasa → dapat IP dari 10.214.5.60–65.
  - Client dengan MAC 02:42:c1:56:cb:00 → dapat IP dari 10.214.5.110–115.

<br>

## Soal 7

> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 2 selama 5 menit (Default), dan untuk client melalui Switch 5 selama 10 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 2 jam.
> <br> </br>
> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 1 dan Switch 3 selama 2 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 100 menit.

<br>

> _Set the IP address lease period on the DHCP server for clients connected through Switch 2 to 5 minutes (default), and for clients connected through Switch 5 to 10 minutes (default). Also, set the maximum lease period to 2 hours._
> <br> </br>
> _Set the IP address lease time on the DHCP server for clients connected via Switch 1 and Switch 3 to 2 minutes (default). Also set the maximum lease time limit to 100 minutes._

**Answer:**

- Screenshot

  Falcon

  <img width="926" height="158" alt="image" src="https://github.com/user-attachments/assets/06e6b74c-79fd-4e41-bcf7-0dba78355186" />

  HawkEye
  
  <img width="918" height="165" alt="image" src="https://github.com/user-attachments/assets/ebe44a20-1462-48d5-b63c-1486dadd3181" />

  SpiderMan
  
  <img width="916" height="144" alt="image" src="https://github.com/user-attachments/assets/652cb9e7-0793-4142-9e10-135666d5c73c" />

  DoctorStrange

  <img width="936" height="161" alt="image" src="https://github.com/user-attachments/assets/b21e129e-4958-455f-a10f-5e71b596b9f8" />

  Hulk

  <img width="922" height="169" alt="image" src="https://github.com/user-attachments/assets/206fad51-8cd9-43a5-8f7a-350765cd3d07" />

  Thor

  <img width="913" height="157" alt="image" src="https://github.com/user-attachments/assets/bc3e3c64-839f-4be0-b401-df1218f33533" />

  ScarletWitch

  <img width="949" height="202" alt="image" src="https://github.com/user-attachments/assets/0ab39b63-cfdc-4422-8d47-8780804c0d8a" />

- Explanation

  Client berhasil tersambung ke server dengan lease time yang terplot ke masing-masing switch

<br>

## Soal 8

> Ubah konfigurasi DHCP Server agar Hawkeye, Thor, dan SpiderMan mendapatkan IP statis dengan [Prefix IP].x.5, namun masih menggunakan DHCP.

> _Change the DHCP Server configuration so that Hawkeye, Thor, and SpiderMan get static IPs with [Prefix IP].x.5, but still use DHCP._

**Answer:**

- Konfigurasi

  ```
  subnet 10.214.4.0 netmask 255.255.255.0 {
    range 10.214.4.5 10.214.4.5;
    option routers 10.214.4.1;
    option broadcast-address 10.214.4.255;
    option domain-name-servers 192.168.122.1;
    default-lease-time 300;
    max-lease-time 7200;
  }

  subnet 10.214.5.0 netmask 255.255.255.0 {
    range 10.214.5.40 10.214.5.45;
    option routers 10.214.5.1;
    option broadcast-address 10.214.5.255;
    option domain-name-servers 192.168.122.1;
    default-lease-time 120;
    max-lease-time 6000;

    host Thor {
        hardware ethernet 02:42:45:cf:70:00;
        fixed-address 10.214.5.5;
    }
  }

  subnet 10.214.7.0 netmask 255.255.255.0 {
    range 10.214.7.60 10.214.7.65;
    option routers 10.214.7.1;
    option broadcast-address 10.214.7.255;
    option domain-name-servers 192.168.122.1;
    default-lease-time 600;
    max-lease-time 7200;

    host SpiderMan {
        hardware ethernet 02:42:cb:66:4b:00;
        fixed-address 10.214.7.5;
    }
  }
  ```

- Screenshot

  Hawkeye
  
  <img width="932" height="165" alt="image" src="https://github.com/user-attachments/assets/4570fbd0-7867-4296-a9cc-e71c6f702596" />

  Thor

  <img width="902" height="159" alt="image" src="https://github.com/user-attachments/assets/dffd47b3-12a1-43d8-90b5-177dd9e35ebe" />

  SpiderMan

  <img width="916" height="158" alt="image" src="https://github.com/user-attachments/assets/24b8b55d-3db4-4114-a2bd-0b3331acc257" />

- Explanation

  - Subnet 10.214.4.0/24 → hanya 1 IP bisa dipakai.
  - Subnet 10.214.5.0/24 → ada pool untuk client biasa, Thor dapat IP fixed.
  - Subnet 10.214.7.0/24 → ada pool untuk client umum, SpiderMan dapat IP fixed

<br>

## Soal 9

> Buatlah konfigurasi DHCP Failover dengan WinterSoldier sebagai DHCP server backup untuk CaptainAmerica.

> _Create a DHCP Failover configuration with WinterSoldier as the backup DHCP server for CaptainAmerica._

**Answer:**

- Screenshot

  <img width="842" height="472" alt="image" src="https://github.com/user-attachments/assets/0138d542-1811-4db8-a324-62fefc186944" />

  
- Explanation

  Server CaptainAmerica telah dimatikan dan IP dari SpiderMan berhasil diambil dari WinterSoldier

<br>

## Soal 10

> Buatlah konfigurasi agar CaptainAmerica dan WinterSoldier berjalan dengan mode Load Balancing.

> _Create a configuration so that CaptainAmerica and WinterSoldier run in Load Balancing mode._

**Answer:**

- Screenshot

  <img width="799" height="148" alt="image" src="https://github.com/user-attachments/assets/bfff190a-2cce-4e1d-b5b2-dfb1dba4b108" />

  <img width="772" height="162" alt="image" src="https://github.com/user-attachments/assets/187b598e-7c20-4572-b4ca-70a8ea009ad5" />

  <img width="778" height="148" alt="image" src="https://github.com/user-attachments/assets/2b051f7e-4e62-42a6-8bbe-e41ad0fe3a53" />

  <img width="799" height="162" alt="image" src="https://github.com/user-attachments/assets/f4667d96-9449-4e67-af44-3df568c973a2" />

  <img width="805" height="160" alt="image" src="https://github.com/user-attachments/assets/f67d57d5-7038-4b6c-bf17-e26d73d97dfa" />

  <img width="780" height="154" alt="image" src="https://github.com/user-attachments/assets/0caf6aad-8afc-4dc8-a28c-a0b6804a18e0" />

  <img width="818" height="156" alt="image" src="https://github.com/user-attachments/assets/bb93f73e-58be-4a01-86d6-9a219f065653" />

- Explanation

  Client tersambung dengan server WinterSoldier semua

<br>
  
## Problems

## Revisions (if any)
