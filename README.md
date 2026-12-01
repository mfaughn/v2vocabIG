# HL7 V2 Chapter 2C Vocabulary IG

A FHIR R5 implementation guide presenting the HL7 Version 2.9.1 Chapter 2C
vocabulary (tables as CodeSystems and ValueSets, plus `conceptdomains`),
merged against the HL7 Terminology (THO) 7.3.0 baseline. The content is
destined for THO; this guide is the review vehicle.

## This repository is generated. Do not edit `ig.ini` or `input/` here

Everything the IG Publisher reads (`ig.ini` and `input/`) is produced in the
[v2ig](https://github.com/HL7/v2ig) repository (branch
`dev/v291-vocabulary-ig`) by its vocabulary tooling, then copied here by:

```bash
# in the v2ig checkout
python3 tooling/scripts/sync_vocab_ig_repo.py --target ../v2vocabIG
```

Each sync replaces `ig.ini` and `input/` completely. Hand edits to them will
be lost. Make changes in v2ig, sync, then commit here. Only this README and
`.gitignore` are maintained directly in this repository.

## Building

The HL7 auto-IG builder builds each pushed branch at
`https://build.fhir.org/ig/<org>/<repo>/branches/<branch>`.

To build locally you need at least 12 GB of Java heap and network access to
`tx.fhir.org` (do **not** pass `-tx n/a`: value set narratives need the
terminology client, and the publisher fails without it):

```bash
curl -L -o publisher.jar https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar
java -Xmx12g -Xss16m -jar publisher.jar -ig ig.ini
```

A full build takes about 18 minutes.

## Notes

- The template is stock `fhir2.base.template#current`, not the v2+ local
  template, whose segment and message navigation has no meaning here.
- The seven `apply-*` parameters in `input/vocabulary.xml` are false on
  purpose: the resources carry THO's metadata, and the base template would
  otherwise overwrite it.
