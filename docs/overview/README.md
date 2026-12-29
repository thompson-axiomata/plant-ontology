# Plant Ontology (PO) at a glance

![Plant Ontology (PO) overview: Whole plants and organs; Tissues and cells; Development](overview.svg)

Drawn from PO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Whole plants and organs | Whole plant (22), Multi-tissue structure (230), Collective structure (140), Parts of organs (186) |
| Tissues and cells | Plant tissue (495), Plant cell (206), Plant substance (16), Anatomical space (35) |
| Development | Development stage (296) |

## Relationships on the map

- Plant tissue → `part of` → Multi-tissue structure
- Parts of organs → `part of` → Multi-tissue structure
- Plant cell → `part of` → Plant tissue
- Multi-tissue structure → `part of` → Collective structure
- Plant tissue → `part of` → Parts of organs
- Plant cell → `part of` → Multi-tissue structure
- Plant cell → `part of` → Parts of organs
- Anatomical space → `part of` → Plant tissue
- Collective structure → `participates in` → Development stage

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
