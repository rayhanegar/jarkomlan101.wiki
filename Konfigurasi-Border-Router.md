# Interface dan Alamat IP
Konfigurasi node router dan interface router dilakukan pada script routing-lab.py secara hardcode. Contoh baris program yang bertanggung jawab untuk hal ini terletak pada: 

Menambahkan Node router R11
`R11 = self.addNode("R11", cls=LinuxRouter, ip=None, privateDirs=privateDirs, inNamespace=True)`

Konfigurasi Interface
`self.addLink(R12, R11, intfName1="eth1", intfName2="eth1")`
`self.addLink(R13, R11, intfName1="eth0", intfName2="eth0")`
`self.addLink(R11,R31, intfName1="eth2", intfName2="eth2")`

# Konfigurasi alamat IP pada interface dilakukan  pada virtual terminal dengan langkah langkah sebagai berikut: 

## Masuk ke Router R11
`./connect.sh R11 vtysh`
Lihat interface menggunakan perintah berikut:
`sh int br`
Masuk ke konfigurasi Terminal
`conf t`
Pilih  interface yang ingin diisi alamat IP
`in <nama-interface>`
Contoh: 
`in eth0`
Isi alamat IP
`ip add <alamat-ip>`
Contoh: 
`ip add 10.10.30.1/30`

# Konfigurasi OSPF
Konfigurasi OSPF dilakukan pada setiap router. Konfigurasi dapat dibagi menjadi beberapa langkah berikut: 

## Masuk ke router R11
`./connect.sh R11 vtysh`
## Lihat interface yang ingin diiklankan: 
`sh in br`
## Masuk ke mode konfigurasi
`conf t`
## Konfigurasi ospf
`router ospf`
### Masuk ke interface yang akan diberi konfigurasi OSPF
`in <nama-interface>`
Contoh:
`in eth0`
### Konfigurasi OSPF dan areanya
`ip ospf area <nomor-area>`
Contoh:
`ip ospf area 0`
### Keluar dari konfigurasi
`end`

# Konfigurasi BGP
Konfigurasi BGP pada border router dibagi menjadi dua jenis, yaitu konfigurasi IBGP dan EBGP. iBGP difungsikan untuk routing intra AS, sedangkan eBGP difungsikan untuk routing inter AS. 

## IBGP

### Masuk ke router R11
`./connect.sh R11 vtysh`
### Masuk ke konfigurasi terminal
`conf t`
### Masuk ke mode konfigurasi router BGP area 100
`router bgp 100`
### Non-aktifkan policy menerima rute melalui eBGP
`no bgp ebgp-requires-policy`
### Tetapkan tetangga BGP
`neighbor <alamat-ip> remote-as <nomor-as>
Contoh:
`neighbor 10.100.12.1 remote-as 100`
			
Catatan: 
Tetapkan tetangga BGP tersebut secara full-mesh, sehingga setiap router terhubung pada seluruh router yang ada dalam satu AS. 

### Konfigurasi interface loopback untuk sesi iBGP
`neighbor <alamat-ip-loopback> update-source lo`

Contoh:
`neighbor 10.100.12.1 update-source lo`

Catatan:
Sama seperti sebelumnya, konfigurasi ini dilakukan secara full-mesh.

### Masuk ke Address Family IPv4 Unicast
`address-family ipv4 unicast`

### Iklankan jaringan yang dimiliki router ke tetangga BGP
`neighbor <alamat-ip-loopback> next-hop-self`
Contoh:
`neighbor 10.100.12.1 next-hop-self`

## eBGP

### Masuk ke router R11
`./connect.sh R11 vtysh`
### Masuk ke konfigurasi terminal
`conf t`
### Masuk ke mode konfigurasi router BGP area 100
`router bgp 100`
### Konfigurasi router id
`bgp router-id 10.100.11.1`
### Tetapkan tetangga BGP AS Eksternal
`neighbor <alamat-ip> remote-as <nomor-as-tetangga>
Contoh:
`neighbor 10.10.30.2 remote-as 300`

### Masuk ke Address Family IPv4 Unicast
`address-family ipv4 unicast`

### Iklankan jaringan yang dimiliki
`network 172.16.1.0/24`

### Tambahkan route-map
`neighbor 10.10.30.2 route-map ACCEPT_ALL in`
`neighbor 10.10.30.2 route-map ACCEPT_ALL out`	