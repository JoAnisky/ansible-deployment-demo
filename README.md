# Récap — Déploiement automatisé LAMP avec Vagrant + Ansible

## Objectif

Provisionner automatiquement une machine virtuelle avec une stack LAMP (Linux, Apache, MariaDB, PHP) en utilisant uniquement des outils open source, dans une approche **Infrastructure as Code (IaC)**.

---

## Stack utilisée

| Outil | Rôle | Open source |
|---|---|---|
| **VirtualBox** | Hyperviseur — crée et fait tourner la VM | ✅ GPL v2 |
| **Vagrant** | Pilote VirtualBox via un fichier de config | ✅ MIT |
| **Ansible** | Provisioning — installe et configure le serveur | ✅ GPL v3 |

### VirtualBox vs Vagrant — quelle différence ?

- **VirtualBox** est le moteur : c'est lui qui crée réellement la VM et la fait tourner.
- **Vagrant** est le pilote : il décrit la VM dans un fichier (`Vagrantfile`) et donne des ordres à VirtualBox.

Analogie Docker : VirtualBox = Docker Engine, Vagrant = Docker Compose.

Sans Vagrant, on pourrait créer la VM à la main via l'interface graphique de VirtualBox. Avec Vagrant, tout est décrit en code et reproductible avec `vagrant up`.

---

## Structure du projet

```
lamp-provisioning/
├── Vagrantfile                          ← description de la VM
├── vault_pass.txt                       ← mot de passe vault (exclu du git)
├── .gitignore
└── ansible/
    ├── playbook.yml                     ← point d'entrée Ansible
    ├── group_vars/
    │   └── all/
    │       ├── main.yml                 ← variables non sensibles
    │       └── vault.yml                ← variables sensibles (chiffrées)
    └── roles/
        ├── apache/
        │   ├── tasks/main.yml
        │   ├── templates/index.php.j2
        │   └── handlers/main.yml
        ├── php/
        │   └── tasks/main.yml
        └── mariadb/
            └── tasks/main.yml
```

---

## Concepts clés

### 1. `ansible_local` — Ansible dans la VM

Vagrant propose deux modes pour utiliser Ansible :
- `ansible` — Ansible tourne sur la machine hôte (Windows/Mac/Linux)
- `ansible_local` — Ansible est installé **dans la VM** et tourne dedans

On utilise `ansible_local` car Ansible ne supporte pas nativement Windows comme machine de contrôle. C'est aussi plus propre : aucune dépendance sur le host.

```ruby
config.vm.provision "ansible_local" do |ansible|
  ansible.provisioning_path   = "/vagrant/ansible"
  ansible.playbook            = "playbook.yml"
  ansible.install             = true   # Vagrant installe Ansible dans la VM
  ansible.vault_password_file = "/home/vagrant/vault_pass.txt"
  ansible.verbose             = "v"
end
```

---

### 2. Les rôles Ansible

Un rôle est une unité de configuration réutilisable et isolée. Chaque rôle gère un composant (Apache, PHP, MariaDB) avec ses propres fichiers de tasks, templates, handlers, et variables.

```yaml
# playbook.yml
- hosts: all
  become: true        # équivalent de sudo
  vars_files:
    - group_vars/all/main.yml
    - group_vars/all/vault.yml
  roles:
    - apache
    - php
    - mariadb
```

---

### 3. Les templates Jinja2 (`.j2`)

Un fichier `.j2` est un template que Ansible traite avant de le copier dans la VM. Les variables entre `{{ }}` sont remplacées par leurs valeurs au moment du déploiement.

```php
// index.php.j2
$db   = "{{ db_name }}";      // → lamp_db
$user = "{{ db_user }}";      // → lamp_user
$pass = "{{ db_password }}";  // → lamp_password (déchiffré depuis vault)
```

La task qui déploie le template :
```yaml
- name: Déployer la page PHP de test
  template:
    src: index.php.j2
    dest: /var/www/html/index.php
    owner: www-data
    group: www-data
    mode: "0644"
  notify: Redémarrer Apache
```

---

### 4. Les variables et `group_vars`

Les variables sont centralisées dans `group_vars/all/` — Ansible les charge automatiquement pour tous les hosts.

On sépare les variables en deux fichiers :

```yaml
# group_vars/all/main.yml — valeurs non sensibles, commitables
db_name: lamp_db
db_user: lamp_user
```

```yaml
# group_vars/all/vault.yml — valeurs sensibles, chiffrées
db_password: lamp_password
```

> **Pourquoi un dossier `all/` plutôt qu'un fichier `all.yml` ?**
> Quand `group_vars/all` est un **dossier**, Ansible charge automatiquement **tous** les fichiers qu'il contient. C'est ce qui permet de séparer `main.yml` et `vault.yml` tout en ayant les deux chargés ensemble.
> Avec un simple `all.yml`, Ansible ne charge qu'un seul fichier.

---

### 5. Ansible Vault — chiffrement des secrets

Ansible Vault permet de chiffrer un fichier YAML pour que les secrets ne soient jamais visibles en clair dans le dépôt git.

```bash
# Chiffrer le fichier
ansible-vault encrypt ansible/group_vars/all/vault.yml

# Vérifier le contenu (déchiffré à la volée)
ansible-vault view ansible/group_vars/all/vault.yml --vault-password-file=vault_pass.txt
```

Le fichier chiffré ressemble à :
```
$ANSIBLE_VAULT;1.1;AES256
35356339613132343232363639316330...
```

#### Pourquoi `vault_pass.txt` en dehors de git ?

Le chiffrement Vault fonctionne comme un cadenas et une clé :
- `vault.yml` = le cadenas (chiffré, commitable)
- `vault_pass.txt` = la clé (en clair, **jamais commitable**)

Sans la clé, le cadenas est inutile — et inversement. La clé doit donc exister quelque part sur la machine qui exécute Ansible, mais ne doit jamais aller sur git.

C'est pourquoi on l'ajoute dans `.gitignore` :
```
vault_pass.txt
```

#### Problème rencontré — fichier sur NTFS

Comme le projet est sur un filesystem Windows (NTFS) monté dans WSL via `/vagrant`, les permissions Unix (`chmod`) n'ont pas d'effet. Ansible interprétait `vault_pass.txt` comme un script exécutable et essayait de le lancer au lieu de le lire.

**Solution :** copier le fichier manuellement dans la VM avec les bonnes permissions :
```bash
vagrant ssh
cp /vagrant/vault_pass.txt ~/vault_pass.txt
chmod 600 ~/vault_pass.txt
```

Et pointer vers ce chemin dans le Vagrantfile :
```ruby
ansible.vault_password_file = "/home/vagrant/vault_pass.txt"
```

> **Limite de cette approche :** à chaque `vagrant destroy && vagrant up`, il faut recopier le fichier manuellement dans la VM. Pour automatiser ça proprement, il faudrait une provision shell qui écrit le fichier depuis une variable d'environnement — mais ça dépasse le scope de cette démo.

---

### 6. Les handlers

Un handler est une task spéciale qui ne s'exécute que si elle est **déclenchée** par un `notify`, et **une seule fois** en fin de play, peu importe combien de tasks l'ont déclenchée.

C'est idéal pour redémarrer Apache : inutile de le redémarrer après chaque task, seulement quand quelque chose a réellement changé.

```yaml
# roles/apache/handlers/main.yml
- name: Redémarrer Apache
  service:
    name: apache2
    state: restarted
```

```yaml
# Dans une task
- name: Déployer la page PHP de test
  template:
    ...
  notify: Redémarrer Apache   # déclenche le handler SI changed=1
```

Dans le PLAY RECAP, si aucune task ne change, le handler ne s'exécute pas (`changed=0`). Il n'apparaît dans la sortie que quand il est réellement déclenché :

```
RUNNING HANDLER [apache : Redémarrer Apache] → changed=1
```

---

## Commandes utiles

```bash
vagrant up              # créer et provisionner la VM
vagrant provision       # re-provisionner sans recréer la VM
vagrant ssh             # se connecter à la VM
vagrant halt            # éteindre la VM
vagrant destroy -f      # supprimer la VM complètement
vagrant status          # voir l'état de la VM
```

---

## Accès à la stack

| Service | URL / commande |
|---|---|
| Page PHP de test | http://192.168.56.10 |
| SSH dans la VM | `vagrant ssh` |
| MariaDB | `mysql -u lamp_user -plamp_password lamp_db` |

## En contexte réel

**Vagrant disparaît, Ansible reste.**

Vagrant est un outil de développement local — il n'a pas sa place en production.
En contexte réel, le serveur (VPS, bare metal, cloud) existe déjà, et c'est Ansible seul qui s'en charge.

### Ce que ça change concrètement

On crée un fichier `inventory.ini` qui liste les serveurs cibles :

```ini
[webservers]
mon-serveur.example.com ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

[webservers:vars]
ansible_become=true
```

Et on lance directement :

```bash
ansible-playbook -i inventory.ini ansible/playbook.yml --vault-password-file=vault_pass.txt
```

Ansible se connecte en SSH au serveur et joue le même playbook — exactement comme Vagrant le fait dans la VM locale, mais sur un vrai serveur distant.

### Workflow

```
Développement local            Production
──────────────────────         ──────────────────────────────
Vagrant + Ansible              Ansible seul
  └── VM locale          →       └── VPS / cloud / bare metal
  └── tester le playbook         └── même playbook, vrai serveur
```

On développe et teste le playbook en local avec Vagrant.
Une fois validé, on le joue sur le vrai serveur — **le même code tourne partout**.
C'est l'intérêt de l'approche IaC.

### Aller plus loin — CI/CD

En entreprise, Ansible s'intègre dans une pipeline CI/CD :

```
git push → Jenkins / GitLab CI → ansible-playbook → serveur de prod
```

Cela donne un déploiement entièrement automatisé à chaque push sur la branche principale —
le même principe que le pipeline Jenkins/Kubernetes, appliqué ici à la configuration serveur.