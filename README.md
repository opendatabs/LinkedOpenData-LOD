# Linked Data-Service Basel-Stadt (ld.bs.ch)

Dieses Dokument legt inhaltliche und technische Grundregeln für die Publikation von Linked Open Data auf dem Linked Data-Service des Kantons Basel-Stadt fest.

---

# Regelungsbedarf

URIs (und insbesondere LD-URIs) sollen **einfach**, **stabil** und **verwaltbar** sein:

- **Einfach**: Kurz und einfach merkbar (mnemonisch)  
- **Stabil**: Für eine unbestimmte Zeitdauer stabil sowie technologie- und systemunabhängig  
- **Verwaltbar**: Durch Verwendung einer stabilen Subdomain wie `<ld>` oder `<Jahr>`  

Für Metadaten und Ontologien steht eine einheitliche Anwendung sowie die Nutzung von Linked Data-Standards im Zentrum.

---

# URIs

## Grundregel

Daten, welche von der Basler Verwaltung als Linked Data publiziert werden, müssen für eigene URIs die Domäne `<ld.bs.ch>` verwenden.

## Best Practice für URI-Pfade

Die URI-Struktur nach dem Domain-Namen (Subdirectory) ist grundsätzlich frei, es sollen jedoch folgende Best Practices eingehalten werden:

- **Graphnamen:**  
  `<ld.bs.ch/graph/name-des-graphen>`

- **Beschreibung von Datensets:**  
  `<ld.bs.ch/set/beschreibung-des-datensets>` *(a void:Dataset)*

- **Subject URIs:**  
  Erste Subdirectory soll System oder Thema eindeutig kennzeichnen.  
  Beispiel:  
  `<ld.bs.ch/ais/Record|Agent|Event|Place/1234>`

- **Vokabulare:**  
  Schlüsselwort `<vocabularies>` an erster oder zweiter Position  
  Beispiele:  
  `<ld.bs.ch/vocabularies/activityTypes/>`  
  `<ld.bs.ch/ais/vocabularies/activityTypes/>`

- **Ontologien oder Erweiterungen:**  
  Schlüsselwort `<ontologies>` an erster Position  
  Beispiel:  
  `<ld.bs.ch/ontologies/stabs-rico>`

---

# Metadaten

Datensets müssen in der jeweiligen Domäne unter:

```
<.well-known/void>
```

mit dem Vokabular [VoID](https://www.w3.org/TR/void/) beschrieben werden.

---

# Ontologien und Vokabulare

In RDF publizierte Daten müssen mit bekannten themenübergreifenden und/oder fachspezifischen Ontologien beschrieben sein.

- Die Verwendung von **selbsterstellten Ontologien ist nicht zulässig**  
- Themenübergreifende Ontologien sind z.B.:

  - [schema.org](https://schema.org/)  
    Allgemeine domänenübergreifende Ontologie  

  - [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-namespace/)  
    Beschreibung von physischen oder digitalen Dokumentressourcen  

  - [FOAF](http://xmlns.com/foaf/0.1/)  
    Beschreibung von Personen, Aktivitäten und sozialen Beziehungen  

- Fachspezifische Ontologien müssen begründet werden (Nutzer, Verbreitung, Pflege, Redaktion, Herausgeber)

---

# Referenzen

- Cyganiak, Richard; Sauermann, Leo:  
  *Cool URIs for the Semantic Web*, W3C, 2008  
  https://www.w3.org/TR/cooluris/

- Schweizerisches Bundesarchiv:  
  *LINDAS (Linked Data Services)*, April 2023  
  https://lindas.admin.ch/

- Schweizerische Bundeskanzlei:  
  *I003 – DNS Namenskonventionen*, Version 2.1, 2021  
  https://www.bk.admin.ch/dam/bk/de/dokumente/dti/ikt-vorgaben/standards/i003/I003_2_1_d.pdf

- W3C:  
  *Describing Linked Datasets with the VoID Vocabulary*, 2011  
  https://www.w3.org/TR/void/

- W3C:  
  *RDF 1.1 Concepts and Abstract Syntax*, 2014  
  https://www.w3.org/TR/rdf11-concepts/
