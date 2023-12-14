# Wireguard 
## Wireguard install
```
sudo apt-get update
sudo apt-get install wireguard
```

***

## Wireguard keys   
### Lan
```
wg genkey | tee /etc/wireguard/server_private_key | wg pubkey > /etc/wireguard/server_public_key
```
### AWS
```
wg genkey | tee /etc/wireguard/aws_private_key | wg pubkey > /etc/wireguard/aws_public_key
```

***
## WG0 CONFIGURATION
### LAN
```
[Interface]
Address = 10.0.101.2/24
SaveConfig = true
ListenPort = 51900
PrivateKey =  "lan private key" 

[Peer]
PublicKey = "aws public key" 
AllowedIPs = 10.0.101.1/32
Endpoint = 52.55.218.208:51900
```
## AWS
```
[Interface]
PrivateKey = **aws private key**
Address = 10.0.101.1/24
ListenPort = 51900

[Peer]
PublicKey = **lan public key**
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900
PersistentKeepalive = 25
```

### Restarting wg0
```
wg-quick up wg0
wg-quick down wg0
wg show
```

***
## Testing SSH connectivity   

![Screenshot 2023-12-13 221532](https://github.com/Robertsegee/SEC440/assets/70866756/58ce29f4-52f2-4ca5-87ce-9c93499078cc)

***
# Web Server
```
sudo apt install apache2 -y
echo "robert segee | Sec 440 Wireguard Lab" > /var/www/html/index.html
```
Next change the listening port to 8080 on ```/etc/apache2/ports.conf```

Restart apache and test by curl 
![Screenshot 2023-12-13 221912](https://github.com/Robertsegee/SEC440/assets/70866756/594deb5e-a523-4c24-b8a2-3168c82863e5)

***
## AWS Forward to LAN   
Add the following code to both interfaces on both boxes
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 
```
Run commands 
```
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = sysctl -p
```

Restart wireguard and you should have connectivity

![Screenshot 2023-12-13 223352](https://github.com/Robertsegee/SEC440/assets/70866756/c0175279-304a-42db-9d34-d8f43dbe3c45)

***

This lab was tricky for me due to messing up the keypairs multiple times but once I got it I was able to breeze through the lab