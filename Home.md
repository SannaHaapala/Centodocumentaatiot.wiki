# Virtuaalikone
**Järjestelmä asennettiin vmWare virtuaalikoneeseen. Virtuaalikone asennukset ovat seuravat:**

| Asetus | Arvo
|---|---|
Nimi |CentOS 8
Hakemisto |D:\Ma-Ti\Centos8
WMWare versio \ytimiä | 1
Prossessereita/ytimiä | 1
RAM | 1 GB
Levytila |20 GB
Verkkokortti | NAT
Kytketyt laitteet USB-ohjain,äänikortti,tulostin,näyttö
Asennusmedia |  I:lnx\centOS\CentOS-8.3.2011-x86_64-dvd1.iso  (I:-asema  '\\10.30.66.20\image')

# Centos-käyttöjärjestelmä
Virtuaalikoneeseen asennettiin CentOS 8 seuraavin asetuksin:
| Asetus | Arvo |
|---|---|
Maa-asetus | Suomi
Näppäimistö | Suomalainen
Pääkäyttötunnus | Root, salasana Qwerty
aikavyöhyke | Helsinki ( GMT + 2 h)
Verkkokortti | Ethernet  (ens33), DHCP käytössä
Ensimmäinen käyttäjä | shaapala. salasana Qwerty

Muut esetukset käyttöjärjestelmän oletuksin.

## Kielen muunnos
Käyttöjärjestelmä 

## Virtuaaliset laiteohjaimet
Laiteohjaiet asennettiin virtuaalikoneeseen Open VMTools:n avulla Asennusohjeet löytyvät (VMwaren ohjesivustosta] (https:\\docs.wma/en/VMware-Tools/11.2.0/com.vmwar.vsphere.vmwaretools.doc/GUID-C48E1F14-24OD-240D-4DD1-8D4C-25B6EBE4BBOF.html).

Open VM Tools asennetaan graafisella käyttöliittymällä varustettuun koneeseen seuraavasti:

### Libre office
Koneeseen Asenettiin Libre Office -paketista seuravat ohjelmat:
1. Write-tekstinkäsittely
2. Calc-taulokonlaskenta
3. Impress-esitysgrafiikka

### Verkkoasetukset
Koneessa on yksi Ehernet-verkko kortti VMwaren NAT-vekkokortti kytkettynä.



