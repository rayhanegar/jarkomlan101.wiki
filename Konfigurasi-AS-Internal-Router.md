## Interface dan Alamat IP
Konfigurasi node router dan interface router dilakukan pada script routing-lab.py secara hardcode. Contoh baris program yang bertanggung jawab untuk hal ini terletak pada:

### Menambahkan node router R12
`R12 = self.addNode("R12", cls=LinuxRouter, ip=None, privateDirs=privateDirs, inNamespace=True)`

### Konfigurasi Interface
- `self.addLink(S11,R12, intfName2="eth2")`
- `self.addLink(R12, R14, intfName1="eth0", intfName2="eth0")`
- `self.addLink(R12, R11, intfName1="eth1", intfName2="eth1")`

Konfigurasi alamat IP pada interface dilakukan  pada virtual terminal dengan langkah langkah sebagai berikut: 

1. Masuk ke Router R12  
`./connect.sh R12 vtysh`
2. Lihat interface menggunakan perintah berikut:  
`sh int br`
3. Masuk ke konfigurasi Terminal  
`conf t`
4. Pilih  interface yang ingin diisi alamat IP  
`in <nama-interface>`  
Contoh:  
`in eth0`
5. Isi alamat IP  
`ip add <alamat-ip>`
Contoh: 
`ip add 10.100.1.2/30`

## Konfigurasi OSPF
1. Masuk ke router R12  
`./connect.sh R12 vtysh`
2. Lihat interface yang ingin diiklankan:  
`sh in br`
3. Masuk ke mode konfigurasi  
`conf t`
4. Konfigurasi ospf  
`router ospf`
5. Masuk ke interface yang akan diberi konfigurasi OSPF  
`in <nama-interface>`  
Contoh:  
`in eth0`
6. Konfigurasi OSPF dan areanya  
`ip ospf area <nomor-area>`  
Contoh:  
`ip ospf area 0`
7. Keluar dari konfigurasi  
`end`

## Konfigurasi iBGP
1. Masuk ke router R12  
`./connect.sh R12 vtysh`
2. Masuk ke konfigurasi terminal  
`conf t`
3. Masuk ke mode konfigurasi router BGP area 100  
`router bgp 100`
4. Non-aktifkan policy menerima rute melalui eBGP  
`no bgp ebgp-requires-policy`
5. Tetapkan tetangga BGP  
`neighbor <alamat-ip-loopback> remote-as <nomor-as>  
Contoh:  
`neighbor 10.100.11.1 remote-as 100`

Catatan:  
Tetapkan tetangga BGP tersebut secara full-mesh, sehingga setiap router terhubung pada seluruh router yang ada dalam satu AS.  

6. Konfigurasi interface loopback untuk sesi iBGP  
`neighbor <alamat-ip-loopback> update-source lo`  
Contoh:  
`neighbor 10.100.11.1 update-source lo`
7. Masuk ke Address Family IPv4 Unicast  
`address-family ipv4 unicast`
8. Iklankan jaringan yang dimiliki router ke tetangga BGP  
`neighbor <alamat-ip-loopback> next-hop-self`  
Contoh:  
`neighbor 10.100.11.1 next-hop-self`