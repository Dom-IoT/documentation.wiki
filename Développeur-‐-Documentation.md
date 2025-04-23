## Installer
## Contribution à un addon
- Chaque add-on étant implémenté différemment, il faudra consulter la documentation disponible dans le wiki du dépôt GitHub associé à chaque add-on.

## Création d'un addon
- Utilisation du template Dom-IoT/ha_addon

### Interfaçage avec l'addon _core_
L’add-on **Core** est l’élément central de l’architecture DomIoT. Il expose un endpoint que les autres add-ons de l’instance peuvent appeler pour vérifier le rôle attribué à un utilisateur accédant à l’interface ingress d’un add-on.

```
GET /api/users/{username}
```

Il retourne alors une structure du type :

```json
{"username": "admin", "name": "Admin", "is_owner": true, "is_active": false, "local_only": false, "groups-ids": null, "domiot_role": "zero"}
```

Les addons de Home Assistant fonctionnant de manière sous-jacente avec des containers dockers, nous devons connaître le nom de domaine pour pouvoir nous adresser à l'addon core. Chaque addon de l'écosystème DomIoT devra alors proposer comme option configurable par l'utilisateur, le nom de domaine de l'addon core.

Le nom de domaine est accessible en se rendant sur la page de l'addon core (voir capture d'écran).

![Screenshot 2025-04-23 at 11-19-16 Home Assistant](https://github.com/user-attachments/assets/ab311a70-fd30-426c-b4ea-e6d9d7af3eee)

Quand un addon est accédé depuis l'ingress du superviseur, l'utilisateur est authentifié par le superviseur grâce à son token de session. Le superviseur joue le rôle de proxy entre l'utilisateur et l'addon et ajoute quelques headers HTTP à chaque requête faite identifiant l'utilisateur :

|       **Header name**        |               **Description**               |
|:----------------------------:|:-------------------------------------------:|
| `X-Remote-User-Id`           | ID of the authenticated Home Assistant user |
| `X-Remote-User-Name`         | The username of the authenticated user      |
| `X-Remote-User-Display-Name` | The display name of the authenticated user  |

Il convient donc que chaque addon développé nécessitant d'afficher une vue pour chaque rôle DomIoT, récupère à chaque requête ces headers HTTP (ou à minima le header `X-Remote-User-Name` et envoi à l'addon core une requête API pour connaître le rôle DomIoT de l'utilisateur.

L'addon core possède également une interface qui récupère et synchronise dans une base de données l'ensemble des utilisateurs de Home Assistant et permettant d'affecter à chacun un rôle DomIoT. 

## Mettre à jour le repository des addons
Mettre à jour les extensions disponibles via Home Assistant se fait directement depuis le [repository](https://github.com/Dom-IoT/addons). Ce repository utilise une fonctionnalité avancée de Git appelée `submodules` (ou sous-modules), qui permet d'inclure d'autres dépôts Git à l'intérieur d’un projet principal.

Si vous ne l'avez pas encore fait, clonez le dépôt sur votre machine avec la commande suivante :

```sh
git clone git@github.com:Dom-IoT/addons.git repository
```
Une fois le clonage réalisé, accédez au dossier

```sh
cd repository
```

Pour récupérer les dernières modifications pour chaque addon, vous pouvez lancer la commande suivante :

```sh
git submodule update --remote --merge
```

Enregistrez les mises à jour :
```sh
git commit -am "Mise à jour des addons"
```

Enfin, envoyez les modifications sur GitHub :

```sh
git push
```