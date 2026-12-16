# Predictability-and-the-Omission-of-the-Complementizer-that-in-English
Predictability and the Omission of the Complementizer that in English: Evidence from Gold-Standard Treebanks
Code and data for: "Predictability and the Omission of the Complementizer that in Written English: Evidence from Two Gold-Standard Treebanks"
Run ./run_all.sh (about 2 minutes). A run in an empty folder reproduced every table input and the manuscript text exactly (run_log.txt).
Inputs: UD English-EWT .conllu files (included); NLTK Penn Treebank sample, Brown, Reuters and webtext corpora.
Audit: audit_final.csv (reader 1); audit_second_annotator_round1.xlsx (reader 2, abbreviated clause display, not used); audit_second_annotator_round2.xlsx (reader 2, full sentences); audit_round2_kappa.py -> audit_round2.json; audit_comparison.csv (round-1 comparison).
Not run in the authoring environment: surprisal_neural.py and replicate_lme4.R (use colab_neural_and_lme4.ipynb).

GUM replication (v8): extract_gum.py reads gum-*.conllu (UD English-GUM, from github.com/UniversalDependencies/UD_English-GUM) and analyze8.py writes gum_replication.json. build_doc8.py builds the manuscript.

