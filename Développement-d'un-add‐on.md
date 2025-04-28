
# Contribution à un addon
- Chaque add-on étant implémenté différemment, il faudra consulter la documentation disponible dans le wiki du dépôt GitHub associé à chaque add-on.

# Création d'un addon
## Utilisation du template
Nous avons créé un [template](https://github.com/Dom-IoT/ha_addon) permettant d'accélerer la création d'un nouvel addon de l'écosystème DomIoT. Pour ce faire cliquez sur le bouton `Use this template` puis `Create a new repository`.

![image](https://github.com/user-attachments/assets/d7999377-1f08-4ae1-bdfc-dd2ef96b8b30)

Changez le propriétaire `Owner` du nouveau dépôt que vous êtes en train de créer et choisissez `DomIoT` pour intégrer cet addon à l'organisation GitHub. Le nom du dépôt devra suivre la convention suivante :

```
ha_<addon_name>
```

Clonez le dépôt alors créé sur votre machine et renommer le dossier `example_addon` en suivant le format suivant : 

```
domiot_<addon_name>
```

Modifiez dans le fichier `Makefile` la valeur de la variable `ADDON_NAME` avec <addon_name> et faites de même dans le fichier `config.yml` en modifiant la valeur du `slug` avec `domiot_<addon_name>`. 

Profitez-en pour modifier les champs suivants :

* `name` : le nom d'affichage de votre addon dans l'addon store
* `description` : la description de votre addon
* `panel_title` : le nom d'affichage dans la barre de navigation latérale

## Ajouter à l'addon à l'addon repository
Pour ajouter votre addon à l'addon repository, il faut utiliser la fonctionnalité de git, les submodules. Pour cela, vous devez modifier le .gitmodules et ajouter comme pour les autres addons les lignes suivantes : 

```
[submodule "ha_<nom de votre addon>"]
	path = ha_<nom de votre addon>
	url = https://github.com/Dom-IoT/ha_<nom de votre addon>
```

> [!NOTE] 
> A noter que le repository contient une branche `next` qui permet de tester les branches `develop` de chaque add-ons directement dans
> Home Assistant (cf. https://developers.home-assistant.io/docs/add-ons/presentation#offering-stable-and-canary-version). 

Pour cela, il faudra rajouter les lignes suivantes au `.gitmodules` :

```
[submodule "ha_<nom de votre addon>"]
	path = ha_<nom de votre addon>
	url = https://github.com/Dom-IoT/ha_<nom de votre addon>
        branch = develop
```

> [!WARNING] 
> Il faut par contre que le dépôt git contenant votre addon contienne une branche `develop`

## Utilisation d'une base de données
Si vous prévoyez d'utiliser une base de données pour votre addon, il convient de la placer dans le dossier `/data` du container. Ce dossier contient en autre les paramètres de votre addon (comme le nom de domaine associé à l'addon core par exemple (cf partie suivante)). Son contenu est sauvegardé automatiquement à chaque mise à jour d'Home Assistant et de l'addon en question, et est destiné au stockage persistent de données (donc une base de données a sa place dans ce dossier).

Voir https://developers.home-assistant.io/docs/add-ons/configuration/#add-on-script 

## Interfaçage avec l'addon _core_
L’add-on **Core** est l’élément central de l’architecture DomIoT. Il expose un endpoint que les autres addons de l’instance peuvent appeler pour vérifier le rôle attribué à un utilisateur accédant à l’interface ingress d’un add-on.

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

Il convient donc que chaque addon développé nécessitant d'afficher une vue pour chaque rôle DomIoT, récupère à chaque requête ces headers HTTP (ou à minima le header `X-Remote-User-Name` et envoie à l'addon core une requête API pour connaître le rôle DomIoT de l'utilisateur.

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