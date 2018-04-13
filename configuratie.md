## Het configureren van het juiste KVK Certificaat (Preproductie of Productie)
--- DEFAULT STAAT PRODUCTIE OMGEVING INGESTELD ---

- thumbprint voor Preproductie: 9BAF338BE54B411A9DA820397940B76088818FFB
- thumbprint voor Productie: 297F6B87881F528E172F291F845EDCCF4CD73E6E

1. Zorg dat het gewenste certificaat is toegevoegd aan de personal certificate store.
2. Ga naar de volgende directory: C:\inetpub\wwwroot\NhrApp\Config.
3. In deze directory staat de volgende file: system.serviceModel.behaviors.config.
4. Open deze file als administrator in Notepad (of iets anders).
5. In deze file staat het volgende blok text (onder de clientCertificate **Deze niet aanpassen**):

`<serviceCertificate>`
           `<authentication certificateValidationMode="None" />`
           `<defaultCertificate findValue="297F6B87881F528E172F291F845EDCCF4CD73E6E" storeLocation="LocalMachine"`
                               `storeName="My" x509FindType="FindByThumbprint" />`
`</serviceCertificate>`

6. Verander hier de waarde van findValue naar de thumbprint waarde(zie hierboven) van het certificaat (Preproductie of Productie) dat gebruikt wordt. 

7. Onder dit blok text staat het volgende:

`<!-- KvK v2.5 Preprod: https://webservices.preprod.kvk.nl/postbus1" -->`
`<clientVia viaUri="https://webservices.kvk.nl/postbus1" />`

8. Verander hier de waarde van viaUri naar de Preproductie of Productie URL.
- Preproductie Url: https://webservices.preprod.kvk.nl/postbus1
- Productie Url: https://webservices.kvk.nl/postbus1


## Het omzetten van de URL naar preproductie/productie vv. voor 2.5

1. Ga naar de volgende directory: C:\inetpub\wwwroot\NhrApp\Config
2. In deze directory staat de volgende file: system.serviceModel.client.config.
3. Open deze file als administrator in Notepad (of iets anders).
4. verander de "address" value met de volgende URL: http://es.kvk.nl/HRIP-DataservicePP/2015/01 **Doe dit voor de endpoint die bij KVK V2.5 staat.** (voor productie gebruik je de url: http://es.kvk.nl/HRIP-Dataservice/2015/01 - zonder **PP**)
5. herstart de IIS feature.
6. Probeer een organisatie op te halen met de TEST KVK-NUMMERS.
7. Als punt 6 werkt herhaal dan dit stappen-plan nog een keer alleen ga dan bij stap 1 naar: C:\inetpub\wwwroot\batchprocess\Config

