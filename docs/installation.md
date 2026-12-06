# Installation et intégrité

- PC Windows x64 ; versions compatibles à valider.
- Connexion Internet pour les téléchargements de modules.

Téléchargez uniquement depuis les [GitHub Releases officielles](https://github.com/LuKZyR/LuKZyR-HUB/releases), une fois l'exécutable publié.

## Vérification de la build 0.9.5

Depuis le dossier contenant l'exécutable, dans PowerShell :

```powershell
Get-FileHash .\LuKZyR-Hub-0.9.5.exe -Algorithm SHA256
Get-AuthenticodeSignature .\LuKZyR-Hub-0.9.5.exe
```

Comparez le résultat avec [l'empreinte SHA-256 de référence](../checksums/0.9.5.sha256). Taille du fichier : 883 200 octets.

Une empreinte vérifie l'intégrité, pas l'innocuité. Ne contournez pas les avertissements de sécurité. En cas de problème, ouvrez une [issue](https://github.com/LuKZyR/LuKZyR-HUB/issues) avec la version de Windows et du Hub, sans données personnelles.
