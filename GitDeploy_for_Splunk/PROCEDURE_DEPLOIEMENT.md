# 🚀 GitDeploy for Splunk - Procédure de Déploiement Complète

## Vue d'ensemble

Ce document décrit toutes les étapes pour déployer GitDeploy for Splunk chez un client, depuis la préparation du package jusqu'à la validation finale.

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW GLOBAL                               │
│                                                                   │
│  VENDEUR                          CLIENT                         │
│  ────────                         ──────                         │
│  1. Préparer le package      ───▶                                │
│  2. Générer la licence       ───▶ 3. Installer l'application    │
│                                   4. Configurer                  │
│                                   5. Activer la licence          │
│                                   6. Tester                      │
└─────────────────────────────────────────────────────────────────┘
```

---

# PARTIE 1 : PRÉPARATION (Vendeur - Une seule fois)

## 1.1 Structure initiale requise

```
gitdeploy_app/
├── bin/
│   ├── gitdeploy.py
│   ├── start_gitdeploy.sh
│   ├── license_generator_rsa.py    ← NE PAS LIVRER
│   ├── obfuscate_js.py             ← NE PAS LIVRER
│   └── keys/                        ← NE PAS LIVRER
│       ├── private_key.pem
│       └── public_key.pem
├── appserver/static/
│   ├── gitdeploy.js
│   ├── gitdeploy_config.js
│   └── license_validation.js       ← Version source (à obfusquer)
├── default/
│   ├── app.conf
│   └── data/ui/views/
│       ├── gitdeploy_dashboard.xml
│       └── gitdeploy_config.xml
├── static/
│   ├── appIcon.png
│   └── appIcon_2x.png
└── README.md
```

## 1.2 Générer les clés RSA (une seule fois)

```bash
cd /chemin/vers/gitdeploy_app/bin/

# Installer les dépendances Python
pip3 install cryptography

# Générer les clés RSA 4096 bits
python3 license_generator_rsa.py genkeys
```

**Résultat attendu :**
```
Génération d'une paire de clés RSA (4096 bits)...
✅ Clé privée sauvegardée: keys/private_key.pem
✅ Clé publique sauvegardée: keys/public_key.pem

⚠️  IMPORTANT: Gardez la clé privée SECRÈTE!
```

## 1.3 Intégrer la clé publique dans le JavaScript

```bash
# Afficher la clé publique formatée
python3 license_generator_rsa.py export-key
```

**Copier la sortie et remplacer dans `appserver/static/license_validation.js` :**

```javascript
// Ligne ~76 - Remplacer toute la section PUBLIC_KEY_PEM
const PUBLIC_KEY_PEM = `-----BEGIN PUBLIC KEY-----
VOTRE_CLE_PUBLIQUE_ICI
-----END PUBLIC KEY-----`;
```

## 1.4 Obfusquer le JavaScript

```bash
cd /chemin/vers/gitdeploy_app/

# Obfusquer
python3 bin/obfuscate_js.py appserver/static/license_validation.js \
                            appserver/static/license_validation.obfuscated.js

# Vérifier la syntaxe
node --check appserver/static/license_validation.obfuscated.js

# Remplacer l'original
mv appserver/static/license_validation.obfuscated.js \
   appserver/static/license_validation.js

echo "✅ JavaScript obfusqué"
```

## 1.5 Créer le package de distribution

Un `.spl` Splunk est exactement une archive `tar.gz` (même format que `.tgz`) : Splunk
reconnaît l'extension `.spl` pour l'installation via "Install app from file" dans Splunk
Web, ou `splunk install app <fichier>` en CLI. Renommer un `.tgz` en `.spl` suffit - inutile
de changer quoi que ce soit au contenu.

```bash
cd /chemin/vers/

# Créer un dossier temporaire pour le package
mkdir -p package_tmp/gitdeploy_app

# Copier les fichiers à distribuer (SANS les fichiers secrets)
cp -r gitdeploy_app/appserver package_tmp/gitdeploy_app/
cp -r gitdeploy_app/bin package_tmp/gitdeploy_app/
cp -r gitdeploy_app/default package_tmp/gitdeploy_app/
cp -r gitdeploy_app/static package_tmp/gitdeploy_app/
cp -r gitdeploy_app/metadata package_tmp/gitdeploy_app/
cp -r gitdeploy_app/systemd package_tmp/gitdeploy_app/
cp gitdeploy_app/README.md package_tmp/gitdeploy_app/

# Note: license_generator_rsa.py, obfuscate_js.py et keys/ vivent dans license_tools/,
# pas dans gitdeploy_app/ - ils ne sont jamais copiés ici, pas besoin de les exclure.

# Créer l'archive (.spl, directement utilisable via "Install app from file")
cd package_tmp
tar -czvf ../gitdeploy_app.spl gitdeploy_app/

# Nettoyer
cd ..
rm -rf package_tmp

echo "✅ Package créé: gitdeploy_app.spl"
```

---

# PARTIE 2 : GÉNÉRATION DE LICENCE (Vendeur - Pour chaque client)

## 2.1 Informations requises du client

Avant de générer la licence, obtenir du client :

| Information | Exemple | Comment l'obtenir |
|-------------|---------|-------------------|
| Nom de l'entreprise | Acme Corporation | Demander au client |
| Email contact | admin@acme.com | Demander au client |
| Hostname Splunk | splunk.acme.com | `hostname -f` sur le serveur Splunk |
| Type de licence | professional | Selon le contrat |

## 2.2 Générer la licence

```bash
cd /chemin/vers/gitdeploy_app/bin/

# Générer la licence
python3 license_generator_rsa.py quick "Acme Corporation" "admin@acme.com" "splunk.acme.com" professional
```

**Résultat :**
```
✅ Licence générée: licenses/license_splunk.acme.com_ABC123XYZ.lic
```

## 2.3 Vérifier la licence

```bash
python3 license_generator_rsa.py verify licenses/license_splunk.acme.com_ABC123XYZ.lic
```

## 2.4 Envoyer au client

Envoyer au client :
1. `gitdeploy_app.spl` (le package de l'application)
2. `license_splunk.acme.com_ABC123XYZ.lic` (la licence personnalisée)

---

# PARTIE 3 : INSTALLATION (Client - Serveur Splunk Source)

## 3.1 Prérequis

- Splunk Enterprise 8.x ou supérieur
- Python 3.7+
- Git installé (`yum install git` ou `apt install git`)
- Accès root ou utilisateur splunk

## 3.2 Extraire l'application

```bash
# Se connecter en tant que root ou splunk
sudo su - splunk

# Aller dans le dossier apps
cd /opt/splunk/etc/apps/

# Extraire l'archive
tar -xzvf /chemin/vers/gitdeploy_app.spl

# Vérifier
ls -la gitdeploy_app/
```

## 3.3 Configurer les permissions

```bash
# Définir le propriétaire
chown -R splunk:splunk /opt/splunk/etc/apps/gitdeploy_app

# Rendre les scripts exécutables
chmod +x /opt/splunk/etc/apps/gitdeploy_app/bin/*.sh
chmod +x /opt/splunk/etc/apps/gitdeploy_app/bin/*.py
```

## 3.4 Certificats SSL

Cette étape est maintenant **automatique** : au premier `start_gitdeploy.sh start` (voir
3.5), le script :
1. Réutilise un certificat déjà présent dans `local/certs/` s'il y en a un.
2. Sinon, réutilise automatiquement le certificat de Splunk Web lui-même
   (`$SPLUNK_HOME/etc/auth/splunkweb/cert.pem`/`privkey.pem`) s'il existe - rien à faire si
   Splunk Web a déjà un certificat valide (Let's Encrypt ou autre).
3. Sinon, génère un certificat auto-signé dans `local/certs/`.

Vous n'avez donc normalement rien à faire ici. Deux cas où le faire manuellement reste utile :

**Pour imposer un certificat Let's Encrypt/CA dédié à GitDeploy** (plutôt que de réutiliser
celui de Splunk Web ou un auto-signé) :

```bash
mkdir -p /opt/splunk/etc/apps/gitdeploy_app/local/certs/
cp /chemin/vers/fullchain.pem /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.crt
cp /chemin/vers/privkey.pem /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.key
chmod 600 /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.key
chown -R splunk:splunk /opt/splunk/etc/apps/gitdeploy_app/local/certs/
```

**Pour générer un auto-signé vous-même** (identique à ce que fait le script automatiquement) :

```bash
mkdir -p /opt/splunk/etc/apps/gitdeploy_app/local/certs
openssl req -x509 -newkey rsa:4096 \
  -keyout /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.key \
  -out /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.crt \
  -days 365 -nodes -subj "/CN=gitdeploy"
chmod 600 /opt/splunk/etc/apps/gitdeploy_app/local/certs/server.key
chown -R splunk:splunk /opt/splunk/etc/apps/gitdeploy_app/local/certs/
```

Dans les deux cas, placer un fichier dans `local/certs/` avant le premier démarrage a
priorité sur la génération/réutilisation automatique.

## 3.5 Démarrer le serveur GitDeploy for Splunk

```bash
cd /opt/splunk/etc/apps/gitdeploy_app/bin/

# Démarrer
./start_gitdeploy.sh start

# Vérifier le statut
./start_gitdeploy.sh status

# Voir les logs
tail -f /opt/splunk/var/log/splunk/gitdeploy.log
```

Au tout premier démarrage, s'il n'y a pas encore de token API configuré, le serveur en
génère un automatiquement et l'affiche dans les logs :
```bash
grep -A3 "No API token was configured" /opt/splunk/var/log/splunk/gitdeploy.log
```
C'est ce token qu'il faut saisir dans le champ "Token API" de la page Configuration du
dashboard avant de pouvoir y sauvegarder quoi que ce soit (voir PARTIE 5).

⚠️ `start_gitdeploy.sh` génère/réutilise un certificat automatiquement (voir 3.4) avant de
lancer `gitdeploy.py`. Le seul cas où le serveur démarre quand même en HTTP (pas d'erreur
bloquante) est si `openssl` n'est pas installé ou échoue sur la machine : regardez les logs
dans ce cas, et l'URL de l'API configurée côté navigateur doit alors être en `http://` et
non `https://` - sinon vous retombez sur l'erreur "connexion perdue"/clé publique déjà
rencontrée.

### 3.5bis Démarrage automatique au boot + relance en cas de crash (recommandé en prod)

`start_gitdeploy.sh start` lance un simple processus en arrière-plan avec un fichier PID :
rien ne le relance après un crash, rien ne le démarre après un redémarrage de la machine.
Pour une vraie persistance, utilisez le service systemd fourni
(`gitdeploy_app/systemd/gitdeploy.service`) :

```bash
cp /opt/splunk/etc/apps/gitdeploy_app/systemd/gitdeploy.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now gitdeploy
systemctl status gitdeploy
```

À partir de là, gérez le service avec `systemctl {start|stop|restart|status} gitdeploy`
(et `journalctl -u gitdeploy -f` pour les traces de démarrage) - plus besoin de
`start_gitdeploy.sh start/stop` directement, qui resterait un second processus non suivi
par systemd si vous l'utilisez en parallèle.

## 3.6 Ouvrir le firewall

```bash
# FirewallD (CentOS/RHEL)
sudo firewall-cmd --add-port=9999/tcp --permanent
sudo firewall-cmd --reload

# UFW (Ubuntu/Debian)
sudo ufw allow 9999/tcp
```

## 3.7 Redémarrer Splunk

```bash
/opt/splunk/bin/splunk restart
```

## 3.8 Vérifier l'installation

```bash
# Tester l'API
curl -k https://localhost:9999/health

# Réponse attendue:
# {"status": "ok", "version": "2.1.0", ...}
```

---

# PARTIE 4 : INSTALLATION SH DEPLOYER (Client - Optionnel)

*Uniquement si le client utilise un Search Head Cluster*

## 4.1 Sur le serveur SH Deployer

```bash
# Créer l'application
mkdir -p /opt/splunk/etc/apps/deployer_agent/bin
mkdir -p /opt/splunk/etc/apps/deployer_agent/local/certs
mkdir -p /opt/splunk/etc/apps/deployer_agent/systemd

# Copier les fichiers (fournis séparément)
cp deployer_agent.py /opt/splunk/etc/apps/deployer_agent/bin/
cp configure_deployer_credentials.py /opt/splunk/etc/apps/deployer_agent/bin/
cp start_deployer_agent.sh /opt/splunk/etc/apps/deployer_agent/bin/
cp deployer-agent.service /opt/splunk/etc/apps/deployer_agent/systemd/

# Permissions
chmod +x /opt/splunk/etc/apps/deployer_agent/bin/*.sh
chmod +x /opt/splunk/etc/apps/deployer_agent/bin/*.py
chown -R splunk:splunk /opt/splunk/etc/apps/deployer_agent
```

## 4.2 Token d'authentification

Depuis la v2.1, le token n'est plus codé en dur dans `deployer_agent.py` : il est généré
automatiquement et stocké dans `local/auth_token.txt` au tout premier démarrage de l'agent
(voir 4.5). Il n'y a rien à éditer dans le fichier `.py`.

Après le premier démarrage, récupérez le token généré :
```bash
cat /opt/splunk/etc/apps/deployer_agent/local/auth_token.txt
```
C'est cette valeur qu'il faut saisir comme "Token d'authentification" (deployer) côté
Configuration de `gitdeploy_app`.

## 4.3 Configurer le Captain et les identifiants Splunk

Le captain (`target_uri`) et les identifiants Splunk utilisés pour
`splunk apply shcluster-bundle` ne sont plus codés en dur non plus : utilisez le script
dédié, de façon interactive ou en ligne de commande :

```bash
cd /opt/splunk/etc/apps/deployer_agent/bin/
python3 configure_deployer_credentials.py --user admin --target https://IP_DU_CAPTAIN:8089
# (mot de passe demandé de façon interactive, jamais en argument en clair)
```

C'est optionnel : si vous préférez, le token GitDeploy peut aussi envoyer `auth_user`/
`auth_pass`/`target_uri` à chaque déploiement depuis la Configuration du dashboard plutôt
que de les stocker ici.

## 4.4 Générer les certificats

```bash
cd /opt/splunk/etc/apps/deployer_agent/bin/
./start_deployer_agent.sh gencerts
```

Optionnel : `start` (étape suivante) les génère automatiquement au premier lancement si
absents.

## 4.5 Démarrer l'agent

```bash
./start_deployer_agent.sh start

# Ouvrir le firewall
sudo firewall-cmd --add-port=9998/tcp --permanent
sudo firewall-cmd --reload
```

### 4.5bis Démarrage automatique au boot + relance en cas de crash (recommandé en prod)

Même limite que côté `gitdeploy_app` (3.5bis) : `start` seul ne survit ni à un crash ni à
un redémarrage. Service systemd fourni (`deployer_agent/systemd/deployer-agent.service`) :

```bash
cp /opt/splunk/etc/apps/deployer_agent/systemd/deployer-agent.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now deployer-agent
systemctl status deployer-agent
```

Gérez-le ensuite avec `systemctl {start|stop|restart|status} deployer-agent` et
`journalctl -u deployer-agent -f`.


## 4.6 Vérifier

```bash
curl -k https://localhost:9998/health
```

---

# PARTIE 5 : CONFIGURATION (Client)

## 5.1 Accéder à la page de configuration

Ouvrir dans le navigateur :
```
https://VOTRE_SPLUNK/en-US/app/gitdeploy_app/gitdeploy_config
```

## 5.2 Configurer l'API

| Champ | Valeur | Exemple |
|-------|--------|---------|
| URL de l'API | URL du serveur GitDeploy for Splunk | `https://splunk-api.acme.com` |
| Port | Port si accès direct | `9999` |
| Utiliser un proxy | Cocher si reverse proxy | ✅ |

**Règle simple :**
- Si accès via **IP** → Ne pas cocher proxy, port = 9999
- Si accès via **domaine** (proxy) → Cocher proxy, pas de port

## 5.3 Configurer le SH Deployer (si applicable)

| Champ | Valeur |
|-------|--------|
| Activer SH Deployer | ✅ |
| Adresse | `splunk-deployer.acme.com` ou `10.10.40.14` |
| Port | `9998` |
| Token | Le même que dans deployer_agent.py |
| Utiliser SSL | ✅ |

## 5.4 Sauvegarder

Cliquer sur **"Save Configuration"**

## 5.5 Tester les connexions

- Cliquer sur **"Test Connection"** pour l'API
- Cliquer sur **"Test Connection"** pour le SH Deployer

---

# PARTIE 6 : ACTIVATION DE LA LICENCE (Client)

## 6.1 Accéder au dashboard principal

```
https://VOTRE_SPLUNK/en-US/app/gitdeploy_app/gitdeploy_dashboard
```

## 6.2 Ouvrir le gestionnaire de licence

Cliquer sur le badge de licence en haut à droite (affiche "No License" ou "Trial")

## 6.3 Uploader la licence

1. Cliquer sur **"Upload License"**
2. Sélectionner le fichier `.lic` fourni
3. Attendre la validation

## 6.4 Vérifier l'activation

Le badge doit afficher :
- Type de licence (Professional, Enterprise, etc.)
- Date d'expiration
- Couleur verte = OK

---

# PARTIE 7 : TEST FINAL (Client)

## 7.1 Test de push Git

1. Sélectionner une application dans la liste
2. Configurer :
   - **Repository URL** : `https://github.com/user/repo.git`
   - **Branch** : `main`
   - **Token** : Token d'accès Git
   - **Commit Message** : "Test deployment"
3. Cliquer sur **"Deploy to Git"**
4. Vérifier le message de succès

## 7.2 Test de déploiement SH Cluster (si applicable)

1. Cocher **"Enable automatic deployment"**
2. (Optionnel) Sélectionner les apps à déployer
3. Entrer les credentials Splunk si nécessaire
4. Cliquer sur **"Deploy to Git"**
5. Vérifier les logs du deployer_agent

## 7.3 Vérifications finales

```bash
# Logs GitDeploy for Splunk
tail -50 /opt/splunk/var/log/splunk/gitdeploy.log

# Logs Deployer Agent (si applicable)
tail -50 /opt/splunk/var/log/splunk/deployer_agent.log

# Vérifier le repo Git
git clone https://github.com/user/repo.git /tmp/test-repo
ls -la /tmp/test-repo/apps/
```

---

# PARTIE 8 : CHECKLIST DE DÉPLOIEMENT

## Vendeur

- [ ] Clés RSA générées
- [ ] Clé publique intégrée dans license_validation.js
- [ ] JavaScript obfusqué
- [ ] Package créé (sans fichiers secrets)
- [ ] Licence client générée
- [ ] Licence vérifiée
- [ ] Package et licence envoyés au client

## Client - Serveur Source

- [ ] Application extraite dans /opt/splunk/etc/apps/
- [ ] Permissions configurées (splunk:splunk)
- [ ] Certificats SSL installés
- [ ] Serveur GitDeploy for Splunk démarré
- [ ] Firewall ouvert (9999)
- [ ] Splunk redémarré
- [ ] API accessible (curl /health)

## Client - SH Deployer (optionnel)

- [ ] deployer_agent installé
- [ ] Token configuré
- [ ] Captain configuré
- [ ] Certificats installés
- [ ] Agent démarré
- [ ] Firewall ouvert (9998)
- [ ] API accessible (curl /health)

## Client - Configuration

- [ ] Page de configuration accessible
- [ ] URL API configurée
- [ ] SH Deployer configuré (si applicable)
- [ ] Tests de connexion OK
- [ ] Configuration sauvegardée

## Client - Licence

- [ ] Dashboard accessible
- [ ] Licence uploadée
- [ ] Licence validée (badge vert)
- [ ] Type et expiration corrects

## Client - Tests

- [ ] Push Git fonctionnel
- [ ] Déploiement SH Cluster fonctionnel (si applicable)
- [ ] Logs sans erreurs

---

# ANNEXES

## A. Commandes utiles

```bash
# Statut GitDeploy for Splunk
/opt/splunk/etc/apps/gitdeploy_app/bin/start_gitdeploy.sh status

# Redémarrer GitDeploy for Splunk
/opt/splunk/etc/apps/gitdeploy_app/bin/start_gitdeploy.sh restart

# Logs en temps réel
tail -f /opt/splunk/var/log/splunk/gitdeploy.log

# Vider le cache Splunk (après modification JS/CSS)
rm -rf /opt/splunk/var/run/splunk/appserver/*
/opt/splunk/bin/splunk restart

# Tester l'API
curl -k https://localhost:9999/health
curl -k https://localhost:9999/license
```

## B. Ports utilisés

| Port | Service | Protocole |
|------|---------|-----------|
| 9999 | GitDeploy for Splunk API | HTTPS |
| 9998 | Deployer Agent | HTTPS |
| 8000 | Splunk Web | HTTPS |
| 8089 | Splunk API | HTTPS |

## C. Fichiers de configuration

| Fichier | Description |
|---------|-------------|
| `/opt/splunk/etc/apps/gitdeploy_app/local/config.json` | Configuration de l'app |
| `/opt/splunk/etc/apps/gitdeploy_app/local/license.lic` | Licence (copie serveur) |
| `/opt/splunk/etc/apps/gitdeploy_app/local/certs/` | Certificats SSL |

## D. Dépannage rapide

| Problème | Solution |
|----------|----------|
| "License system not loaded" | Vider cache + Ctrl+Shift+R |
| Erreur CORS | Vérifier URL API dans config |
| 401 Unauthorized (Deployer) | Vérifier token |
| Certificat invalide | Accepter le certificat dans le navigateur |
| Port non accessible | Vérifier firewall |
