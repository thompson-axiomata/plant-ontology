## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Plant Ontology · Independent study guide

[Explore Plant Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#po-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/po/) · [Publisher resource](https://obofoundry.org/ontology/po.html)

2026-01-09 · Planteome. Release OWL. Imported taxon and relation files are not included. [Publisher download](https://raw.githubusercontent.com/Planteome/plant-ontology/31f361e9d21789132bb70599dd9ce4f7457b7ce4/po.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Plant Ontology (PO) architecture: whole plants and organs, tissues and cells, development"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/plant-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Plant Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/plant-ontology/) · 1,659 classes, 2 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/po.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/po> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/po/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/po.html) |

Name a plant structure and the development stage it was sampled at. The two branches keep anatomy and time apart.

```mermaid
flowchart LR
    A["Leaf"] -->|"part of"| B["Shoot system"]
    B -->|"sampled at"| C["Flowering stage"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

**Used in [RootViewer](https://rootviewer.com/)**, a 3D plant growth viewer. RootViewer is a Thompson Axiomata project, owned by Brent Thompson. Its ontology uses PO classes for plant parts and growth stages.

This Thompson Axiomata fork follows [Planteome/plant-ontology](https://github.com/Planteome/plant-ontology) at [`31f361e9d2`](https://github.com/Planteome/plant-ontology/commit/31f361e9d21789132bb70599dd9ce4f7457b7ce4). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=plant-ontology">Book a call</a></p>

---


[![DOI](https://zenodo.org/badge/13996/Planteome/plant-ontology.svg)](https://zenodo.org/badge/latestdoi/13996/Planteome/plant-ontology)
[![NSF-1340112](https://img.shields.io/badge/NSF-1340112-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1340112)

# plant-ontology

This is the repository for the Plant Ontology

The current release version of the PO can be accessed through its official PURLs:

 * http://purl.obolibrary.org/obo/po.owl
 * http://purl.obolibrary.org/obo/po.obo
 * http://purl.obolibrary.org/obo/po/subsets/po-basic.obo

Or at http://planteome.org/

All releases can be found here:  https://github.com/Planteome/plant-ontology/releases 	

Files in this repository:

* plant-ontology.obo: 
The editor's version of the Plant Ontology, in OBO format. Contains all relations. Relations that are inferred are not asserted

Note that this file is subject to frequent changes, and may contain terms that will later destroyed (permanently deleted from the ontology, rather than made obsolete). Users should use this file with caution. 

* plant-ontology-dev.txt

A text version of the plant-ontology.obo editors' file, automatically created nightly

* plant-ontology.obo.owl

An OWL version of the plant-ontology.obo editors' file, automatically created nightly

New versions of the following two files are created only with new releases:

* po.obo

The current Release file of the Plant Ontology, in OBO format.  All relations that are inferred are asserted in the release process

* po.owl

The current release file of the Plant Ontology, in OWL format. All relations that are inferred are asserted in the release process

* po-basic.obo

The current Release file of the Plant Ontology, in OBO format, with only the is_a and part_of relations.

# Ontology Editors Guide

See https://github.com/Planteome/plant-ontology/blob/master/README-po-editors.md 
