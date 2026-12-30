# Site vitrine, rénovation sur mesure

Une seule page : `index.html`, avec ses photos dans `photos/` et sa police dans `polices/`. Les pages du dossier `photo/` donnent un aperçu quand on envoie une photo précise dans un message.

Les informations de l'entreprise se remplissent dans `index.html`, dans le bloc `ENTREPRISE` à la fin du fichier.

Un lien peut porter le prénom de la personne qui l'envoie : `…/renovation/#de=Prénom` affiche « Prénom vous a parlé de lui. »

Les demandes du formulaire arrivent dans une feuille Google par un script Apps Script : son lien se met à la ligne `demandes` du même bloc.

La version précédente du site est gardée dans la branche `version-1`.
