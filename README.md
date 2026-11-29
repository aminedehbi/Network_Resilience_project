# Network_Resilience_project
# Architecture Haute Disponibilité, Routage & Load Balancing (GNS3)
With HAPROXY, HSRP, PAGP.

Ce dossier contient la documentation technique complète et les configurations validées d'une infrastructure réseau redondante déployée sous *GNS3*, combinant agrégation de liens, redondance de passerelle par défaut, routage inter-réseaux et répartition de charge HTTP.

## 📄 Documentation incluse
* *[Documentation_Architecture_HAProxy_HSRP_PAgP-v3.docx](./Documentation_Architecture_HAProxy_HSRP_PAgP-v3.docx)* : Guide complet incluant la matrice de câblage, les commandes Cisco IOS (switches et routeurs), les fichiers de configuration Linux (Netplan, /etc/network/interfaces, /etc/haproxy/haproxy.cfg) et le plan de tests de résilience.

## 🏗️ Aperçu de l'architecture

* *Commutation L2 (3 Switches CiscoIOSvL215.2) :*
  * *VLAN 10 (192.168.10.0/24)* : Segment utilisateurs (PC1, PC2) et interfaces LAN des routeurs HSRP (SW1 et SW2).
  * *VLAN 20 (192.168.20.0/24)* : Zone serveurs hébergeant le reverse proxy et le cluster web (SW3).
  * *EtherChannel PAgP (Port-channel 1)* : Agrégation trunk sur les ports *Gi3/2 - Gi3/3* entre SW1 et SW2 en mode desirable.
* *Routage & Haute Disponibilité (HSRP Groupe 10) :*
  * *VIP HSRP :* 192.168.10.1/24 (passerelle virtuelle pour PC1 .11 et PC2 .12).
  * *R1 (RTA) :* Actif (192.168.10.2 sur g1/0, priorité 110, preempt) relié à R3 via 192.168.100.0/30.
  * *R2 (RTB) :* Secours (192.168.10.3 sur g0/0, priorité 100, preempt) relié à R3 via 192.168.100.4/30.
  * *R3 (RT3) :* Routeur cœur assurant la passerelle serveurs (192.168.20.1 sur g0/0) et le routage inter-réseaux.
* *Reverse Proxy & Cluster Web :*
  * *UbuntuProxy-1 (192.168.20.200) :* Reverse proxy / Load Balancer *HAProxy* (roundrobin sur le port 80, health checks HTTP GET /, supervision /stats sur le port 8080).
  * *Metasploitable2-Linux-1 (MSP1 — 192.168.20.201) & ClonedeMetasploitable2 (MSP2 — 192.168.20.202) :* Serveurs web *Apache2* répondant sur le port 80[span_0](start_span)[span_0](end_span).

## ✅ Scénarios de validation couverts
1. Négociation et tolérance aux pannes de l'agrégat *PAgP* (show etherchannel summary, coupure de Gi3/2).
2. Bascule automatique *HSRP* entre R1 et R2 sans perte de connectivité vers la zone serveurs.
3. Répartition de charge *HAProxy* en roundrobin entre MSP1 et MSP2 et retrait automatique d'un nœud en cas d'arrêt d'Apache2[span_1](start_span)[span_1](end_span).
