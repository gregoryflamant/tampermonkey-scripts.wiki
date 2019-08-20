# Quelle est l'utilité de ces scripts ?
* **HideYammerThreads** : Il n'est pour le moment pas possible de cacher des publications sur Yammer. Ce script permet de cacher les publications que vous ne souhaitez pas voir apparaître.

* **MoarSecrets** : Déroule automatiquement la liste des secrets d'un Azure KeyVault. Ajoute également un champ de recherche (la recherche n'inclut pas les espaces pour le moment).


# Exemple d'utilisation d'un script (HideYammerThread)

1. Télécharger Tampermonkey à l'adresse suivante : https://tampermonkey.net/

2. Dans le menu de l'extension, cliquer sur "Ajouter un nouveau script..."

![](https://drive.google.com/file/d/18XnUKwfEnX7tS0XVTHobw-aidloP_5Ir/view?usp=sharing)

3. Copier le code (https://github.com/gregoryflamant/tampermonkey-scripts/blob/master/HideYammerThreads.js) dans le nouveau script tampermonkey.

4. Modifier la ligne de configuration @ match pour l'adapter à votre contexte. Remplacer {MyOrganization} par le nom de votre organisation.

     // @ match https://www.yammer.com/{MyOrganization}/

5. Modifier la variable excludedThreads pour y ajouter les noms de groupe que vous souhaitez exclure.

6. Cliquer sur Fichier -> Enregistrer

7. S'assurer que le script est bien activé lorsque vous êtes sur votre page Yammer

![](https://drive.google.com/file/d/1vBcZ_HeeHUfeqmZzATv1A3wOsk5y-A62/view?usp=sharing)