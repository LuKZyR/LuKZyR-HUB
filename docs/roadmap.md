# Feuille de route

Objectifs proposés, sans date de livraison annoncée.

## Hub

- [x] Distribuer la build 0.9.5 dans la [release publique v0.1](https://github.com/LuKZyR/LuKZyR-HUB/releases/tag/HUB) avec une [empreinte de référence](../checksums/0.9.5.sha256).
- [ ] Tester le Hub sur Windows 10 et 11 x64 : installation, annulation, lancement, mise à jour et suppression.
- [ ] Garder l’ancienne installation fonctionnelle si la mise à jour est annulée, interrompue ou rejetée.
- [ ] Fermer le Hub uniquement après l’ouverture effective d’Optimisation.
- [ ] Avant la suppression, proposer de terminer la session ou de restaurer les réglages ; préserver les sauvegardes.
- [ ] Documenter les droits nécessaires, les mises à jour et la désinstallation.
- [ ] Vérifier la signature du code et les alertes SmartScreen.

## Écosystème

- [ ] Game Config : profils graphiques multijeux, détection des jeux, sauvegarde et restauration.
- [ ] FPS Doctor : benchmarks reproductibles et frametimes.
- [ ] Network : mesures de latence et diagnostic réseau.

## Game Config — périmètre multijeux

Objectif : proposer des profils adaptés au matériel et aux jeux, sans limiter le module à Fortnite. Premier lot proposé : Fortnite et CS2. Valorant viendra ensuite, puis GTA V, Rocket League, Apex Legends et Warzone selon la validation. Aucun de ces jeux n’est annoncé comme compatible à ce stade.

- [ ] Détecter les jeux installés et leurs fichiers de configuration autorisés.
- [ ] Proposer des profils performance, équilibré et qualité.
- [ ] Prévisualiser les changements sans rien écrire ; n’appliquer que les réglages vérifiés pour chaque jeu.
- [ ] Sauvegarder avant écriture, vérifier le résultat, puis tester le retour aux valeurs initiales. Laisser les autres réglages intacts.
- [ ] Respecter les restrictions des jeux et des anti-cheats ; aucune modification des exécutables ni des protections.

## Principes

Préserver Defender, ne pas interférer avec les anti-cheats, privilégier les modifications réversibles et mesurer les performances.
