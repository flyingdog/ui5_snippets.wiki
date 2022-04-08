Alors le blog, outre le fait qu’il utilise du codé déprécié, fait TRES TRES compliqué alors que c’est très simple. Pour ajouter un bouton à droite dans la barre du Launchpad, le code c’est ça :
![image](https://user-images.githubusercontent.com/173872/162397550-1d54bbd2-2db3-4640-8005-4b4e622b98ab.png)
Et c’est tout…
Cf. https://sapui5.hana.ondemand.com/1.71.4/#/api/sap.ushell.renderers.fiori2.Renderer/methods/addHeaderEndItem

Ensuite la question c’est : où met-on ce code ?

De 2 choses l’une :

Soit on veut que le bouton soit toujours là, y compris quand on est sur l’écran d’accueil du Launchpad et pas dans une app. C’est là qu’interviennent les plugins Launchpad (cf. le lien que je vous ai partagé pendant le meeting).
Soit le bouton n’est utile que dans le contexte d’une app. Dans ce cas c’est simple, il suffit que le code ci-dessus soit intégré au code de l’app. Vous verrez dans la doc ci-dessus que le 4ème paramètre de la méthode addHeaderEndItem fait que le bouton disparaît quand on sort de l’app. J’ai fait un test en intégrant le code ci-dessus à mon app « Move SO », et voici le résultat :
![image](https://user-images.githubusercontent.com/173872/162397632-d7c3f711-cfa0-4a3c-b3a6-118e37f35332.png)



Donc ce que je propose :

Intégrer la gestion de ce bouton dans com.amadeus.fiori.ppm.commons.controller.BaseController, que norrmalement tous nos contrôleurs étendent.
Créer 2 méthodes dans BaseController :
hasHelpPage : renvoie false par défaut, peut être surchagé pour renvoyer true
getHelpPageURL : renvoie l’URL de la page Neo à afficher quand on clique sur le bouton => doit être surchargé par tous les contrôleurs avec une help page
Ensuite il faut écrire un code dans attachRouteMatched de BaseController  qui :
En fonction de hasHelpPage va afficher ou cacher le bouton (au sein d’une même app on peut avoir des pages avec aide et des pages sans)
Implémente ce qui se passe quand on clique sur le bouton
 

Ca vous va ?

 

Manuel Lesiourd