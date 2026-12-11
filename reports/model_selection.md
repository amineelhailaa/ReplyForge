# Choix du modèle final

| Modèle | Training loss | Meilleure validation loss | Temps (min) | Pic mémoire GPU (Go) | Époques |
| --- | ---: | ---: | ---: | ---: | ---: |
| LoRA | 0,5314 | 0,5735 | 29,75 | 5,33 | 7 |
| QLoRA | 0,5580 | 0,5782 | 50,39 | 6,06 | 9 |

Chiffres relevés dans les sorties enregistrées des notebooks 03 et 04. Ils concernent ces exécutions, pas une propriété générale de LoRA ou QLoRA.

## À compléter après l'évaluation

- Résultats BLEU, ROUGE-L et BERTScore : voir `comparison_metrics.csv`.
- Notes humaines et hallucinations : voir `human_evaluation/summary.csv` et `human_evaluation/ratings.csv`.
- Modèle retenu (`initial`, `lora` ou `qlora`) :
- Justification fondée sur les réponses, les métriques et les contraintes de déploiement :
