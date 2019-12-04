Voor de push-service van de KvK (signaal- en updateservice) moet een endpoint van de CVnHR naar buiten toe opensteld worden. Dit zijn de volgende urls:

* /api/NieuweInschrijving
* /api/NieuweInschrijvingBrmo
* /api/Signaal
* /api/SignaalBrmo
* /api/Bericht
* /api/BerichtBrmo

Al deze endpoints doen effectief hetzelfde, namelijk het bericht scannen op het voorkomen van <kvknummer>XXX</kvknummer> waarbij XXX alle willekeurige tekst kan zijn. Met deze waarde wordt de HR-Dataservice bevraagd, en het resultaat respectievelijk opgeslagen in de CVnHR of doorgestuurd naar de BRMO (ingesteld via configuratie).

Hiermee kunnen in principe alle door de KvK verzonden digilevering berichten verwerkt worden. Er is gekozen voor diverse endpoints om in de toekomst verschillende acties uit te kunnen voeren en voor analyse doeleinden. (Dit is dus work-in-progress)

Voor overheidspartijen is het aan te raden aan te sluiten via BIJ12 (iTrajectum).
