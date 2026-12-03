# 🧩 Mémo : Récupérer un espace non alloué pour agrandir le disque C:

## 💡 Pourquoi on ne pouvait pas le faire directement ?
Dans l'outil *Gestion des disques* de Windows, il est impossible d'agrandir un disque (`C:`) si l'espace libre n'est pas **collé juste à sa droite**. 

Dans notre cas, la **partition de récupération Windows** (le petit bloc de 931 Mo qui sert à réparer le PC en cas de plantage) faisait barrage entre le disque `C:` et nos ~100 Go d'espace vide :

```text
[ Système EFI ]  [   Disque C:   ]  [ Récupération (le mur) ]  [ 100 Go vides ]
```

**La stratégie :** Désactiver temporairement cette petite partition, la supprimer pour casser le "mur", agrandir `C:` jusqu'au bout, puis reconstruire la partition de récupération tout à droite du disque.

---

## 🛠️ Les étapes pas à pas (via l'Invite de commandes en Administrateur)

### 1. Mettre en pause l'outil de réparation Windows (WinRE)
Avant de toucher à la partition de récupération, on demande à Windows de la mettre en sommeil pour éviter qu'il ne bloque l'opération ou ne perde ses fichiers de secours.

```cmd
reagentc /info
```
> *Permet de vérifier que l'outil est actif et de repérer le numéro exact de la partition (dans notre cas, c'était la **partition 4**).*

```cmd
reagentc /disable
```
> *Met l'outil de récupération en pause. Windows rapatriera temporairement les fichiers de secours sur le disque C:.*

---

### 2. Supprimer l'ancienne partition qui bloquait le passage
On lance **Diskpart**, l'outil en ligne de commande de Windows qui gère les disques durs sans restrictions graphiques.

```cmd
diskpart
select disk 0
list partition
```
> *On sélectionne le disque principal (`disk 0`) et on affiche ses morceaux (`list partition`) pour être sûr à 100 % de ne pas se tromper de cible.*

```cmd
select partition 4
delete partition override
```
> *On sélectionne la partition de récupération de 931 Mo et on force sa suppression (`override` sert à passer outre la protection de Windows). Le passage est maintenant libre !*

---

### 3. Agrandir C: et garder une petite place à la fin
Maintenant que l'espace vide est collé à `C:`, on lui fait tout absorber, puis on lui reprend juste **1000 Mo (1 Go)** tout au bout pour reconstruire notre partition de secours.

```cmd
select volume C
extend
shrink desired=1000
```
> *`extend` fusionne tout l'espace libre dans C:. `shrink desired=1000` découpe proprement 1 Go vide tout à droite du disque.*

---

### 4. Reconstruire une partition de récupération toute neuve
Dans le 1 Go qu'on vient de mettre de côté à la fin du disque, on recrée une partition propre et on lui donne l'étiquette officielle pour que Windows la reconnaisse comme sa zone de secours (et la cache dans l'Explorateur de fichiers).

```cmd
create partition primary
format quick fs=ntfs label="Recovery"
set id="de94bba4-06d1-4d40-a16a-bfd50179d6ac"
gpt attributes=0x8000000000000001
exit
```
> * *`create` & `format` : Crée et formate le petit espace en NTFS.*
> * *`set id` & `gpt attributes` : Codes techniques qui disent à Windows « Ceci est une partition système de récupération cachée, n'y touche pas ».*
> * *`exit` : Quitte Diskpart.*

---

### 5. Réactiver l'outil de réparation Windows
Il ne reste plus qu'à réveiller l'outil de secours pour qu'il vienne s'installer dans sa toute nouvelle maison tout à droite du disque.

```cmd
reagentc /enable
reagentc /info
```
> *Le statut repasse sur `Enabled` et pointe désormais vers la nouvelle partition en fin de disque. Mission accomplie !*

---

## 🎉 Résultat final
```text
[ Système EFI ]  [        Disque C: (+100 Go)        ]  [ Récupération (1 Go) ]
```