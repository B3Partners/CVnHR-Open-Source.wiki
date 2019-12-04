Voor de push-service van de KvK (signaal- en updateservice) is een endpoint van de CVnHR naar buiten toe opensteld. Dit zijn de volgende urls:

* /api/NieuweInschrijving
* /api/NieuweInschrijvingBrmo
* /api/Signaal
* /api/SignaalBrmo
* /api/Bericht
* /api/BerichtBrmo

Al deze endpoints doen effectief hetzelfde, namelijk het bericht scannen op het voorkomen van <kvknummer>XXX</kvknummer> waarbij XXX alle willekeurige tekst kan zijn.
