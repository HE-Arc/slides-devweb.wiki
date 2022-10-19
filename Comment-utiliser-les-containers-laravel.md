# Prérequis

1. Clés publiques des membres du projet ajoutées sur Github
2. Container créé
3. Mail d'information reçu contenant : votre port, URL, etc...
4. Au minimum le projet par défaut de laravel fonctionnel

# Infos du container

- Image Docker : basée sur debian bullseye 11.5
- Nginx : 1.18.0
- PHP : 8.1
- Node.js : 16.17
- NPM : 8.15

# Connexion ssh au container

Connectez-vous en ssh avec l'utilisateur `laravel` avec la clé que vous avez ajoutée sur github et sur le port communiqué par email.

> Avant de vous connecter, vérifiez que votre clé ssh est ajoutée dans votre agent ssh local.

```sh
ssh -p<PORT> [laravel@157.26.64.211](mailto:laravel@157.26.64.211) 
```

# Récupération de votre projet

Vous pouvez cloner votre projet sur le serveur de déploiement dans le dossier `/home/laravel/project/` et utilisez idéalement SSH avec une clé de déploiement.

> Source pour générer et utiliser des clés de déploiement : https://docs.github.com/en/developers/overview/managing-deploy-keys#deploy-keys

## Problème de droits sur le dossier `project`

Il est possible que vous ayez des problèmes de droits sur le dossier `project`, si tel est le cas, c'est probablement que ce dossier appartient à l'utilisateur `root`.

Pour résoudre ce problème il suffit de changer les permissions sur ce dossier en utilisant :

```
# permet de modifier la propriété du dossier "project"
sudo chown laravel:www-data /home/laravel/project
```

# Nginx

Nginx est utilisé comme serveur web sur le container. La configuration se trouve dans `/etc/nginx/sites-enabled/default`

Configuration par défaut :
```nginx
server {
    listen 80;
    index index.php index.html;
    error_log  /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;
    root /var/www/public;
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass localhost:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }
    location / {
        try_files $uri $uri/ /index.php?$query_string;
        gzip_static on;
    }
}
```

> La configuration par défaut pointe vers `/var/www`.

Modifier (sudo) ce fichier pour faire pointer la configuration vers le dossier public de votre projet, par exemple `/home/laravel/project/MY_PROJECT/public`.

Si vous souhaitez ajouter un frontend séparé. Vous pouvez modifier ce fichier en conséquence en ajoutant par exemple : 

```nginx
location /app {
    root <WHEREMYFRONTENDIS>;
    index index.html index.php;
}
```

Si vous changez la configuration nginx, vous devrez redémarrer nginx avec `sudo service nginx restart`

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
    [URL::forceScheme('https'](https://github.com/HE-Arc/slides-devweb/wiki/Comment-utiliser-les-containers-laravel/:forceScheme('https'));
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