Plan : 

Distribution shift : Covariate shift, semantic shift pas Semantic shift. On fait Covariate shift sur des images. 
- Expliquer pourquoi on fait que Covariate shift, sematic shift trop long et trop compliqué à trouver sur iternet deaja fait
- Expliquer pourquoi CIFAR-10
- Comparaison SSL et SL sur des données de test (images, covariate)
- En quoi SSL est mieux en terme de résultat, detailler théroqieuement ce qui se passe 
- Même modèle de base, lequel ? Et pq lui ? Son archtiecture 
- Prendre modèle pre entraîné SSL de base avec les infos (loss, algo d'optimisation = à detailler dans le rapport)
- Savoir parler du papier (References)


Infos méthodes d'entraînement SSL et SL : 

Un ResNet se découpe en deux parties :
L'encodeur (le gros du réseau) : il transforme l'image en un vecteur de nombres, qui résume ce qu'il y a dedans.
La tête de classification (une petite couche à la fin) : elle prend ce vecteur et décide "chat" ou "chien".
Version supervisé : 
On entraîne tout (encodeur + tête) avec les étiquettes. L'erreur "tu as dit chien, c'était un chat" corrige le réseau.

Version SSL (SimCLR) :
On entraîne l'encodeur seul, sans étiquettes :
On prend une image, on en fait deux versions déformées (recadrage, couleurs changées, flou...).
On passe les deux dans le ResNet.
On lui donne un objectif : "les deux vecteurs obtenus doivent être proches, et loin de ceux des autres images".


L'avantage de prendre ResNet : 

Les raisons de choisir ResNet
C'est le standard. La grande majorité des articles sur le SSL (SimCLR, MoCo, BYOL...) utilisent un ResNet. Si vous l'utilisez aussi, vous pouvez comparer vos résultats avec ceux de la littérature.
Il est petit et rapide (surtout ResNet-18), donc faisable sur Colab.
Il est fiable. Il s'entraîne sans trop de réglages compliqués, ce qui évite de perdre du temps à déboguer.
Le code existe partout : PyTorch le fournit directement (torchvision.models.resnet18), et il y a plein d'implémentations de SimCLR qui l'utilisent.




Refrences:
https://arxiv.org/pdf/2206.08871


Action tracker : 

- Trouver un modèle pré entraîné pour un SSl et un SL
- Méthode de sorte à avoir un SL et un SSL 
- Entrainer les deux avec des données pas bruitées puis comparer les résultats de test pour chaque modèle avec des données de test pas bruitées et bruitées; permet de tester la robustesse de l'SSL. Performance qui diminue ou pas. On le fait avec les données CIFAR-10. 
- Evaluer, analyser la robustesse, l'accuracy de chaque modèle. 