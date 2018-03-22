## Het omzetten van de URL naar preproductie/productie vv. voor 2.5

1. Ga naar de volgende directory: C:\inetpub\wwwroot\NhrApp\Config
2. In deze directory staat de volgende file: system.serviceModel.client.config.
3. Open deze file als administrator in Notepad (of iets anders).
4. verander de "address" value met de volgende URL: http://es.kvk.nl/HRIP-DataservicePP/2015/01 **Doe dit voor de endpoint die bij KVK V2.5 staat.** (voor productie gebruik je de url: http://es.kvk.nl/HRIP-Dataservice/2015/01 - zonder **PP**)
5. herstart de IIS feature.
6. Probeer een organisatie op te halen met de TEST KVK-NUMMERS.
7. Als punt 6 werkt herhaal dan dit stappen-plan nog een keer alleen ga dan bij stap 1 naar: C:\inetpub\wwwroot\batchprocess\Config