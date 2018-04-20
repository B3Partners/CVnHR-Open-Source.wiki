KvK heeft een tweetal omgevingen "PreProductie " en "productie" initieel zal op "PreProductie " aangesloten moeten worden, als eea. werkt kan er bericht naar de KvK om "om te zetten naar productie" en dient de applicatie configuratie aangepast te worden.

## Het configureren van het juiste KVK Certificaat (PreProductie of Productie)
_DEFAULT STAAT PRODUCTIE OMGEVING INGESTELD_

- thumbprint voor PreProductie : `9BAF338BE54B411A9DA820397940B76088818FFB`
- thumbprint voor Productie: `297F6B87881F528E172F291F845EDCCF4CD73E6E`

1. Zorg dat het gewenste certificaat is toegevoegd aan de personal certificate store.
2. Ga naar de volgende directory: `C:\inetpub\wwwroot\NhrApp\Config`.
3. In deze directory staat de volgende file: `system.serviceModel.behaviors.config`.
4. Open deze file als administrator in Notepad (of iets anders).
5. In deze file staat het volgende blok text (**De `clientCertificate` niet aanpassen**):
```xml
<serviceCertificate>
           <authentication certificateValidationMode="None" />
           <defaultCertificate findValue="297F6B87881F528E172F291F845EDCCF4CD73E6E" storeLocation="LocalMachine"
                               storeName="My" x509FindType="FindByThumbprint" />
</serviceCertificate>
```
6. Verander hier de waarde van `findValue` naar de thumbprint waarde(zie hierboven) van het certificaat (PreProductie of Productie) dat gebruikt wordt. 
7. Onder dit blok text staat het volgende:
```xml
<!-- KvK v2.5 Preprod: https://webservices.preprod.kvk.nl/postbus1" -->
<clientVia viaUri="https://webservices.kvk.nl/postbus1" />
```
8. Verander hier de waarde van `viaUri` naar de PreProductie of Productie URL.
- PreProductie Url: `https://webservices.preprod.kvk.nl/postbus1`
- Productie Url: `https://webservices.kvk.nl/postbus1`

**NB** let op met het kopiëren van een certificaat thumbprint komen vaak een UTF-16LE byte order mark mee zoals een `0xFFFE` of een `0x200E`, die zie je niet, maar staan er wel.. notepad helpt dan meestal niet, maar een editor als notepad++ wel want daarin kan de characterset voor het document worden ingesteld.

## Het omzetten van de URL naar PreProductie/Productie vv. voor KvK koppelvlak v2.5

1. Ga naar de volgende directory: C:\inetpub\wwwroot\NhrApp\Config
2. In deze directory staat de volgende file: system.serviceModel.client.config.
3. Open deze file als administrator in Notepad (of iets anders).
4. Verander de "address" value met de volgende URL: http://es.kvk.nl/HRIP-DataservicePP/2015/01 **Doe dit voor de endpoint die bij KvK V2.5 staat.** (voor productie gebruik je de url: http://es.kvk.nl/HRIP-Dataservice/2015/01 - zonder **PP**)
4. Verander de DNS identity value van de endpoint; `webservices.osb.kvk.nl` voor Productie, `webservices.preprod.osb.kvk.nl` voor PreProductie 
5. herstart de IIS feature.
6. Probeer een organisatie op te halen met de TEST KVK-NUMMERS.
7. Als punt 6 werkt herhaal dan dit stappen-plan nog een keer alleen ga dan bij stap 1 naar: C:\inetpub\wwwroot\batchprocess\Config

