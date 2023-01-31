# Prérequis

1. Clés publiques des membres du projet ajoutées sur Github
2. Container créé
3. Mail d'information reçu contenant : votre port, URL, etc...
4. Au minimum le projet par défaut de Django et de Vue.js fonctionnels

# Infos du container

- Image Docker : Ubuntu 22.04.1 LTS
- Nginx : 1.18.0
- Gunicorn : 20.1.0
- Python : 3.10.6
- pip : 22.0.2
- Node.js : 18.13.0
- NPM : 8.15

# Connexion ssh au container

Connectez-vous en ssh sur le port communiqué par email et avec l'utilisateur `django` en utilisant la clé que vous avez ajoutée sur GitHub.

> Avant de vous connecter, vérifiez que votre clé ssh soit ajoutée dans votre agent ssh local.

```sh
ssh -p<PORT> laravel@157.26.64.211
```

# Récupération de votre projet

Vous pouvez cloner votre projet sur le serveur de déploiement dans le dossier `/home/django/project/`. Utilisez idéalement SSH avec une clé de déploiement.

> Source pour générer et utiliser des clés de déploiement : https://docs.github.com/en/developers/overview/managing-deploy-keys#deploy-keys

## Problème de droits sur le dossier `project`

Il est possible que vous ayez des problèmes de droits sur le dossier `project`, si tel est le cas, c'est probablement que ce dossier appartient à l'utilisateur `root`.

Pour résoudre ce problème il suffit de changer les permissions sur ce dossier en utilisant :

```
# permet de modifier la propriété du dossier "project"
sudo chown django:www-data /home/django/project
```

# Nginx

Nginx est utilisé comme serveur web sur le container. La configuration se trouve dans `/etc/nginx/sites-enabled/default`

Configuration par défaut :
**TODO** Mettre à jour la config
```nginx
# Django
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

# Vuejs
server {
    listen 81;
    server_name  _;
    root   /home/django/project/frontend/dist;
    location / {
        index  index.html;
        try_files $uri $uri/ index.html /index.html;
    }
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```

Dans votre projet vous avez un frontend et un backend, il faut donc avoir une configuration pour chaque partie. Dans ce chapitre nous allons devoir l'adapter pour que le frontend puisse fonctionner, la configuration du backend est déjà correct pour Nginx.

Vous devez donc ici adapter la configuration de Nginx afin de la faire pointer sur le dossier `dist`.

Dans Vue.js, le dossier `dist` peut être généré en exécutant :  
```
npm install
npm run build
```

Si vous changez la configuration Nginx, vous devrez redémarrer Nginx avec `sudo service nginx restart`.

# Gunicorn

Pour pouvoir déployer une app Python, Django dans notre cas, nous avons besoin d'un serveur WSGI (qui comprend le langage Python) et d'un serveur web (qui s'occupe de la communication entre client et serveur WSGI).

Dans notre cas Gunicorn joue le rôle du serveur WSGI et Nginx le role du serveur web. Il faudra donc faire attention à également redémarrer le service Gunicorn quand nous toucherons à des éléments de sa configuration.

Vous devez donc ici adapter la configuration de Gunicorn afin de la faire pointer sur le dossier de votre projet Django qui contient le fichier `settings.py`.

Si vous changez la configuration Gunicorn, vous devrez redémarrer Gunicorn avec `sudo systemctl restart gunicorn`.







**TODOOOOOOOOOOOOOOOOO**

# Dossiers sauvegardés

Les fichiers placés dans `/home/laravel/project` seront sauvegardés. Si vous faites des modifications sur la configuration Nginx, veillez à garder l'ancienne et la nouvelle version dans ce dossier.

⚠️⚠️⚠️⚠️

En cas de modification / recréation du container, **seul le contenu de ce dossier sera restauré** veillez à garder tout document important dans ce dossier

Il est également recommandé de placer votre projet dans ce dossier pour le maintenir sauvegardé.

Si vous avez besoin de sauvegarder ou restaurer la configuration Nginx, vous pouvez utiliser `cp` comme expliqué ci-dessous :  

## Sauvegarde de la configuration

Pour sauvegarder votre configuration nginx vous pouvez faire une copie dans le dossier backup

```sh
sudo cp /etc/nginx/sites-enabled/default /home/laravel/project/nginx-conf
```

## Restauration de la configuration

Si vous avez sauvegardé votre configuration, vous pouvez la restaurer avec

```sh
sudo cp /home/laravel/project/nginx-conf /etc/nginx/sites-enabled/default
```

# Connexion à la base de données

Dans le dossier `/root/config-mount` et `/root/secret-mount` vous trouverez vos identifiants de connexion à la base de données. Notamment `mysql-host`, `mysql-database`, `mysql-username`, `mysql-password` et `mysql-port`. Ceux-ci sont uniquement accessibles en root (sudo su).

Vous devrez utiliser ces données dans votre `.env` pour que laravel puisse se connecter à la base de données

# Accès à l'application

L'url de votre application est la suivante : `https://<PROJECT>.k8s.ing.he-arc.ch`

---

# Erreurs courantes

## Pas d'erreurs apparentes / page blanches

Mettre le paramètre `APP_DEBUG` du `.env` à `true` pour que Laravel vous renvoie davantage de détails sur les erreurs.

> **IMPORTANT** : Une fois votre déploiement réussi, remettez ce paramètre à `false`.

## Problèmes de droits avec laravel.log

Laravel affiche une page blanche ou certaines fonctionnalités ne fonctionnent pas correctement.

Cela est probablement dû au fait que Laravel n'a pas les droits suffisant pour accéder à certains fichiers sur le serveur, vous pouvez vérifier les droits sur les dossiers dans votre projet. Voici ce que vous devriez faire si jamais les mauvais droits seront appliqués aux dossiers :

```bash
# permet de modifier la propriété de tous les dossiers et fichiers du projet
sudo chown laravel:www-data -R /home/laravel/project/<my_project>

# permet de modifier les permissions de tous les dossiers et fichiers du projet
sudo chmod -R 770 /home/laravel/project/<my_project>

# permet de modifier les permissions de tous les dossiers et fichiers du dossier public
sudo chmod -R 775 /home/laravel/project/<my_project>/public
```

## Problèmes de mixed-content

Le site fonctionne en local, mais pas en prod / le site à des erreurs de mixed-content / seul la page d'accueil charge.

Le problème vient du fait que le serveur utilise du HTTPS, et Laravel n'est pas configuré pour utiliser du HTTPS sur toutes les requêtes. Pour résoudre le problème il faut éditer le fichier app/Providers/AppServiceProvider.php, en particulier la méthode boot et ajoutez-y le code suivant:

```bash
if (env('APP_ENV') === 'production') {
    URL::forceScheme('https');
}
```

N'oubliez pas d'inclure en début de fichier.

```bash
use Illuminate\Support\Facades\URL;
```

Pour ceux qui souhaitent plus de détails, voir https://shouts.dev/force-laravel-to-use-https-connection#step2

# Documentations d'étudiants

Si vous avez écrit de la documentation à propos de votre déploiement, sur le wiki de votre projet ou ailleurs, vous pouvez indiquer le lien de cette dernière ci-dessous :

- https://github.com/HE-Arc/Vapeur/wiki/Manuel-du-developpeur