# Modern IPTV Android TV - OTA Updates Repository

Dépôt public officiel pour la distribution et les mises à jour automatiques OTA (Over-The-Air) de l'application **Modern IPTV** pour Android TV et boîtiers X96.

## Dernière version publiée

- **Version** : `4.1.0-NATIVE-TVOS` (`versionCode 11`)
- **APK** : `app-debug.apk` (12 475 358 octets, signé avec `release.keystore`)
- **Manifeste** : `version.json` (https://raw.githubusercontent.com/yti4/modern-iptv-ota/main/version.json)

### Nouveautés 4.1.0-NATIVE-TVOS
- **Réseau & Direct TV** : résolution DNS Cloudflare DoH (1.1.1.1) avec repli système, relance automatique des flux Live `.ts` sur nœuds figés ou erreurs `409`/`429`/`502`/`503`, et bascule automatique vers HLS (`.m3u8`) en cas de blocage.
- **Tampon par chaîne & Latence** : mémorisation du mode (Sport `1.6s`, Standard `3.5s`, Anti-Coupures `10s`) par chaîne avec rattrapage doux en direct.
- **Stabilité & Sortie propre** : ajout de `CrashGuard` (Safe Mode si crashs répétés, logs rotatifs, délai Kiosk de 20 s après sortie volontaire par double-Retour) et libération immédiate du lecteur Media3 et des appels réseau à la fermeture.
