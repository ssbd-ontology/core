# Modules and imports

This page gives a quick overview of how the SSbD Core Ontology is assembled from modules and where each part is documented.

## Core import structure

The SSbD Core Ontology is split into modules, following the approach used by [EMMO](https://github.com/emmo-repo/EMMO):
each module imports the modules whose terms it uses, and one file imports all modules.

- [`ssbd.ttl`](https://w3id.org/ssbd/core/ssbd) imports all modules and makes up the full SSbD Core Ontology. It defines no terms itself.
- [`core.ttl`](https://w3id.org/ssbd/core/core) is the base module. It defines the top-level classes and the parthood, causal and semiotic relations that the other modules build on.
- [`reused-terms.ttl`](https://w3id.org/ssbd/core/reused-terms) contains the terms reused from other vocabularies (DCAT, PROV-O, Dublin Core, ...).

In simplified form:

```text
ssbd
  -> core -> reused-terms
  -> contributors -> reused-terms
  -> matter -> core
  -> models -> core
  -> ssbd-taxonomy -> core
  -> biological-descriptors -> core
  -> physical-descriptors -> core
  -> cheminf-mappings -> core, cheminf
                               cheminf -> reused-terms
```

Since every module imports `core`, each module can be loaded on its own, with all the classes and relations it uses.
The full ontology is available at https://w3id.org/ssbd/, as a single squashed file with all modules.

## Additional alignment and mapping modules

The repository also contains alignment modules that connect SSbD concepts to external vocabularies:

- [`chebi-mappings.ttl`](https://w3id.org/ssbd/core/chebi-mappings) links SSbD/EMMO concepts to ChEBI.
- [`dcat-mappings.ttl`](https://w3id.org/ssbd/core/dcat-mappings) aligns SSbD terms with DCAT terms.
- [`emmo-mappings.ttl`](https://w3id.org/ssbd/core/emmo-mappings) aligns SSbD terms with EMMO.

These mapping modules import `core`, but are not imported by `ssbd`. Import them explicitly when needed.
They are useful for interoperability and integration workflows.

## Module documentation pages

Use the pages below for human-readable descriptions of each module area:

- [Background and design principles](background.md)
- [Matter module](matter.md)
- [Models module](models.md)
- [SSbD taxonomy module](assessments.md)

## Other documentation resources
- [Classes page](classes.md)
- [Tools page](tools.md)
- [Guiding principles](guiding-principles.md)
- [Project overview](overview.md)
