---
layout: post
title: "Headscale/Tailscale en production : retour d'expérience"
date: 2026-08-25 07:10:00 +0000
categories: [networking, security]
tags: [tailscale,headscale,security]
author: alphajerboa
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
description: "Retour d'expérience sur headscale/tailscale en production : architecture, IaC, et pièges CGNAT/DNS/dual-NIC rencontrés après plusieurs mois d'exploitation."
---

# Headscale/Tailscale en production : retour d'expérience

> **TL;DR** — Nous exploitons headscale comme control-plane auto-hébergé pour un mesh tailscale couvrant l'intégralité du parc : tous les serveurs cloud et tous les employés (pas de locaux physiques ni de site à raccorder), plus le réseau classique type vrack/VPC relié via un subnet router. Le tout est provisionné en IaC (cloud-init + terraform/ansible). Après plusieurs mois en production, le bilan est très positif : stabilité, ACL simples à maintenir, coût de possession faible. Quatre points d'attention opérationnels (CGNAT, versions client/serveur, DNS interne, interfaces dual-NIC) méritent d'être anticipés avant de généraliser.

---

## Pourquoi headscale plutôt qu'un VPN classique

- **Remplacer un concentrateur VPN centralisé.** Un IPsec/OpenVPN classique impose un point de défaillance unique et une ACL réseau qui grossit linéairement avec le nombre de flux. Le modèle mesh de tailscale déplace le filtrage sur chaque nœud, avec une ACL déclarative centrale.
- **Garder le control-plane chez soi.** headscale réimplémente en open source le serveur de coordination de tailscale.io : distribution des clés WireGuard, résolution NAT, et policy ACL — sans dépendre du SaaS pour le plan de contrôle. Seul le trafic applicatif chiffré transite entre pairs (ou via DERP en dernier recours).
- **Couvrir l'intégralité du parc, sans site physique.** Il n'y a ni bureau ni datacenter privé à raccorder : la totalité des serveurs cloud et des employés (100% télétravail — 5G, fibre) rejoint le même mesh. headscale est donc le seul plan de contrôle réseau de l'entreprise, pas un composant parmi d'autres.
- **Raccorder un réseau classique (vrack/VPC).** Les plages réseau privées type vrack ou VPC sans agent tailscale installable sur chaque nœud, sont exposées au mesh via un unique subnet router plutôt qu'un agent par machine.
- **Gagner en performance grâce à WireGuard et au mesh one-to-one.** WireGuard (kernel-space, chiffrement ChaCha20/Poly1305) affiche un débit et une latence nettement meilleurs qu'OpenVPN (user-space, overhead TLS) à charge CPU équivalente. Le modèle mesh amplifie ce gain : en hub-and-spoke, tout flux inter-nœuds traverse le concentrateur central et est plafonné par sa bande passante, alors qu'en mesh chaque paire de nœuds établit une connexion directe one-to-one, ce qui permet à un flux entre deux instances cloud de saturer la bande passante propre de ces deux instances plutôt que celle, partagée, d'un point central.

---

## Architecture overview

```
                         FR CLOUD PROVIDER
                    +-----------------------+
                    |   headscale server    |
                    |  (control-plane only) |
                    +-----------+-----------+
                                |
                (coordination WireGuard, pas de trafic applicatif)
                                |
        +-----------------------+------------------------+
        |                       |                        |
+---------------+       +---------------+        +------------------+
| Instances IP  |       | Employés      |        | Subnet router    |
| publique (SG: |       | 100% télétravail|      | (passerelle vers |
| inout_tailscale)      | 5G / fibre    |        | réseau classique)|
+-------+-------+       +---------------+        +--------+---------+
        |                                                  |
   trafic direct                                   advertise-routes
   peer-to-peer                                     vers vrack / VPC
   (WireGuard UDP)                                          |
                                                  +-----------+-----------+
                                                  |   vrack / VPC privé   |
                                                  | (bases, cluster k8s)  |
                                                  +-----------------------+
```

**Key points**

- Aucun site physique ni bureau : l'intégralité du parc (serveurs et employés) est rattachée au même mesh, headscale est le plan de contrôle réseau unique de l'entreprise.
- Le serveur headscale ne voit **que** le trafic de coordination ; les flux applicatifs sont peer-to-peer en WireGuard, sauf repli sur un relais DERP si le NAT traversal échoue.
- Chaque instance cloud a une IP publique dédiée (IPv6 privilégié quand disponible) et un unique security group `inout_tailscale` couvrant WireGuard UDP, l'accès sortant à l'API headscale, et un accès entrant restreint (ICMP, sources management/EASM).
- Le subnet router est le seul nœud à annoncer des routes (`--advertise-routes`) vers les plages privées du vrack/VPC, évitant d'installer un agent sur chaque machine du réseau classique.

---

## Prérequis

> **Note :** headscale suit son propre cycle de release, distinct de celui de tailscale.io. Vérifier la matrice de compatibilité protocolaire avant toute montée de version majeure — un client trop récent peut négocier des fonctionnalités que le control-plane headscale ne comprend pas encore.

---

## Tutorial: Déploiement du serveur headscale

### 1. Isoler le control-plane dans son propre security group

Le serveur headscale n'a besoin que du port HTTPS (API/registration) et, si les DERP embarqués sont utilisés, du port UDP correspondant. Ne pas le mélanger avec le security group `inout_tailscale` des nœuds du mesh : ce dernier est fait pour du trafic de pairs, pas pour l'API de coordination.

```
# exemple de règle SG dédiée au control-plane
ingress: tcp/443 from 0.0.0.0/0   # API headscale (registration, auth)
ingress: udp/3478 from 0.0.0.0/0  # STUN/DERP si activé
egress: tcp/443 # Peut être restreint a la liste des serveurs DERP utilisés (region_id)
```

### 2. Installer et exposer headscale

```
curl -fsSL https://github.com/juanfont/headscale/releases/latest/download/headscale_linux_amd64.deb -o headscale.deb
dpkg -i headscale.deb
systemctl enable --now headscale
```

> Note : mettre un reverse proxy TLS (nginx/caddy) devant l'API headscale plutôt que d'exposer son TLS interne directement — ça simplifie la rotation de certificats et l'ajout de règles de rate-limiting sur l'endpoint de registration.

Le endpoint de registration étant exposé publiquement, il est scanné en continu. Un fail2ban sur les logs du reverse proxy bannit automatiquement les sources générant des erreurs 400/401/404 répétées :

```
# /etc/fail2ban/filter.d/headscale-scan.conf
[Definition]
failregex = ^<HOST> .* "(GET|POST) .*" (400|401|404) \d+
ignoreregex =
```

```
# /etc/fail2ban/jail.d/headscale-scan.conf
[headscale-scan]
enabled  = true
port     = http,https
filter   = headscale-scan
logpath  = /var/log/nginx/headscale-access.log
maxretry = 5
findtime = 600
bantime  = 3600
```

```
systemctl enable --now fail2ban
fail2ban-client status headscale-scan
```

**Critical :** filtrer uniquement sur le log du reverse proxy, pas sur celui de headscale lui-même — le reverse proxy voit la source réelle avant tout NAT/proxy interne, alors que headscale ne verrait que l'IP du proxy si le filtre y était appliqué.

### 3. Déclarer les tags ACL et la policy

```
tagOwners:
  tag:cloud-instance: ["user:admin"]
  tag:subnet-router: ["user:admin"]

acls:
  - action: accept
    src: ["tag:cloud-instance"]
    dst: ["tag:subnet-router:*"]
```

**Critical :** sans policy ACL explicite, headscale retombe sur un mode "allow all" entre pairs enregistrés — acceptable en POC, jamais en production. Définir la policy *avant* d'enregistrer le premier nœud métier.

---

## Tutorial: Intégration des serveurs cloud (IaC)

### 4. Définir le security group `inout_tailscale`

> Note : la syntaxe ci-dessous est générique (pseudo-notation `IN`/`OUT ACCEPT -p ... -dport ...`) et sert à décrire l'intention de chaque règle, pas une syntaxe exacte à copier-coller. Chaque provider a son propre format de security group (OVH, Scaleway, AWS, etc.) — seule la liste des flux (protocole, port, sens, source/destination) est à reproduire telle quelle.

Règles réelles utilisées en production pour le security group appliqué à toutes les instances du mesh :

```
[group inout_tailscale]
OUT ACCEPT -dest headscale -p tcp -dport 443 
OUT ACCEPT -dest headscaleIP6 -p tcp -dport 443
OUT ACCEPT -p udp -dport 41641
OUT ACCEPT -p udp -sport 41641
IN  ACCEPT -p udp -dport 41641
OUT ACCEPT -p udp -dport 3478 # STUN
```

- `OUT ... -dest headscale -p tcp -dport 8080/443` (+ variante `headscaleIP6`) : trafic sortant vers l'API headscale, en v4 et v6, sur les deux ports utilisés selon la configuration du reverse proxy devant headscale (443 en façade, 8080 en direct si besoin).
- `OUT/IN ... -p udp -dport/-sport 41641` : port de données WireGuard de tailscale, ouvert dans les deux sens pour permettre le hole-punching UDP entre pairs.
- `OUT ... -p udp -dport 3478 # STUN` : nécessaire à la découverte NAT (STUN) avant l'établissement de la connexion directe peer-to-peer.

> Note : aucune règle `OUT ACCEPT` générique n'est présente — le trafic sortant hors de cette liste (donc hors mesh) n'est pas couvert par `inout_tailscale` et doit être traité par un security group ou un exit node séparé, jamais ajouté ad-hoc dans ce groupe (détail à l'étape suivante).

### 5. Gérer le trafic sortant hors mesh

`inout_tailscale` ne couvre volontairement que les flux du mesh (WireGuard, API headscale, monitoring). Le trafic sortant hors mesh doit être traité séparément, via l'une de ces trois options — à trancher explicitement plutôt que par défaut :

- **Sortie WAN directe** : acceptable pour des VM à IP publique dont les besoins sortants sont connus et limités (mises à jour OS, dépôts de paquets) — mais chaque flux doit être une règle explicite d'un security group dédié, pas un `ACCEPT ALL`.
- **Proxy web Squid** : centralise et journalise les sorties HTTP/HTTPS des instances qui n'ont pas besoin d'accès direct au WAN, avec une whitelist de domaines — utile pour les instances sans IP publique ou pour renforcer l'auditabilité des flux sortants.
- **Exit node au niveau du mesh** : un nœud tailscale dédié (`tailscale up --advertise-exit-node`) fait office de sortie WAN commune pour les instances qui n'annoncent pas de route sortante propre — mutualise le point de sortie et permet d'y appliquer une politique de filtrage unique côté exit node plutôt que sur chaque instance.

Dans notre cas : dépôts de paquets et registry de containers sont internes (mirroir local, pas de sortie WAN nécessaire pour les mises à jour ou le pull d'images), et le proxy web ne sert que pour les flux résiduels — peu nombreux, par exemple la récupération de feeds CVE — plutôt que pour un usage sortant généralisé.

**Critical :** que l'option choisie soit la sortie directe, Squid ou l'exit node, elle doit être définie *avant* la mise en production de l'instance — un trafic sortant non tranché à ce stade finit presque toujours en règle `ACCEPT ALL` ajoutée dans l'urgence pour débloquer un déploiement.

### 6. cloud-init pour l'enrôlement automatique

Chaque instance rejoint le mesh dès son provisioning, sans intervention manuelle post-boot :

```
runcmd:
  - curl -fsSL https://tailscale.com/install.sh | sh
  - >-
    tailscale up
    --login-server=${headscale_endpoint}
    --authkey=${auth_key}
    --hostname=${hostname}
    --advertise-tags=${acl_tags}
    --accept-routes
    --accept-dns
  - systemctl enable --now tailscaled
```

`${auth_key}` doit être une pré-auth key générée par instance (via terraform et le provider awlsring/headscale par exemple qui utilise l'API headscale), jamais une clé statique partagée entre plusieurs machines : une clé compromise ne doit exposer qu'un seul nœud, révocable individuellement.

> Note : `--accept-routes` est nécessaire pour que l'instance profite des routes annoncées par le subnet router (vrack/k8s) ; `--accept-dns` délègue la résolution au DNS interne poussé par headscale (voir étape 8).

### 7. Déployer le subnet router vers le réseau classique (vrack/VPC)

```
tailscale up \
  --login-server=${headscale_endpoint} \
  --authkey=${auth_key} \
  --advertise-tags=tag:subnet-router \
  --advertise-routes=10.20.0.0/16,10.30.0.0/16
```

Puis approuver les routes côté serveur (elles ne sont pas actives tant que non validées) :

```
headscale routes enable -r <route_id>
```

**Critical :** le subnet router est un point de défaillance unique pour tout le trafic vers le réseau privé classique. Prévoir un second routeur en standby avec les mêmes routes annoncées — headscale fait de l'ECMP basique entre routeurs valides pour la même plage.

### 8. Résoudre le DNS interne du mesh

```
dns:
  base_domain: internal.example.com
  nameservers:
    global: ["10.20.0.53"]
  extra_records:
    - name: "headscale.internal.example.com"
      type: "A"
      value: "203.0.113.10"
```

> **Note critique :** ajoutez systématiquement une entrée DNS statique (`extra_records`) pointant vers l'IP publique du serveur headscale lui-même. Sans ça, un client qui perd sa résolution DNS interne (ex. redémarrage du resolver du mesh) ne peut plus recontacter headscale pour rétablir sa connexion — dépendance circulaire classique qui bloque le nœud jusqu'à intervention manuelle.

---

## Tutorial: Intégration des télétravailleurs

### 9. Enrôlement client desktop

```
tailscale up --login-server=${headscale_endpoint} --hostname=laptop-jdoe
```

L'utilisateur valide l'enrôlement via le lien d'authentification renvoyé, headscale génère la clé WireGuard côté device.

### 10. Gérer les opérateurs derrière CGNAT

**Critical :** certains opérateurs mobiles/fibre (Orange Belgique notamment, dans notre retour d'expérience) placent leurs abonnés derrière du CGNAT, empêchant tout NAT traversal direct UDP hole-punching. Le client bascule alors en relais DERP, avec une latence et un débit dégradés.

```
# forcer/vérifier le mode DERP en diagnostic
tailscale netcheck
tailscale ping <peer-hostname>
```

> Note : héberger son propre relais DERP dans le même cloud provider que le serveur headscale réduit la latence pour les clients coincés en CGNAT, plutôt que de dépendre des DERP publics de tailscale.io.

> Note : le CGNAT est une réponse à la pénurie d'adresses IPv4. La plupart des FAI qui appliquent du CGNAT sur IPv4 proposent en parallèle une connectivité IPv6 native non soumise au NAT. Exposer le serveur headscale (et le relais DERP) en IPv6 permet à ces clients de rétablir une connexion directe peer-to-peer plutôt que de rester cantonnés au relais, sans dépendre d'un changement côté opérateur.

---

## Points d'attention en production

- **CGNAT côté FAI grand public.** Voir étape 10, *Gérer les opérateurs derrière CGNAT*, pour le détail du problème et les deux contournements (relais DERP auto-hébergé, exposition IPv6).
- **Cycle de version client/serveur à maîtriser.** Les clients tailscale se mettent souvent à jour automatiquement via le gestionnaire de paquets OS, plus vite que le cycle de validation du serveur headscale. Épingler la version du client dans le provisioning IaC permet de garder le contrôle du calendrier de montée de version plutôt que de le subir.
- **Routage sur les instances dual-NIC.** Sur une instance avec une interface publique et une interface privée (vrack/VPC), il faut exclure explicitement l'interface privée du routage tailscale (`tailscale set` + `--exit-node-allow-lan-access=false`) pour garantir que tout le trafic mesh passe par l'interface publique dédiée, et non par la mauvaise route source.
- **Filtrage du trafic sortant direct.** `inout_tailscale` ne couvre que le trafic mesh (voir étape 5, *Gérer le trafic sortant hors mesh*) : le choix entre sortie WAN directe, proxy Squid ou exit node doit être tranché dès le provisioning initial, pas ajouté en correctif une fois l'instance en production.

---

## Security considerations

- **Pre-auth keys ephemeral et à usage unique.** Chaque instance reçoit sa propre clé, jamais partagée, révocable indépendamment en cas de compromission.
- **ACL par tags, pas par IP.** Les règles s'appuient sur `tag:cloud-instance` / `tag:subnet-router` plutôt que sur des plages IP qui changent à chaque redéploiement d'instance.
- **Rotation des clés WireGuard.** headscale régénère automatiquement les clés de session ; s'assurer que l'intervalle de rotation (`ephemeral_node_inactivity_timeout`) est cohérent avec la politique de purge des instances éphémères.
- **TLS obligatoire sur l'API headscale, couplé à un fail2ban.** Le endpoint de registration ne doit jamais être exposé en clair, même en interne — c'est la porte d'entrée pour enrôler un nouveau nœud dans le mesh. Un fail2ban sur les logs du reverse proxy (voir étape 2) complète le TLS en bannissant automatiquement les sources qui scannent l'endpoint (400/401/404 répétés).
- **Isolation stricte du security group `inout_tailscale`.** Seules les règles nécessaires au mesh y figurent (WireGuard UDP, sortant vers l'API headscale, ICMP/monitoring, sources management/EASM nommées) ; aucune règle sortante générique n'y est ajoutée — toute exposition WAN additionnelle passe par un security group ou un exit node dédié.
- **Audit des routes approuvées.** Chaque `headscale routes enable` doit être tracé (qui, quand, quelle plage) — c'est la seule porte d'entrée vers l'infra legacy non-mesh.

---

## Comparaison : headscale vs. tailscale SaaS vs. VPN classique (IPsec/OpenVPN)

| Critère                     | VPN classique (IPsec/OpenVPN) | tailscale SaaS | headscale (self-hosted) |
| ---------------------------- | ------------------------------ | ---------------- | ------------------------- |
| Contrôle du control-plane    | Total (auto-hébergé)           | Aucun (SaaS tiers) | **Total (auto-hébergé)** |
| Modèle réseau                | Hub-and-spoke                  | Mesh              | **Mesh** |
| Gestion ACL                  | Manuelle, par flux              | Déclarative, centralisée | **Déclarative, centralisée** |
| Coût récurrent                | Infra seule                    | Abonnement par device | **Infra seule** |
| Support officiel              | Variable selon éditeur          | **Oui (SLA)** | Communautaire |
| Effort de maintenance         | Élevé (règles firewall statiques)| **Faible** | Moyen (upgrades serveur à suivre) |
| Compatibilité réseau classique (vrack/VPC) | Native                | Via subnet router | **Via subnet router** |

---

## References

- [Headscale — documentation officielle](https://headscale.net/)
- [Headscale — dépôt GitHub et releases](https://github.com/juanfont/headscale)
- [Tailscale — documentation client](https://tailscale.com/kb/)
- [Tailscale — release notes](https://tailscale.com/changelog)
- [Tailscale ACL syntax reference](https://tailscale.com/kb/1018/acls)
