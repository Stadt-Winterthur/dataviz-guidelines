# Leitlinien zur Datenvisualisierung der Stadt Winterthur

Diese Leitlinien zur Datenvisualisierung haben das Ziel, alle **Datenvisualisierungen**, die von der Stadt Winterthur erstellt werden, in Einklang zu bringen, unabhängig von dem Kanal, über den sie verbreitet werden.

Die Informationen oder Botschaften, die durch diese Visualisierungen vermittelt werden, müssen auf den ersten Blick verständlich sein. Die **Lesbarkeit** steht daher im Zentrum der Gestaltung von Visualisierungen.

Es ist ebenso wichtig, dass die von der Stadt Winterthur erstellten Visualisierungen eine **einheitliche Corporate Identity** aufweisen und sofort erkennbar sind.

Es wird darauf geachtet, dass sowohl statische als auch interaktive Visualisierungen ein gemeinsames Designkonzept verfolgen.

Die Visualisierungen der Stadt Winterthur sind für ein breites Publikum konzipiert und sollen daher für **die gesamte Bevölkerung zugänglich** sein. Die Leitlinien entsprechen daher den **[Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)**.

Die Stadt Winterthur verbreitet statistische Informationen mithilfe von Visualisierungen über verschiedene Kommunikationskanäle wie Printpublikationen, das Web, Mobile-Plattformen und soziale Medien. Daher ist es wichtig, dass die Visualisierungen wiederverwendbar und medienübergreifend einsetzbar sind.

## Technische Beschreibung

Die Leitlinien sind eine statische Website, gebaut mit [Catalog](https://www.catalog.style/). Es braucht keine Build-Werkzeuge.

- Inhalte als Markdown-Dateien im Ordner [./pages](./pages/)
- Navigation in [index.html](./index.html) (siehe Kommentare in der Datei)
- Bilder und weitere Dateien im Ordner [./static](./static/)

### Lokal anzeigen

Mit Node und npm im Terminal:

```
npx serve
```

Oder in Visual Studio Code: Erweiterung [Live Server](https://marketplace.visualstudio.com/items?itemName=yandeu.five-server) installieren und unten rechts in der Statusleiste auf «Go live» klicken.

### Veröffentlichen

Alle Dateien dieses Ordners auf einen Webserver kopieren. Das Repo kann auch über GitHub Pages veröffentlicht werden (die Datei `.nojekyll` sorgt dafür, dass die Markdown-Dateien unverändert ausgeliefert werden).
