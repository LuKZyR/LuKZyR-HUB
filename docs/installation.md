# Installation et intégrité

- PC Windows x64 ; versions compatibles à valider.
- Connexion Internet pour les téléchargements de modules.

Téléchargez `LuKZyR-Hub-0.1.exe` depuis la [release officielle v0.1](https://github.com/LuKZyR/LuKZyR-HUB/releases/tag/HUB). Ce fichier correspond à la build 0.9.5.

## Vérification de la build 0.9.5

Depuis le dossier contenant l'exécutable, dans PowerShell :

```powershell
Get-FileHash .\LuKZyR-Hub-0.1.exe -Algorithm SHA256
Get-AuthenticodeSignature .\LuKZyR-Hub-0.1.exe
```

Comparez le résultat avec [l'empreinte SHA-256 de référence](../checksums/0.9.5.sha256). Taille du fichier : 883 200 octets.

L’empreinte de référence conserve le nom d’origine de la build 0.9.5. Comparez les 64 caractères de l’empreinte SHA-256, pas les noms de fichier. Une empreinte vérifie l’intégrité, pas l’innocuité ni la signature. Ne contournez pas les avertissements de sécurité. En cas de problème, ouvrez une [issue](https://github.com/LuKZyR/LuKZyR-HUB/issues) avec la version de Windows et du Hub, sans données personnelles.

## Avant de supprimer Optimisation

Si une session de jeu est en cours, terminez-la dans Optimisation. Si vous voulez revenir à vos anciens réglages Windows, utilisez « Tout annuler » dans Optimisation et vérifiez le résultat avant de supprimer l’application. La suppression du dossier par le Hub ne remet pas les réglages Windows à leur état précédent.
