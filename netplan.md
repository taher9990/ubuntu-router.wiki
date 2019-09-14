network:
    version: 2
    ethernets:
        ens3:
            dhcp4: no
		addresses: [172.16.16.249/24]
		gateway4: 172.16.16.1
		nameservers: 
			addresses: [1.1.1.1,8.8.8.8]

        ens4:
           dhcp4: no
		addresses: [10.10.10.254/24]
		gateway4: 10.10.10.1
		nameservers: 
			addresses: [1.1.1.1,8.8.8.8]