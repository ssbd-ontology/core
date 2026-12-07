[![CI tests](https://github.com/ssbd-ontology/core/workflows/CI%20tests/badge.svg)](https://github.com/ssbd-ontology/core/actions)
[![Documentation](https://img.shields.io/badge/documentation-informational?logo=ReadMe&logoColor=white)](https://ssbd-ontology.github.io/core/index.html)
[![DOI](https://img.shields.io/badge/DOI-10.5281/zenodo.20289313-blue)](https://doi.org/10.5281/zenodo.20289313)



# The SSbD Core Ontology

SSbD Core Ontology provides semantic annotations for the [Safe and Sustainable by Design](https://research-and-innovation.ec.europa.eu/research-area/industrial-research-and-innovation/chemicals-and-advanced-materials/safe-and-sustainable-design_en) (SSbD) approach to guide the innovation process for chemicals and materials. It adheres to the recommendations specified by DCAT-AP 3.0.1 as implemented in Tripper, and builds on PROV-O for provenance. It is constructed to be easily aligned with EMMO.

The SSbD Ontology is set up with an umber of modules. The `ssbd.ttl` file is the main point of entry which imports everything, and
inlcludes the full ontology metadata. The `core.ttl` module contains the core foundations of the ontology.
The other modules are domain/theme-specific, and these import core.ttl.
Note that the all concepts live in the same namespace `https://w3id.org/ssbd/`, but each module has a unique IRI.


## Documentation

Documentation is available at the project website (https://ssbd-ontology.github.io/core), including:

- [Home page](https://ssbd-ontology.github.io/core/)
- [Project overview](https://ssbd-ontology.github.io/core/docs/overview.html)
- [Theoretical background](https://ssbd-ontology.github.io/core/docs/background.html)
- [User guide](https://ssbd-ontology.github.io/core/docs/document-your-data.html)
- [Modules and imports](https://ssbd-ontology.github.io/core/docs/modules.html)

Reference documentation:

- [Reference Index](https://ssbd-ontology.github.io/core/ssbd.html)
- [Properties Index](https://ssbd-ontology.github.io/core/properties.html)
- [SSbDAssessments Index](https://ssbd-ontology.github.io/core/ssbdtaxonomy.html)
- [Models Index](https://ssbd-ontology.github.io/core/models.html)
- [Matter Index](https://ssbd-ontology.github.io/core/matter.html)
- [CHEMINF descriptors Index](https://ssbd-ontology.github.io/core/cheminf.html)

## Repository structure

- `ssbd.ttl` imports all modules and makes up the full SSbD Core Ontology. `core.ttl` is the base module, defining the core classes and relations that the other modules build on. The other Turtle files provide companion modules and alignments, including the matter, models, taxonomy, CHEMINF, DCAT, ChEBI, contributor, and reused-term definitions used by the project.
- `docs/` contains the project documentation source for GitHub Pages, including background material, usage guidance, module descriptions, and supporting figures.
- `sources/` stores the tabular source files used to derive SSbD taxonomy content.
- `validation/` contains SHACL generation and validation tooling. See [validation/README.md](validation/README.md) for more information on approach and usage.
- `scripts/` contains utility scripts used to extract data, generate documentation artifacts, and build taxonomy resources from source material.
- `catalog-v001.xml` maps the project's ontology IRIs to local Turtle files, allowing ontology tools to resolve them locally.

## JSON-LD context

If you want to describe metadata for SSbD resources using the SSbD Core Ontology in `JSON` format, you can use the provided `JSON-LD` context, which is available at:

https://w3id.org/ssbd/context/

## Validation

For validation of RDF data against the SSbD Core Ontology, a set of generated [SHACL](https://www.w3.org/TR/shacl/) shapes are provided. These shapes are derived from the ontology's class and property definitions, and they capture the constraints and structure defined by the ontology. By using these SHACL shapes, you can validate your RDF data to ensure that it adheres to the expected structure and semantics defined by the SSbD Core Ontology.

The latest version of generated SHACL shapes is available at:

https://github.com/ssbd-ontology/core/tree/gh-pages/shacl

To see how the SHACL shapes are generated and to learn how to use them for validation, please refer to the [validation/README.md](validation/README.md), which provides detailed instructions and examples on how to perform validation using these shapes.

## Contact

For questions, suggestions, or contributions, please contact [Thomas Exner](mailto:thomas.exner@sevenpastnine.com).
