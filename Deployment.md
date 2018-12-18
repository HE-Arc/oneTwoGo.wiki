# Installation du site sur un serveur Nginx
Pour un déploiement avec Nginx (Engin-X), nous avons effectuer les étapes suivantes

Si vous désirer déployer sur une autre machine le site, connecter vous à celle-ci (en SSH, par exemple)

```console
ssh poweruser@srvz-webapp.he-arc.ch -p 2258 # Dans notre cas
```
Il se peut que vous deviez accepter la connexion, taper *yes*

Cloner le repository dans le dossier du serveur web (en https c'est plus facile)

```console
git clone https://github.com/HE-Arc/oneTwoGo.git ~/www
```

Modifier la configuration serveur ngninx
```console
sudo nano ~/www/config/nginx.conf
```
Changer la racine du serveur pour /var/www/oneTwoGo/public

Création de la base de données
```console
cd ~/www/oneTwoGo
php artisan migrate:fresh --seed
```
Confirmer de nouveau avec *yes*, pour la migration et le seeding

Le seed va ajouter quelques thèmes et contraintes ainsi que quelques histoires.
A noter que les histoires seedé n'ont pas de contraintes affecté ni de date de poste.

Changer le proxy
```console
sudo nano ~/www/oneTwoGo/app/Http/Middleware/TrustProxies.php
```
Changer la ligne
```php
protected $proxies;
// par
protected $proxies = "*";
```

Mise à jours des packages
```console
composer update && composer install
```

# Pour mettre à jour le site
Normalement les étapes ci-dessous suffisent pour mettre le site à jour, sinon utiliser la procèdure ci-dessus
```console
git stash
git pull
git stash pop
composer update && composer install
php artisan migrate:fresh --seed # /!\ Pertes des données
```