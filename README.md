# GeoSPARQL-AP-CIM

CIM Application Profile from GeoSPARQL.

> [!NOTE]
> GeoSPARQL-AP-CIM is a collaborative development initiative, not an established standard. Its content is work in progress.

## Purpose and scope

GeoSPARQL-AP-CIM is a CIM application profile derived from OGC GeoSPARQL. It describes CIM resources (`cim:PowerSystemResource`) as GeoSPARQL features, so that their geography can be exchanged in three serialisations: CIM XML (from CIM to CIM), GeoJSON (from GIS to CIM) and GeoSPARQL RDF in any RDF syntax (for example Turtle, TriG or JSON-LD).

`cim:Location` and `geo:Geometry` are kept as two alternative representations of where a resource is; neither is a subclass of the other. A `geo:Geometry` has its own identity and can be shared by several features, for example a bidding zone and a scheduling area with the same boundary.

The profile starts from GeoSPARQL 1.1 and reshapes it to fit the future CIM RDFS, with every change recorded and traced to its source. It also looks ahead to 3D equipment models aligned with BIM (IFC), through GeoSPARQL 1.3.

## Key areas of development

- power-system resources as GeoSPARQL features;
- geometries as an alternative to `cim:Location`, and geometries shared between features;
- one model behind the CIM XML, GeoJSON and GeoSPARQL RDF serialisations;
- a base profile, and a stricter profile in which a WKT geometry is mandatory;
- a CIM-shaped copy of the GeoSPARQL vocabulary that follows the CIM RDFS rules;
- alignment between `cim:Location` and `geo:Geometry`;
- 3D equipment models and alignment with IFC, through GeoSPARQL 1.3.

## Objective

The objective is to let power-system resources described with the CIM be exchanged and queried as geospatial features, with one model behind the CIM XML, GeoJSON and GeoSPARQL RDF serialisations, and in a form that ENTSO-E, UCA and IEC can adopt.

## Relationship to standards

The work builds on:

- OGC GeoSPARQL 1.1, OGC 22-047r1, published at [opengis.net/doc/IS/geosparql/1.1](http://www.opengis.net/doc/IS/geosparql/1.1): the baseline;
- [ISO 19186-1](https://committee.iso.org/standard/32591.html), ISO's co-adoption of GeoSPARQL 1.1: a draft under development, not yet published;
- GeoSPARQL Next (1.3), a draft in [opengeospatial/ogc-geosparql](https://github.com/opengeospatial/ogc-geosparql), documented at [opengeospatial.github.io/ogc-geosparql](https://opengeospatial.github.io/ogc-geosparql/): 3D, EWKB and alignments;
- the Common Information Model, IEC 61970 and IEC 61968, in the CIM18 namespace `https://cim.ucaiug.io/ns#`;
- the Common Grid Model Exchange Standard (CGMES), published in [entsoe/CGMES-AP](https://github.com/entsoe/CGMES-AP). This work is not part of the CGMES 3.1 Geographical Location (GL) profile;
- the ENTSO-E Network Code Profiles (NCP), published in [entsoe/NC-AP](https://github.com/entsoe/NC-AP);
- GeoJSON, [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946);
- [ISO 16739-1:2024](https://www.iso.org/standard/84123.html), Industry Foundation Classes (IFC), for a future alignment.

The work aims to stay aligned with the standardisation activities of IEC TC57, and to give feedback to the OGC GeoSPARQL Standards Working Group.

Existing standardised concepts are reused wherever they apply, and are referenced with links to their authoritative sources rather than copied. They are kept clearly separate from the extensions proposed here.

## Structure and syntax

| Folder              | Meaning              | PROF role                                                             | Master format | Generated formats |
|---------------------|----------------------|-----------------------------------------------------------------------|---------------|-------------------|
| `voc/`              | Vocabulary           | role:vocabulary                                                       | Turtle        | RDF/XML, JSON-LD  |
| `cons/`             | Constraints          | role:constraints (and role:validation)                                | Turtle        | RDF/XML, JSON-LD  |
| `prof/`             | Profile descriptions | prof:Profile (the profile itself, with its resources and their roles) | Turtle        | RDF/XML, JSON-LD  |
| `rule/`             | Reasoning rules      | rules (a custom role: DX-PROF has no standard role for rules)         | Turtle        | RDF/XML, JSON-LD  |
| `schema/geojson/`   | GeoJSON schemas      | role:schema                                                           | JSON Schema   | none              |
| `map/`              | Mappings             | role:mapping                                                          | to be decided | none              |
| `example/instance/` | Instance examples    | role:example                                                          | TriG          | CIM XML, JSON-LD  |
| `docs/`             | Documentation        | role:specification and role:guidance                                  | AsciiDoc      | none              |

The master and generated formats are explained in [Serialisation and distribution](docs/SerialisationAndDistribution.adoc), and the file names in [Application profile naming](docs/ApplicationProfileNaming.adoc).

## Expected results

The results will be described in AsciiDoc in [docs/](docs/).

## Namespace

The namespace URI is to be decided. A working proposal is the prefix `geocim` for `https://cim4.eu/ns/geocim#`; it is not yet in use.

## Path to standardisation

The copyright holder is Svein Olsen. The content is published under Apache-2.0, so ENTSO-E may embed it in the Network Code Profiles and UCA in the CIM, under the terms of that licence.

The intention is then to offer the content to IEC for inclusion in IEC standards. Svein Olsen, as copyright holder, grants IEC the necessary rights for the content concerned, and retains the right to use that content himself.

The details of the IEC step follow IEC's own rules. They will be described more fully later, with a reference to the relevant IEC document.

## Contributing

Issues and pull requests are welcome. Each issue is followed up by the maintainers.

By contributing, you agree that your contribution is licensed under Apache-2.0 and may be submitted, as part of this work, to ENTSO-E, UCA and IEC for standardisation.

## Licence

Unless a file states otherwise, the content of this repository is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) (Apache-2.0). See [LICENSE](LICENSE).
