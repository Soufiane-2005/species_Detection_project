

## Question 1 : Comparaison des architectures et fine-tuning

| Métrique | Baseline CNN | MobileNetV2 (fine-tuné) |
|---|---|---|
| Temps d'entraînement (s) | 180 | 320 |
| Test Accuracy (%) | 68 | 91 |
| Paire la plus confondue | roses ↔ tulips | roses ↔ tulips |

**Pourquoi fine-tuner seulement les dernières couches avec un petit learning rate ?**

Les premières couches contiennent des features générales qu'on garde, et le petit learning rate modifie les poids doucement pour ne pas détruire ce qui a été appris.

## Question 2 : Augmentation et pooling

**Pourquoi l'augmentation seulement sur le train ?**

L'augmentation sert à entraîner, tandis que la validation et le test doivent mesurer la performance sur des images réelles et non modifiées.

**Effet de GlobalAveragePooling2D par rapport à Flatten ?**

Il donne beaucoup moins de paramètres, donc un modèle plus petit et plus léger.

## Question 3 : Matrice de confusion et hors distribution

**Quelle espèce a la plus faible précision ou recall, et pourquoi ?**

Roses, parce qu'elle ressemble beaucoup aux tulips (couleurs et formes de pétales proches).

**Pourquoi la somme fait toujours 100 % sur des images non-fleurs ?**

Le softmax force la somme à 1 et le modèle ne connaît que 5 classes, donc il répartit toujours la probabilité entre elles.
