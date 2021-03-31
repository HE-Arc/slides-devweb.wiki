# Intro

Bonjour à tous, j'ai donc comme convenu parcouru tous vos projets. En les parcourant j'ai décidé de regrouper toutes les infos pertinentes et de les partagés à vous tous. Le but est de vous donner quelques pistes qui permettront d'améliorer vos projets ou de corriger certaines choses. Je vous partagerais des "good practices", mais c'est à vous de voir lesquelles peuvent être appliqués à votre projet.

# Remarques / suggestions / conseils

## Général

### [Suggestion] Séparer les fichiers pour plus de clarté

De base Django vous fournit un fichier models, views, (serializers, viewsets pour les utilisateurs du Django REST Framework), etc. Ces fichiers peuvent être séparés en plusieurs afin de regrouper les éléments par fonctionnalités ou autrement. Mais évitez de mettre toutes les classes dans un seul fichier comme c'est le cas chez la quasi totalité d'entre vous. On vous apprend continuellement dans le dev à séparer correctement votre code en classes/méthodes/autres et là tout à coup Django fait autrement.  

Ce n'est pas entièrement votre faute, car Django vous propose cette architecture de base, il pour que vous puissiez rapidement commencer à codez. Mais plus votre projet grossit, plus il devient intéressant de séparer votre code pour qu'il soit plus clair et mieux architecturé. D'ailleurs dans Django il est également intéressant d'utiliser la notion d'apps. La plupart d'entre vous avez fait une seule app, peut être que vous pourriez séparer certaines choses dans 2 ou plus d'apps. Je vous laisse le soin de voir si ces propositions peuvent être intéressantes pour votre projet.

Si vous souhaitez séparer vos fichiers, voici une ressource qui pourrait vous aider : [how-to-split-views-into-multiple-files.html](https://simpleisbetterthancomplex.com/tutorial/2016/08/02/how-to-split-views-into-multiple-files.html)

## Plus

L'assistant précédent de ce cours avait fait un retour il y a 2 ans. Je vous invite à le lire afin de voir se qui pourrait être pertinent pour votre projet. Attention tout de même à ne pas appliquer tout se qui est dit sans réfléchir, certaines remarques ne prennent pas en compte le fait que vous utilisiez peut être un package (comme le Django REST Framework, que certains d'entre vous utilisent). Ayez un regard critique sur tout se que je vous ai dit plus haut et sur tout se qui est dit dans le document suivant.
[Django 2018 - 2019 | Feedback-Dom-projets-Django](https://github.com/HE-Arc/slides-devweb/wiki/Feedback-Dom-projets-Django)