
# Network Infrastructure Labs

## Présentation

Portfolio de projets personnels réalisés avec Cisco Packet Tracer dans le cadre de mon autoformation en systèmes et réseaux, de ma préparation à la certification Cisco CCNA et de mon projet d'intégration à l'ESGI en alternance début 2027.

Ces projets illustrent ma progression dans la conception, la configuration et l'administration d'infrastructures réseau.

---

## Projet 1 – Interconnexion de réseaux locaux

### Objectif

Concevoir deux réseaux locaux interconnectés par un routeur Cisco et intégrer différents services réseau.

### Topologie réseau

![Topologie réseau V1](network-infrastructure-labs-v1.png)

### Compétences mises en pratique

- Adressage IPv4 et masques de sous-réseaux
- Configuration des interfaces du routeur
- Configuration des switches
- Routage entre deux réseaux locaux
- Configuration d'un serveur DHCP
- Configuration d'un serveur DNS
- Configuration d'un service HTTP
- Tests de connectivité ICMP
- Diagnostic des problèmes réseau

### Fichier Packet Tracer

[Télécharger le projet V1](infrastructure-reseau-01.pkt)

---

## Projet 2 – Infrastructure réseau d'entreprise

### Objectif

Concevoir une infrastructure réseau d'entreprise segmentée en plusieurs VLAN, avec un routage inter-VLAN et une distribution centralisée des adresses IP.

### Topologie réseau

![Topologie réseau V2](network-infrastructure-labs-v2.png)

### Équipements utilisés

- Switches Cisco Catalyst 2960
- Switch multicouche Cisco Catalyst 3650
- Serveur DHCP centralisé
- Postes clients
- Imprimantes réseau

### Compétences mises en pratique

- Segmentation du réseau par VLAN
- Configuration des ports Access
- Configuration des liens Trunk (IEEE 802.1Q)
- Configuration des interfaces SVI
- Routage inter-VLAN
- Configuration d'un switch de couche 3
- Configuration via Cisco IOS (CLI)
- Distribution centralisée des adresses IPv4
- DHCP Relay (ip helper-address)
- Adressage statique des imprimantes
- Tests de connectivité inter-VLAN
- Diagnostic et résolution des incidents réseau

### Fichier Packet Tracer

[Télécharger le projet V2](entreprise-network-infrastructure-v2.pkt)

---

## Projet 3 – Infrastructure réseau multisite avec OSPF

### Objectif

Faire évoluer l'infrastructure précédente vers une architecture multisite en intégrant le routage dynamique OSPF et une distribution centralisée des adresses IP.

L'infrastructure simule une entreprise disposant de trois sites distants : Paris, Londres et Madrid, interconnectés via un réseau de transit Ethernet.

### Topologie réseau

![Topologie réseau V3](network-infrastructure-labs-v3.png)

### Architecture

- 3 routeurs Cisco
- 1 switch multicouche Cisco Catalyst 3650
- 1 switch de transit
- 9 switches d'accès
- 6 VLAN
- 3 réseaux locaux distants
- 10 sous-réseaux IPv4
- Serveur DHCP centralisé
- Postes clients et imprimantes réseau

### Plan d'adressage

| Réseau | Adresse réseau |
|---|---|
| VLAN 10 | 192.168.10.0/24 |
| VLAN 20 | 192.168.20.0/24 |
| VLAN 30 | 192.168.30.0/24 |
| VLAN 40 | 192.168.40.0/24 |
| VLAN 50 | 192.168.50.0/24 |
| VLAN 60 - Serveur | 192.168.60.0/24 |
| Site Paris | 192.168.100.0/24 |
| Site Londres | 192.168.110.0/24 |
| Site Madrid | 192.168.120.0/24 |
| Réseau de transit OSPF | 10.0.0.0/24 |

### Compétences mises en pratique

- Configuration du protocole OSPFv2 en Area 0
- Interconnexion de plusieurs réseaux distants
- Configuration des interfaces physiques de couche 3
- Intégration d'un switch multicouche dans OSPF
- Configuration des voisinages OSPF
- Compréhension des rôles DR, BDR et DROTHER
- Analyse des tables de routage
- Distribution DHCP centralisée à travers plusieurs routeurs
- Configuration du DHCP Relay sur les interfaces LAN
- Routage inter-VLAN et intersite
- Vérification des communications entre réseaux
- Diagnostic des erreurs de configuration
- Sauvegarde des configurations Cisco IOS

### Commandes de vérification utilisées

```text
show ip interface brief
show ip route
show ip ospf neighbor
show running-config
ping
```

### Résultats

- Apprentissage dynamique des routes distantes par OSPF.
- Communication entre les différents sites.
- Communication entre les réseaux distants et les VLAN.
- Attribution automatique des adresses IPv4 depuis le serveur DHCP centralisé.

### Fichier Packet Tracer

[Télécharger le projet V3](entreprise-network-infrastructure-v3.pkt)

---

## Technologies et protocoles

| Technologie | Utilisation |
|---|---|
| Cisco Packet Tracer | Simulation réseau |
| Cisco IOS | Configuration des équipements |
| IPv4 / CIDR | Adressage et segmentation |
| TCP/IP | Communications réseau |
| Ethernet | Communications locales |
| ARP | Résolution des adresses MAC |
| VLAN | Segmentation logique |
| IEEE 802.1Q | Liens Trunk |
| SVI | Routage inter-VLAN |
| DHCP | Attribution automatique des adresses IP |
| DHCP Relay | Distribution DHCP entre réseaux |
| DNS | Résolution de noms |
| HTTP | Services web |
| ICMP | Tests de connectivité |
| OSPFv2 | Routage dynamique |

---

## Prochaines évolutions

- [x] Routage inter-VLAN
- [x] DHCP Relay
- [x] Routage dynamique OSPF
- [x] Infrastructure multisite
- [ ] Access Control Lists (ACL)
- [ ] Administration à distance via SSH
- [ ] Spanning Tree Protocol (STP / RSTP)
- [ ] EtherChannel
- [ ] NAT et PAT
- [ ] Redondance des liens et des équipements
- [ ] Redondance des passerelles avec HSRP
- [ ] Tests de convergence OSPF
- [ ] Supervision réseau
- [ ] Déploiement d'une infrastructure IPv6

---

## Objectif professionnel

Actuellement en reconversion professionnelle, je souhaite intégrer la première année de Bachelor à l'ESGI en alternance début 2027 et poursuivre mes études dans les domaines des systèmes, des réseaux et du cloud computing.

Je prépare également la certification Cisco CCNA en autodidacte.

Ces projets témoignent de mon investissement personnel et de ma volonté de développer des compétences techniques concrètes.

---

## Auteur

**Bilel Boujerhda**

- Mobilité : France entière
- Recherche : Alternance informatique – Début 2027
- Domaine : Systèmes, réseaux et infrastructures
- Certification en préparation : Cisco CCNA
- GitHub : [Bilouu83160](https://github.com/Bilouu83160)
