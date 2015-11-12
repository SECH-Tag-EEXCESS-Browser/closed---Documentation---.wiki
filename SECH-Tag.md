## Allgemeines
Ein SECH-Tag gibt dem Ersteller einer HTML5 Seite die Möglichkeit seinen Content dynamisch anzureichern. Dazu kann er einige Attribute definieren.
Ein SECH-Tag besteht aus bis zu drei Teilen, die an verschiedenen Stellen in den HTML5 Quellcode der Seite eingefügt werden können.
Die generelle Form ist `<sech attribute="">…</sech>`
Die drei Teile sind angelehnt an HTML5: `<sech-head>`, `<sech-section>` und `<sech-link>`.

Jeder Teil eines SECH-Tags hat stets das Attribut `topic="text"` wobei "text" ein frei wählbarer Begriff ist, der zur Contentgenerierung verwendet werden soll.

Die vier optionalen Filter Attribute `type=""`, `mediaType=""`, `provider=""` und `licence=""` dienen der Optimierung der Suchanfrage und anschließenden Antwortauswahl.

## SECH-Head
[optional]
Der `<sech-head>` Teil wird _optional_ in den Header der Seite eingefügt um allgemeine Attribute für die Seite als Ganzes definieren zu können.

```html
<head>
    <sech-head topic="text">
</head>
```

oder

```html
<head>
    <sech-head topic="Programmierer" type="misc" mediaType="unknown" provider="ZBW" licence="unknown">
</head>
```

## SECH-Link
Der **obligatorische** `<sech-link>` Teil eines SECH-Tags umschließt einen Bereich, der mit Inhalt angereichert werden soll. Dieser kann hervorgehoben dargestellt werden.

```html
<body>
    <sech-link topic="text"> … </sech-link>
</body>
```

oder

```html
<body>
    <sech-link topic="Ada" type="person" mediaType="image" provider="ZBW" licence="unknown">Ada Lovelace</sech-link>
</body>
```

## SECH-Section
[optional]
Der `<sech-section>` Teil wir _optional_ im Body des HTML5 Quellcodes platziert und umschließt einen oder mehrere `<sech-link>` Teile. Damit kann dem SECH-Link Teil ein erweiterter Themenbezug beiseite gestellt werden.

```html
<body>
    <sech-section topic="text">
    …
    </sech-section>
</body>
```

oder

```html
<html>
<head>
    <sech-meta topic="Programmierer" type="misc" mediaType="unknown" provider="ZBW" licence="unknown">
</head>
<body>
    …
    <sech-section topic="Großbritannien" type="location" mediaType="unknown" provider="ZBW" licence="unknown">
    …
    <sech-link topic="Ada" type="person" mediaType="image" provider="ZBW" licence="unknown">Ada Lovelace</sech-link>
    …
    </sech-section>
</body>
</html>
```

## Tag
Der SECH Tag schließlich besteht aus allen drei Teilen (soweit vorhanden), dabei wird der SECH-Link Teil am stärksten gewichtet.

Dabei akkumulieren die topics und types.
Die mediaTypes, provider und licences hingegen ersetzen sich mit zunehmender Priorität in Richtung SECH-Link.

## Klassen Implementierung
Es entsteht ein Objekt der Klasse sech:

```swift
class Sech
    let id = String()
    let response = String()
    let detail = String()
    let tags = [String:tag]() //jeweils ein Objekt für Link, Section, Head
    let filters = [String:filter]()

class Tag
    let topic = String()
    let type = [person, location, organization, misc]
    let isMainTopic = false

class Filter
    let mediaType = [image, text, unknown]
    let provider = [Europeana, KIMPortal, ZBW, Mendeley, Wissenmedia,?]
    let licence = [restricted, cc, europeana, ?]
```
