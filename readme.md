Travail à réaliser
Étape 1 — Exploration des données et preprocessing NLP

    Charger et explorer le dataset avec Hugging Face Datasets.
    Analyser les catégories, les intentions et les paires instruction/réponse.
    Identifier les doublons, les valeurs manquantes et les incohérences.
    Text Cleaning : normalisation des espaces, nettoyage des caractères spéciaux et des textes.
    Analyse du tokenizer du modèle Qwen2.5-1.5B-Instruct.
    Tokenization et analyse du nombre de tokens par conversation.
    Préparation des conversations au format System, User et Assistant.
    Application du Chat Template avec applychattemplate().
    Création des ensembles Train / Validation / Test (80/10/10).

Étape 2 — Transformers et préparation du LLM

    Comprendre l'architecture Transformer et le mécanisme Self-Attention.
    Étudier Query, Key, Value, Multi-Head Attention et Positional Encoding.
    Comprendre les architectures Encoder-only, Decoder-only et Encoder-Decoder.
    Comprendre le pré-entraînement, l'Instruction Tuning et le Fine-Tuning.
    Charger Qwen2.5-1.5B-Instruct avec Transformers.
    Analyser les caractéristiques du modèle : nombre de paramètres, couches et dimensions.

Étape 3 — Fine-Tuning avec LoRA

    Étudier le fonctionnement de Parameter-Efficient Fine-Tuning (PEFT).
    Configurer les hyperparamètres LoRA : r, loraalpha, loradropout et target_modules.
    Identifier les couches d'attention à adapter (qproj, kproj, vproj, oproj).
    Configurer les adaptateurs avec Hugging Face PEFT.
    Utiliser TRL et SFTTrainer pour le Supervised Fine-Tuning.
    Implémenter Early Stopping pour arrêter l'entraînement en cas d'absence d'amélioration de la Validation Loss.
    Configurer les hyperparamètres et entraîner le modèle sur 10 epochs.
    Suivre les Training Loss et Validation Loss.
    Sauvegarder les adaptateurs et tester le modèle entraîné.

Étape 4 — Optimisation avec QLoRA et évaluation des modèles

    Comprendre la quantification et les précisions FP16, BF16 et INT4.
    Étudier QLoRA, NF4 et Double Quantization.
    Charger le modèle en 4-bit avec BitsAndBytes et appliquer LoRA.
    Implémenter Early Stopping
    Entraîner le modèle sur 10 epochs et analyser la consommation mémoire.

Évaluation comparative

    Comparer le modèle initial, LoRA et QLoRA.
    Utiliser les métriques BLEU, ROUGE et BERTScore.
    Analyser les Training Loss, Validation Loss et temps d'entraînement.
    Réaliser une évaluation humaine : pertinence, exactitude, cohérence et qualité des réponses.
    Identifier les hallucinations et justifier le choix du modèle final.

Étape 5 — Optimisation avec vLLM

Utilisation de vLLM : Déployer le modèle final avec vLLM et configurer son API.

### Exécution des étapes finales

1. Sur le serveur GPU, ouvrir `notebooks/04_qlora_evaluation.ipynb` à la section « Évaluation comparative ». Se connecter à Hugging Face avec accès aux deux dépôts privés avant de charger les adaptateurs. Cette section reconstruit le même ensemble test depuis Bitext, télécharge les adaptateurs LoRA et QLoRA depuis Hugging Face, puis enregistre les prédictions et métriques dans `reports/`.
2. Remplir `reports/human_evaluation/ratings.csv`, exécuter la synthèse des notes, et justifier le choix dans `reports/model_selection.md`. Les métriques BLEU, ROUGE et BERTScore seules ne déterminent pas le modèle final.
3. Sur le serveur GPU, ouvrir `notebooks/05_vllm.ipynb`, régler `selected_model` sur le modèle retenu, télécharger l'adaptateur depuis Hugging Face et lancer la commande vLLM affichée. La dernière cellule vérifie l'API locale `/v1/chat/completions`.
