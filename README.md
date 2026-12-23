# UNER_Albanian-AlbNER

Named-entity annotation of AlbNER, a corpus of Albanian Wikipedia sentences, under the
[Universal NER (UNER)](https://www.universalner.org/) guidelines, as part of the UNER project.

## Data

| split | sentences | tokens | PER | ORG | LOC | names |
|---|---|---|---|---|---|---|
| train | 498 | 8,792 | 275 | 80 | 369 | 724 |
| dev | 100 | 1,732 | 55 | 17 | 62 | 134 |
| test | 300 | 5,266 | 144 | 49 | 218 | 411 |
| **total** | **898** | **15,790** | **474** | **146** | **649** | **1,269** |

Files: `sq_albner-{train,dev,test}.iob2`, in the layout of the other UNER datasets: one
token per line with five tab-separated columns: token id, token, UNER label (IOB2), original
AlbNER label, annotator; each sentence preceded by `# sent_id` and `# text`. AlbNER is
distributed as tokens only, with no raw text, so `# text` is the tokens joined by spaces.

The annotator column is `-` on words outside a name. On names it gives who settled the
label: an annotator id, `both` where the two test annotators agreed, or `notes` where the
label was set afterwards to follow the written rules (adjudication of the test set, and a
consistency pass on the training set).
The annotator ids are `megi` (Megi Nuhaj) and `alex` (Alex Thomo).

Labels: PER, ORG, LOC, the UNER entity types. The type OTH, used while annotating
(nationalities, languages, named events), is removed from the released files.

## Source and changes

The sentences and the original labels (fourth column) are from AlbNER (Çano, 2023;
<http://hdl.handle.net/11234/1-5214>), released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original labels use the
CoNLL-2003 scheme (PER, ORG, LOC, MISC) and are kept for comparison.

Before relabelling, five kinds of format defects in the released files were fixed and every
change logged (`CLEANUP_LOG.md`): one token with two labels, two duplicate training sentences
(removed, so train has 498 sentences instead of 500), four words with punctuation attached,
two I- labels without a preceding B-, and stray spaces at the ends of lines. The text of the sentences was not changed. The
original split is kept.

## Annotation

The annotations were made by Megi Nuhaj and Alex Thomo, both Albanian speakers, under the
UNER guidelines and a set of written Albanian rules, which cover cases the guidelines leave
open: titles, patronymics, administrative and geographic words, states acting as
governments, institutions, events, documents and names inside them. The rules are in
`albanian-notes.md`, in the final version that also covers the second Albanian dataset.
Labels set by the later rules were checked against this dataset, and none changed.

- **Test (300 sentences):** labelled by hand by both annotators, separately, with no
  automatic draft and the original labels hidden; every disagreement was decided by the
  written rules and logged.
- **Train and dev (598 sentences):** converted from the original labels by a rule script,
  drafted by a language model (Claude Opus 5.5) and then corrected in full by one annotator.
  The correction changed 0.4% of the words. The test set received no draft.

## Inter-annotator agreement

Entity-level F1 between the two annotators, computed as UNER does (exact span and type, OTH
left out), with 95% bootstrap intervals:

| split | sentences labelled by both | PER | ORG | LOC | together |
|---|---|---|---|---|---|
| train | 50 (calibration) | 0.957 | 0.783 | 0.988 | 0.948 |
| dev | 10 (second annotator vs. the final labels) | 1.000 | n/a | 1.000 | 1.000 |
| test | 300 | 0.954 | 0.915 | 0.975 | 0.961 (0.940–0.978) |

The dev check is small: 6 PER/LOC names and no ORG in the 10 sentences, so it shows only
that the second annotator agreed on every name there; its interval is not informative.

The training-set figure comes from a calibration round held before the Albanian rules were
written.

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like most UNER
datasets. The underlying sentences and original labels are from AlbNER (Çano, 2023), released
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Citation

If you use this dataset, please cite the dataset, the Universal NER paper and AlbNER. A paper describing the Albanian UNER
datasets is in preparation; its citation will replace the first one below.

This dataset:

```
@misc{nuhaj2026uneralbner,
  title={{UNER\_Albanian-AlbNER}: Named Entity Annotation of {AlbNER} under the {Universal NER} Guidelines},
  author={Megi Nuhaj and Alex Thomo},
  year={2026},
  url={https://github.com/UniversalNER/UNER_Albanian-AlbNER}
}
```

Universal NER:

```
@inproceedings{
  mayhew2024universal,
  title={{Universal NER}: A Gold-Standard Multilingual Named Entity Recognition Benchmark},
  author={Stephen Mayhew and Terra Blevins and Shuheng Liu and Marek Šuppa and Hila Gonen and Joseph Marvin Imperial and Börje F. Karlsson and Peiqin Lin and Nikola Ljubešić and LJ Miranda and Barbara Plank and Arij Riabi and Yuval Pinter},
  booktitle={Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL)},
  year={2024},
  url={https://aclanthology.org/2024.naacl-long.243/}
}
```

AlbNER: Çano, Erion. 2023. AlbNER: A Corpus for Named Entity Recognition in Albanian.
arXiv:2309.08741.
