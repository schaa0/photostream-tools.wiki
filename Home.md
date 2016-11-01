## Allgemein

Diese Bibliothek kapselt die Anwendungslogik zu einer <b>Photostream App</b>. In dieser App sollen Photos mit einer Beschreibung dargestellt werden. Die Photos werden auf einem zentralen Server (<a href="https://github.com/aschattney/photostream-server">Link zum Projekt</a>) gespeichert.

Folgende Funktionalitäten werden von der Bibliothek unterstützt:

- Veröffentlichen von Photos mit Beschreibung über den Photostream Server
- Laden von Photos aus dem Photostream
- Löschen von Photos aus dem Photostream durch deren Urheber
- Favorisieren von Photos
- Suchen von Photos anhand dessen Beschreibung
- Hinzufügen von Kommentaren zu einem Photo
- Laden der Kommentare zu einem Photo
- Löschen von Kommentaren durch deren Urheber
- Push Benachrichtigungen werden weitergeleitet, wenn ein neues Photo im Stream vorhanden ist

## Einbinden der Bibliothek in ein Android Studio Projekt

In der `build.gradle` Datei des Projekts (Project Level) folgendes hinzufügen:
```gradle
allprojects {
    repositories {
        jcenter()
        maven { url 'http://dl.bintray.com/aschattney/maven' }
        maven { url 'https://jitpack.io' }
    }
}
```
In der `build.gradle` Datei des Moduls "app" (Module Level) folgendes hinzufügen:
```gradle
dependencies {
  ...
  compile 'hochschuledarmstadt.photostream_tools:photostream-tools:0.0.88'
}
```

URL des Servers im Android Manifest festlegen:
```xml
...
<application>
  ...
    <meta-data
        android:name="PHOTOSTREAM_URL"
        android:value="http://ip:port" />
  ...
</application>
```

Größe einer Seite aus dem Stream festlegen:
```xml
...
<application>
  ...
    <meta-data
        android:name="PAGE_SIZE"
        android:value="6" />
  ...
</application>
```

## Architektur

<a id="architektur" href="https://raw.githubusercontent.com/aschattney/photostream-tools/master/architecture.png"><img style="max-width:600px;" src="https://raw.githubusercontent.com/aschattney/photostream-tools/master/architecture.png" align="center"></a>

## Informationsfluss innerhalb der App

<a id="architektur" href="https://raw.githubusercontent.com/aschattney/photostream-tools/master/inner_structure.png"><img style="max-width:600px;" src="https://raw.githubusercontent.com/aschattney/photostream-tools/master/inner_structure.png" align="center"></a>

## Detaillierte Architekturen
<a target="_blank" href="http://aschattney.github.io/photostream-tools-architecture/">Link</a>

## Antworten vom Server erhalten
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Antworten-vom-Server-erhalten">Link</a>

## Requests an den Server senden
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Requests-an-den-Server-senden">Link</a>

## Datenmodell
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Datenmodell">Link</a>

## Anzeigen von Photos/Kommentaren in einer Liste
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/RecyclerView-Adapter">Link</a>

## Push-Benachrichtigungen
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Push-Benachrichtigungen">Link</a>

## Beispielprojekt zur Demonstration der Funktionen
<a target="_blank" href="https://github.com/aschattney/photostream-example">Link</a>

## Methoden für Bitmaps
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Methoden-für-Bitmaps">Link</a>

## Verwendung von Fragmenten
<a target="_blank" href="https://github.com/aschattney/photostream-tools/wiki/Verwendung-von-Fragmenten">Link</a>

## Dokumentation der Klassen - Javadoc
<a target="_blank" href="http://aschattney.github.io/photostream-tools-javadoc/">Link</a>