##### Lignes de commande :

```bash
free -h
```

```bash
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

```bash
ps -eo comm,rss --sort=-rss | head -15

```
## Vérif disques
Dans un terminal, exécute :
bash

lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINT

Tu devrais retrouver une présentation similaire à celle-ci :
text

sda    120G  SH00R120GB
├─sda1 29.8G
├─sda5  3.6G
├─sda6 10.1G
├─sda7 34.2G
└─sda8 34.2G

sdb     28G  0M9AT00
└─sdb1  28G

Les noms peuvent changer selon le démarrage, mais les modèles permettent de reconnaître les disques.
2. Vérification complémentaire

Exécute également :
bash

sudo fdisk -l

Repère la ligne :
text

Disk /dev/sda: 120 GiB

et vérifie qu'elle correspond bien au disque interne.
3. Vérification automatique du modèle

Tu peux aussi utiliser :
bash

udevadm info --query=property --name=/dev/sda | grep -E 'ID_MODEL=|ID_SERIAL='

Tu dois retrouver le modèle de ton disque interne.

À retenir Dans ton cas, le disque interne est celui qui contient Windows 10, Windowsfx et BunsenLabs. Le disque Hitachi externe est celui de Ventoy.

Mon conseil : envoie-moi le résultat de la première commande avant d'exécuter dd. Je confirmerai avec toi que /dev/sda est bien le bon disque.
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
