## Installation de Home Assistant
- Suivre la documentation officielle
- Décrire l'infrastructure que nous avions construite (cf repository stack)

## Installation du dépôt DomIoT 
> On suppose que le compte utilisé par le technicien est un compte avec les droits d'administration Home Assistant

Nous allons installer un dépôt DomIoT qui permet de répertorier dans le magasin d'addons l'ensemble des addons associés au projet DomIoT et faciliter leur installation.

Sur votre instance Home Assistant, rendez-vous dans `Settings` puis `Add-ons` comme indiqué sur la capture d'écran ci-dessous.

![image](https://github.com/user-attachments/assets/38e85809-48d8-4c2f-b9ca-ab27316fc96b)

Cliquez ensuite dans le bouton bleu `Add-on store` en bas à droite de l'interface. Dans le coin en haut à droite, cliquez sur les droits points verticaux et ensuite `Repositories`. Cela devrait ouvrir une pop-up permettant de renseigner l'url d'un dépôt.

Ajoutez donc le dépôt suivant :
```
https://github.com/Dom-IoT/addons
```

Une fois ajouté, fermez la pop-up et rechargez la page. L'ensemble des dépôts de DomIoT devrait être visible.

## Installation de l'addon _core_
Rendez vous dans le `Add-on store` puis installez l'addon `DomIoT - Core`. Une fois installé, cliquez sur `Show in sidebar` puis enfin sur `start`. Cela devrait démarrer l'addon. Une fois l'addon démarré, assurez-vous qu'un nouvel élément a été ajouté à la barre latérale (cf. illustration ci-dessous).

![image](https://github.com/user-attachments/assets/868c3d26-9d1a-410f-8c4a-7a02ebcd6e42)

## Installation des addons
- Copiez le hostname de l'addon core
- Renseignez le dans la configuration de chaque addon que vous installez.

## Création des utilisateurs
- Créez un utilisateur pour l'aidé
- Créez un utilisateur pour vous n'étant pas le compte propriétaire de la machine pouvant se connecter à distance.
- Crééz un utilisateur pour chaque aidant en contact avec la machine