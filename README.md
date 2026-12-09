# dakirni-coreml

Un seul job, lancé à la main : il convertit l'encodeur du modèle
[tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) (Apache 2.0) au format Core ML de whisper.cpp,
puis publie les fichiers dans une release de ce dépôt.

- Actions › Convert Core ML encoder › Run workflow (valeurs par défaut).
- Résultat : la release `encoder-base-ar-quran-v1`, avec chaque fichier du dossier `ggml-whisper-base-ar-quran-encoder.mlmodelc`
  (« ~ » à la place de « / »), `SHA256SUMS.txt` (empreinte, taille, chemin de chaque fichier) et `NOTICE.txt` (licence Apache 2.0, modification).

Modèle d'origine : Tarteel, Apache License 2.0. Modifié : encodeur seul, converti en Core ML.
