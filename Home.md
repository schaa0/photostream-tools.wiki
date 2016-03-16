## Allgemein

Diese Bibliothek enthält den Android Service `PhotoStreamService`. Dieser Service erzeugt und kapselt eine Instanz des Typs `IPhotoStreamClient`.
Über dieses Interface kann mit dem PhotoStreamServer über eine REST API kommuniziert werden. Einzelne Requests erzeugen eine Push-Benachrichtigung des Servers auf andere Clients. Wenn beispielweise ein Client ein Photo an den Server sendet, erhalten alle anderen verbundenen Clients eine Push-Benachrichtigung.
Um Zugriff auf die Instanz des PhotoStreamClients zu erhalten, müssen Activities von `PhotoStreamActivity` erben.

<a href="https://raw.githubusercontent.com/aschattney/photostream-tools/master/architecture.png"><img src="https://raw.githubusercontent.com/aschattney/photostream-tools/master/architecture.png" align="center"></a>
