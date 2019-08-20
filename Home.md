Exemple d'utilisation d'un script (HideYammerThread)

1. Télécharger Tampermonkey à l'adresse suivante : https://tampermonkey.net/

2. Dans le menu de l'extension, cliquer sur "Ajouter un nouveau script..."

![](https://drive.google.com/open?id=18XnUKwfEnX7tS0XVTHobw-aidloP_5Ir)

3. Copier le code (https://github.com/gregoryflamant/tampermonkey-scripts/blob/master/HideYammerThreads.js) dans le nouveau script tampermonkey.

4. Modifier la ligne de configuration @ match pour l'adapter à votre contexte. Remplacer {MyOrganization} par le nom de votre organisation.

     // @ match https://www.yammer.com/{MyOrganization}/

5. Modifier la variable excludedThreads pour y ajouter les noms de groupe que vous souhaitez exclure.

6. Cliquer sur Fichier -> Enregistrer

7. S'assurer que le script est bien activé lorsque vous êtes sur votre page Yammer

![](https://drive.google.com/open?id=1vBcZ_HeeHUfeqmZzATv1A3wOsk5y-A62)