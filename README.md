# dakirni-coreml

Un seul job, lancé à la main : il convertit l'encodeur du modèle
[tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) (Apache 2.0) au format Core ML de whisper.cpp,
puis publie les fichiers dans une release de ce dépôt.

- Actions › Convert Core ML encoder › Run workflow (valeurs par défaut).
- Résultat : la release `encoder-base-ar-quran-v1`, avec chaque fichier du dossier `ggml-whisper-base-ar-quran-encoder.mlmodelc`
  (« ~ » à la place de « / »), `SHA256SUMS.txt` (empreinte, taille, chemin de chaque fichier) et `NOTICE.txt` (licence Apache 2.0, modification).

Modèle d'origine : Tarteel, Apache License 2.0. Modifié : encodeur seul, converti en Core ML.

## Modèle small (essai en mode mesure)

Un second job, lancé à la main lui aussi (Actions › Convert small model › Run workflow, valeurs par défaut) : il convertit
[MaddoggProduction/whisper-small-quran-lora-dataset-mix](https://huggingface.co/MaddoggProduction/whisper-small-quran-lora-dataset-mix)
à la révision 0ef5dcb3 (fiche : Apache 2.0, sans fichier LICENSE ; modèle de base openai/whisper-small) au format ggml de
whisper.cpp, compressé en q8_0, et son encodeur en Core ML, puis publie la release `small-quran-maddogg-v1`
(`SHA256SUMS.txt`, `NOTICE.txt` avec l'origine, la licence, les données d'entraînement et les modifications).
Droits des données d'entraînement : à vérifier auprès de l'auteur. Pour l'essai en « mode mesure » de Dakirni seulement.
