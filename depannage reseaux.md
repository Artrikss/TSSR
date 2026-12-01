# 🛠️ Dépannage Réseau (Troubleshoot IP)

## 1. Méthodologie de dépannage

### Les 7 étapes de la démarche
1. **Recueillir :** Que constate l'utilisateur ? Depuis quand ? Qu'est-ce qui a changé ?
2. **Délimiter :** Un poste, un service, ou tout le monde ? Reproductible ? Y a-t-il un poste témoin ?
3. **Hypothèses :** Quelles couches OSI expliquent le symptôme ? Lesquelles tester en priorité ?
4. **Tester :** *Un test = une question = une commande.* Toujours noter le résultat.
5. **Corriger :** Un seul changement à la fois, noter l'état initial, rendre la configuration persistante.
6. **Vérifier :** Le symptôme a disparu ? Rien d'autre n'est cassé ? L'utilisateur confirme ?
7. **Documenter :** Symptôme, tests effectués, cause, action, vérification et durée (carnet de diagnostic / ticket).

### Approche par le modèle OSI
* **Test réussi à la couche $n$ :** Les couches $1$ à $n$ fonctionnent pour ce chemin et ce service. On n'y revient pas.
* **Test raté à la couche $n$ :** La cause se situe à la couche $n$ ou en dessous. Inutile de chercher plus haut.
* **Règle de formulation (pour le ticket) :** *"L1 à L3 validées jusqu'à la passerelle, échec au-delà."*

### Choisir sa méthode de diagnostic
| Méthode | Quand l'utiliser ? | Principe |
| :--- | :--- | :--- |
| **Ascendante** | Rien ne fonctionne (coupure réseau ou matérielle globale). | Partir des couches basses (L1) et remonter test par test. |
| **Descendante** | Une application ou un site précis ne répond pas, le reste fonctionne. | Tester directement les couches hautes (L7, L6...). |
| **Diviser pour régner** | Cause indéterminée. | Partir du milieu (souvent L3 avec `ping`) et orienter les tests selon le résultat. |

---

## 2. Échelle de diagnostic par couche OSI

| Couche | Question clé | Commandes (Windows / Linux) | Succès | Échec (Causes probables) |
| :--- | :--- | :--- | :--- | :--- |
| **L1 Physique** | La carte est-elle active et reliée ? | **Win :** `ncpa.cpl`, `Get-NetAdapter`<br>**Lin :** `ip link` (`UP` / `NO-CARRIER`) | Carte active | Carte désactivée, câble débranché, mauvais réseau virtuel. |
| **L2 Liaison** | Est-ce que je vois mes voisins directs ? | **Win :** `arp -a` (après un ping)<br>**Lin :** `ip neigh` | La passerelle a une MAC dans la table | *Who has* sans réponse : mauvais VLAN ou masque, hôte absent. |
| **L3 Réseau** | Ai-je une IP, une passerelle et un chemin ? | **Win :** `ipconfig /all`, `ping`, `tracert -d`<br>**Lin :** `ip a`, `ip r`, `traceroute -n` | Chemin validé (L1 à L3) | APIPA (`169.254.x.x`), mauvaise passerelle, absence de route, `ip_forward` à `0`. |
| **L4 Transport** | Le port du service est-il joignable et à l'écoute ? | **Win :** `Test-NetConnection IP -Port 80`, `netstat -ano`<br>**Lin :** `nmap -p 80 IP`, `ss -tulpn` | Handshake TCP OK (L1 à L4) | `closed` (service arrêté), `filtered` (pare-feu). |
| **L5 Session** | La session s'ouvre-t-elle et tient-elle ? | **Win :** `netstat -ano`<br>**Lin :** `ss -tan` | Session `ESTABLISHED` stable | Coupures régulières, timeout de pare-feu ou NAT à états. |
| **L6 Présentation** | Les données sont-elles comprises (chiffrement) ? | **Win :** `curl.exe -v https://...`<br>**Lin :** `openssl s_client -connect hôte:443` | Négociation TLS réussie | Certificat expiré ou non reconnu, protocole TLS refusé. |
| **L7 Application** | Le nom est-il résolu et le service répond-il ? | **Win :** `nslookup`, `curl.exe -I`, journaux<br>**Lin :** `dig`, `curl -I`, `journalctl` | Réponse attendue (L1 à L7) | Erreur DNS, codes HTTP `403`/`404`/`500`, service en échec. |

---

## 3. La routine du PING

1. `ping 127.0.0.1` $\rightarrow$ Valide la **pile TCP/IP locale** (si échec : pile endommagée).
2. `ping <sa propre IP>` $\rightarrow$ Valide que la **carte est configurée et active**.
3. `ping <passerelle>` (ex: `192.168.50.1`) $\rightarrow$ Valide **L1 à L3 en local** (si échec : câble, VLAN, masque ou passerelle HS).
4. `ping 1.1.1.1` $\rightarrow$ Valide **L3 complet : routage et NAT** (si échec : passerelle, routage ou filtrage).
5. `ping <nom_local>` puis `ping google.fr` $\rightarrow$ Valide la **résolution DNS (L7)** (si échec : serveur DNS, enregistrement ou fichier `hosts`).

### Interprétation des erreurs Ping
* **Délai d'attente dépassé / `100% packet loss` :** Aucune réponse (hôte éteint, trafic ICMP filtré par pare-feu, ou route retour absente).
* **Destination Host Unreachable (depuis votre IP) :** ARP sans réponse, l'hôte est absent du réseau local (L2).
* **Destination Host Unreachable (depuis un routeur) :** Le routeur n'a pas de route vers la destination (L3).
* **Échec général / `Network is unreachable` :** Carte désactivée, pas d'adresse IP ou pas de passerelle par défaut.
* **Ping n'a pas pu trouver l'hôte / `Temporary failure in name resolution` :** Problème de résolution DNS (L7).

> **Note :** Un ping qui échoue ne prouve rien à lui seul (Windows bloque l'ICMP entrant par défaut). Toujours croiser avec `arp -a`, `Test-NetConnection -Port` ou `nmap -sn`.

---

## 4. Aide-mémoire des commandes

### Windows
* **Réseau & Routage :**
  * `ncpa.cpl` / `Get-NetAdapter` : État et propriétés des interfaces (L1-3).
  * `ipconfig /all` : IP, masque, passerelle, DNS, bail DHCP, MAC (L2-3).
  * `ipconfig /release` puis `/renew` : Relance le processus DHCP DORA (L3).
  * `arp -a` / `route print` : Table ARP et table de routage (L2-3).
  * `pathping -n -q 5 -h 5 IP` : Mesure la perte de paquets saut par saut (L3).
* **DNS, Ports & Web :**
  * `nslookup nom [serveur]` / `Resolve-DnsName nom -Server IP` : Interroge un DNS en ignorant le fichier `hosts` (L7).
  * `ipconfig /displaydns` / `ipconfig /flushdns` : Affiche ou vide le cache DNS local (L7).
  * Fichier `hosts` : `C:\Windows\System32\drivers\etc\hosts` (consulté avant le DNS).
  * `netstat -ano` : Ports en écoute, états TCP et PID associés (L4-5).
  * `Test-NetConnection IP -Port 80` : Teste l'ouverture d'un port TCP (L4).
  * `curl.exe -I http://hôte` / `curl.exe -v https://hôte` : En-têtes HTTP et détails TLS/certificat (L6-7).
* **Réparation & Journaux :**
  * `netsh interface ip show config` : Configuration IP détaillée.
  * `netsh int ip reset` + `netsh winsock reset` : Réinitialise la pile réseau (dernier recours, nécessite un redémarrage).
  * `services.msc` / `Get-Service Dhcp, Dnscache` : État des services clients DHCP et DNS.
  * `eventvwr.msc` / `Get-WinEvent -LogName System -MaxEvents 20` : Observateur d'événements (Sources utiles : *Service Control Manager* ID `7036`/`7034`, *Tcpip* ID `4199` pour conflit IP, *Dhcp-Client*).

### Linux
* **Réseau & Routage :**
  * `ip link` : État physique/logique des interfaces (`UP`, `DOWN`, `NO-CARRIER`) (L1).
  * `ip -br a` / `ip a` : Adresses IP et MAC (L2-3).
  * `ip r` / `ip route get 1.1.1.1` : Table de routage et route empruntée (L3).
  * `ip neigh` : Table ARP (`REACHABLE`, `STALE`, `FAILED`) (L2).
  * `ping -c 4 IP` / `traceroute -n IP` : Test ICMP limité à 4 paquets et chemin sans résolution DNS (L3).
  * `sysctl net.ipv4.ip_forward` : Vérifie si le routage IP est activé (`1`) ou non (`0`) (L3).
* **Ports, DNS & Pare-feu :**
  * `ss -tulpn` : Ports en écoute et processus (`127.0.0.1` = écoute locale uniquement) (L4).
  * `ss -tan` : État des connexions TCP (`ESTABLISHED`, `SYN-SENT`, `TIME-WAIT`) (L4-5).
  * `nft list ruleset` : Affiche les règles de pare-feu nftables actives (L4).
  * `dig nom @serveur` / `getent hosts nom` : Interroge un DNS précis / teste la résolution système selon `nsswitch.conf` (L7).
  * `nc -zv IP 80` / `curl -I http://hôte` : Teste un port TCP / affiche les en-têtes HTTP (L4-7).
* **Fichiers de configuration & Journaux :**
  * `/etc/network/interfaces` : Configuration réseau persistante (suivi de `systemctl restart networking`).
  * `/etc/resolv.conf` & `/etc/hosts` : Serveurs DNS et résolution locale.
  * `systemctl status <service>` / `systemctl --failed` : État d'un service ou liste des services en échec.
  * `journalctl -u <service> -n 50 --no-pager` (ou `-f` pour le temps réel) / `journalctl -p err -b` / `journalctl -xeu <service>`.
  * Tests de syntaxe avant redémarrage : `sshd -t`, `dnsmasq --test`, `apache2ctl configtest`.
  * Logs classiques : `/var/log/apache2/access.log`, `error.log`, `dmesg | tail`.

### Cisco IOS (Packet Tracer)
* `show ip interface brief` : État et IP de chaque interface (L1-3).
* `show interfaces status` : État, VLAN, vitesse et duplex des ports (L1-2).
* `show interfaces gi0/1` : Détail d'un port (erreurs CRC, collisions, duplex) (L1-2).
* `show vlan brief` / `show mac address-table` : VLANs et table d'adresses MAC (L2).
* `show arp` / `show ip route` : Table ARP et table de routage (L2-3).
* `show access-lists` : ACL actives et compteurs de paquets filtrés (L3-4).
* `show running-config` / `show logging` / `show cdp neighbors` : Config active, logs et équipements Cisco voisins.

---

## 5. Outils d'analyse & Ports clés

### Nmap (Scan de ports et services)
* `nmap -sn <réseau>/24` : Découverte d'hôtes actifs sans scan de ports.
* `nmap -p 22,80 <IP>` ou `-p 1-1024 <IP>` : Scan de ports ciblés.
* `nmap -sV -p 80 <IP>` : Détection des services et versions.
* `nmap -Pn <IP>` : Ignore la découverte par ping (indispensable si l'ICMP est bloqué).
* **États des ports :**
  * `open` (`SYN` $\rightarrow$ `SYN-ACK`) : Service à l'écoute et joignable.
  * `closed` (`SYN` $\rightarrow$ `RST`) : Hôte joignable mais aucun service n'écoute.
  * `filtered` (`SYN` $\rightarrow$ silence) : Paquet bloqué par un pare-feu.

> **Rappel légal :** Scanner un réseau sans autorisation écrite constitue une intrusion (Art. 323-1 du Code pénal). Limiter les scans aux environnements de labo (`TSSR.LAN`).

### Wireshark & tcpdump
| Objectif | Filtre d'affichage Wireshark | Commande `tcpdump` (root) |
| :--- | :--- | :--- |
| **DHCP (DORA)** | `dhcp` | `tcpdump -i ens33 -n port 67 or port 68` |
| **ARP** | `arp` | `tcpdump -i ens33 -n arp` |
| **DNS** | `dns` | `tcpdump -i ens33 -n port 53` |
| **Ping (ICMP)** | `icmp` | `tcpdump -i ens33 -n icmp` |
| **Une machine** | `ip.addr == <IP>` | `tcpdump -i ens33 -n host <IP>` |
| **Web / SYN TCP** | `tcp.port == 80` / `tcp.flags.syn == 1 && tcp.flags.ack == 0` | `tcpdump -i ens33 -n tcp port 80` |
| **Retransmissions** | `tcp.analysis.retransmission` | *(Analyse dans Wireshark)* |
| **Capturer / Sauver** | *Fichier > Enregistrer* (`.pcapng`) | `tcpdump -i ens33 -n -c 20 -w /tmp/capture.pcap` |

### Ports indispensables à connaître
* **DHCP :** `UDP 67 / 68`
* **DNS :** `UDP / TCP 53`
* **HTTP / HTTPS :** `TCP 80 / 443`
* **SSH :** `TCP 22`
* **RDP :** `TCP 3389`
* **SMB :** `TCP 445`

---

## 6. Trame de documentation (Fiche d'intervention / Ticket)

1. **Symptôme :** Ce que constate l'utilisateur et depuis quand.
2. **Tests :** Commandes exécutées et résultats obtenus dans l'ordre chronologique.
3. **Cause :** Couche OSI ciblée et élément précis en défaut.
4. **Action :** Modification effectuée (état avant / état après).
5. **Vérification :** Confirmation de la disparition du symptôme et retour utilisateur.
6. **Durée et clôture :** Temps passé et clôture (ou escalade si nécessaire).
```[cite: 2, 3, 4, 5, 7, 8, 9, 10, 12, 13, 14, 16, 17, 18, 20, 21, 22, 24, 26, 28, 29]

Bon courage pour la suite de tes projets, que ce soit pour ton homelab ou la suite de ton parcours ! Si tu veux qu'on mette au propre d'autres fiches de cours avant que tu coupes, n'hésite pas.