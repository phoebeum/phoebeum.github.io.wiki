## Generate CA
1.Enter file-bin, save cryptogen(in bin) and edit it.   
```
cd bin               
./cryptogen showtemlate > ../crypto-config.yaml
```   

2.Edit crypto-config.yaml     
EnableNodeOUs, change **false** to **true**.   
**Add orderer**      
In Specs add Hostname    
[![PZRHS0-HP5-GJ-4-KJ9-MR.png](https://i.postimg.cc/K8SsYS0x/PZRHS0-HP5-GJ-4-KJ9-MR.png)](https://postimg.cc/HVztSKGh)
```  
OrdererOrgs:
  # ---------------------------------------------------------------------------
  # Orderer
  # ---------------------------------------------------------------------------
  - Name: Orderer
    Domain: org0.example.com             #example.com
    EnableNodeOUs: true

    # ---------------------------------------------------------------------------
    # "Specs" - See PeerOrgs below for complete description
    # ---------------------------------------------------------------------------
    Specs:
      - Hostname: orderer0              #add ordererX
      - Hostname: orderer1
``` 
**Add OrgX**      
Every org need config, if org has mutiple peer, change number in Template Count.     
[![C-J-9-WD4-DF-A1-323-T-Y.png](https://i.postimg.cc/vH3k3Shs/C-J-9-WD4-DF-A1-323-T-Y.png)](https://postimg.cc/svGT2mb6)   
```
# ---------------------------------------------------------------------------
  # Org2: See "Org1" for full specification
  # ---------------------------------------------------------------------------
  - Name: Org2
    Domain: org2.example.com
    EnableNodeOUs: true
    Template:
      Count: 1
    Users:
      Count: 1
```
3.Gnerate identity file   
`./cryptogen generate --config=crypto-config.yaml --output=crypto-config`   
Verify identity file   
`tree crypto-config`   
4.Edit config file   
edit configtx.yaml   
重启网卡
`sudo /etc/init.d/network-manager restart`

