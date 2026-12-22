### A voir ou écouter ###

https://yakadata.com/podcast-les-pme-lia-histoires-vecues/
https://smartlink.ausha.co/dans-l-ombre/13-claude-confession-d-une-ia

### Mooc ###

https://openclassrooms.edu/fr/courses/8762541-definissez-la-politique-de-securite-de-votre-entreprise/8940735-formulez-les-objectifs-de-securite-alignes-avec-la-strategie-de-l-entreprise

https://lms.fun-mooc.fr/courses/course-v1:inria+41021+session01/

Cours SCRUM & Agilité

https://training.corporatemavericks.com/courses/Xp5WZaw8PwljMgOb/module/YJ5evQ20ywx68dKl/lesson/NxOpZowo8JzmjKqd

https://coach-agile.com/2026/01/managers-fears-oser-regarder-en-face-les-peurs-du-manager/?utm_source=corporatemavericks&utm_medium=avent&utm_campaign=avent2026

Calendrier de l'avent : https://corporatemavericks.com/calendrier-de-l-avent/?utm_source=sendfox&utm_medium=email&utm_campaign=nl_2026_12_retro&utm_content=calendrier


### IA ###
Compte Delos : https://app.delos.so/auth/sign-in?next=%2Fhome%2Fuser%2Fapp%2Fscribe%2Fid%2F165e5f86-b9e5-4cd4-9618-7086ae086f59

Ready to use agents :
https://app.mindstudio.ai/agents

https://freellmplayground.com/


Société : https://www.lamadeep.com/?lang=fr

### Jeu > Embrouille moi si tu peux ###

https://app.notion.com/p/Embrouille-moi-si-tu-peux-201bc47a1394807181dcdba79b72c6bb

---

##### Site identique à Pastebin :

https://www.justsendtext.xyz/

##### Mémo : lignes de commande :

```bash
free -h
```

```bash
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

```bash
ps -eo comm,rss --sort=-rss | head -15

```
---

## Vérif disques
Dans un terminal, exécute :

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINT

```

Tu devrais retrouver une présentation similaire à celle-ci :

```text
sda    120G  SH00R120GB
├─sda1 29.8G
├─sda5  3.6G
├─sda6 10.1G
├─sda7 34.2G
└─sda8 34.2G

sdb     28G  0M9AT00
└─sdb1  28G

```

Les noms peuvent changer selon le démarrage, mais les modèles permettent de reconnaître les disques.

Vérification complémentaire

```bash
sudo fdisk -l

```

Repère la ligne :

```text
Disk /dev/sda: 120 GiB

```

et vérifie qu'elle correspond bien au disque interne.

Vérification automatique du modèle


```bash
udevadm info --query=property --name=/dev/sda | grep -E 'ID_MODEL=|ID_SERIAL='

```

Tu dois retrouver le modèle de ton disque interne.

À retenir Dans ton cas, le disque interne est celui qui contient Windows 10, Windowsfx et BunsenLabs. Le disque Hitachi externe est celui de Ventoy.

---

#### Test à vide

**Busenlabs** =>

```yaml
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
MemTotal:        3954968 kB
MemAvailable:    3083028 kB
SwapTotal:             0 kB
SwapFree:              0 kB
free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       852Mi       1.9Gi       160Mi       1.5Gi       2.9Gi
Swap:             0B          0B          0B

```

**Antix** =>

```yaml
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
MemTotal:        3961168 kB
MemAvailable:    2591064 kB
SwapTotal:       3787772 kB
SwapFree:        3785980 kB
free -h
               total       utilisé      libre     partagé temp/cache   disponible
Mem:           3,8Gi       1,3Gi       1,1Gi       415Mi       2,1Gi       2,5Gi
Échange:       3,6Gi       1,8Mi       3,6Gi
```

##### Bilan

![](../Pasted_Images/bilan_tests.png)

|Mesure|BunsenLabs|antiX|
|---|---|---|
|RAM totale|3,8 Go|3,8 Go|
|RAM disponible|2,9 Go|2,5 Go|
|RAM utilisée (calcul approximatif)|0,9 Go|1,3 Go|
|Swap total|0|3,6 Go|
|Swap utilisé|0|1,8 Mo|

AntiX utilise une partition swap de 3,6 Go, tandis que BunsenLabs Live n'en utilise pas.

----
#### Sauvegarde configuration GRUB

Depuis ton ancien BunsenLabs Helium, ouvre un terminal et exécute :

```bash
mkdir -p ~/sauvegarde-grub
sudo cp -a /etc/default/grub ~/sauvegarde-grub/
sudo cp -a /etc/grub.d ~/sauvegarde-grub/
sudo cp -a /boot/grub ~/sauvegarde-grub/
```

Puis copie les sauvegardes dans ton répertoire personnel en donnant les droits nécessaires :

```bash
sudo chown -R "$USER":"$USER" ~/sauvegarde-grub
```

#### Sauvegarder le MBR du disque interne

```bash
sudo dd if=/dev/sda of=~/sauvegarde-grub/mbr-sda.img bs=512 count=1 status=progress
```

Cette commande sauvegarde les 512 premiers octets du disque, qui contiennent notamment le code d'amorçage et la table de partitions.

*Attention* : cette sauvegarde est une assurance, pas une méthode de restauration à utiliser aveuglément. Il ne faudra surtout pas réécrire les 512 octets sur le disque après installation sans examiner la situation.

#### Sauvegarder les informations des partitions

```bash
sudo fdisk -l > ~/sauvegarde-grub/partitions.txt
sudo blkid > ~/sauvegarde-grub/uuid.txt
```
Sauvegarder également la table des partitions :

```bash
sudo sfdisk --dump /dev/sda > ~/sauvegarde-grub/partitions-sda.txt
```

#### Copier la sauvegarde sur ton disque externe

Ton disque externe Hitachi contient Ventoy. Tu peux y créer un dossier `Sauvegarde_Dell` sur sa partition de données et y copier le dossier `sauvegarde-grub`.

Vérifie ensuite que les fichiers sont bien présents.

![](../Pasted_Images/backup.png)

#### Comment retrouver GRUB après installation ?

Si l'installation de Carbon remplace GRUB, nous pourrons normalement le réinstaller sur le MBR du disque interne, puis régénérer son menu.

Les commandes seront notamment :

```bash
sudo grub-install /dev/sda
sudo update-grub
```

Elles devront être exécutées depuis le nouveau système installé, après vérification des partitions et de la détection des autres systèmes. La documentation Debian confirme cette méthode pour un démarrage BIOS classique.

---

##### Installer la prise en charge exFAT

Depuis ton BunsenLabs Helium, ouvre un terminal et exécute :

```bash
sudo apt update
```

Puis :

```bash
sudo apt install exfat-fuse exfat-utils
```

Ces paquets fournissent la prise en charge exFAT sur Debian 9.

###### Débrancher et rebrancher le disque

Après installation :

1. Débranche ton disque Hitachi.
    
2. Rebranche-le.
    
3. Essaie d'ouvrir la partition Ventoy dans ton gestionnaire de fichiers.
    

Si tout fonctionne, tu devrais pouvoir accéder à `/media/lajoielu/Ventoy`.

###### Si le montage automatique échoue encore

```bash
sudo mkdir -p /mnt/ventoy
sudo mount -t exfat /dev/sdb1 /mnt/ventoy
```

Puis vérifie :

```bash
ls -lah /mnt/ventoy
```

**Remarque importante**

*Tu peux également installer les paquets exFAT sur ton ancien BunsenLabs uniquement pour accéder au disque externe.*

---

Sous **BunsenLabs** Carbon, voici la méthode pour modifier l'ordre du Grub

1. *Afficher les entrées actuelles de GRUB*

Ouvre un terminal et exécute :

```bash
grep -E "^menuentry " /boot/grub/grub.cfg
```

Tu verras les différents systèmes détectés :

- BunsenLabs Carbon
    
- Windows 10
    
- Windowsfx 10
    

2. *Modifier l'ordre de démarrage*

Ouvre le fichier de configuration :

```bash
sudo nano /etc/default/grub
```

Repère cette ligne :

```bash
GRUB_DEFAULT=0
```

Les numéros commencent à zéro :

|Valeur|Choix|
|---|---|
|`0`|Premier système|
|`1`|Deuxième système|
|`2`|Troisième système|

Par exemple, pour démarrer Windowsfx par défaut, si c'est la troisième entrée :

```bash
GRUB_DEFAULT=2
```

Tu peux également régler le délai d'affichage du menu :

```bash
GRUB_TIMEOUT=10
```

Cela laisse 10 secondes pour choisir un système.

3. *Enregistrer les modifications*

Dans Nano :

- `Ctrl + O` puis Entrée pour enregistrer.
    
- `Ctrl + X` pour quitter.
    

Puis exécute :

```bash
sudo update-grub
```

4. *Divers*

Petite astuce : tu peux aussi utiliser le nom exact d'une entrée GRUB plutôt que son numéro, ce qui évite les erreurs si l'ordre change.

Résultat de :

```bash
grep -E "^menuentry " /boot/grub/grub.cfg
```
---
#### Autre test

**LordOS** =>

```yaml
free -m
               total       utilisé      libre     partagé tamp/cache   disponible
Mem:            7586        1570        4775         390        1877        6016
Échange:        3792           0        3792
```

```yaml
free -h
               total       utilisé      libre     partagé tamp/cache   disponible
Mem:           7,4Gi       1,5Gi       4,7Gi       382Mi       1,8Gi       5,9Gi
Échange:       3,7Gi          0B       3,7Gi
```
