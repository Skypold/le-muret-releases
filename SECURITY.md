# Sécurité

## Signaler une faille

Merci de ne pas la publier. Écris en privé au Créateur sur le [Discord du Muret](https://discord.gg/7C6tNtNkBY), avec la version et les étapes pour la reproduire. Seule la dernière version est corrigée.

*Please report vulnerabilities privately to the "Créateur" on our Discord, with the version and steps to reproduce.*

## Ce que fait Le Muret pour te protéger

- **Rien ne part de ton PC.** Pas de compte, pas de statistiques. Le Muret se connecte seulement à GitHub pour les mises à jour, et à GitHub et PyPI quand tu télécharges une voix.
- **Il n'écoute que ton PC.** L'accès depuis le réseau est désactivé par défaut. Activé, il demande une clé et reste en lecture seule. Le téléphone en second écran, à activer aussi, ne reçoit que les chiffres en direct : ni tes sessions, ni tes réglages.
- **Les sites web ne peuvent pas lui parler.** L'origine de chaque requête est vérifiée.
- **Les mises à jour sont vérifiées.** Le fichier doit correspondre à l'empreinte SHA-256 publiée sur GitHub.
- **Le tour envoyé à un ami ne contient que ce tour**, avec le nom que tu choisis de montrer.
- **Les fichiers reçus sont contrôlés.** Taille, noms et contenu, sans jamais écraser tes données.

## Limites connues

- LeMuret.exe n'a pas de signature numérique payante : Windows peut afficher un avertissement au premier lancement. Télécharge-le seulement depuis [les versions officielles](https://github.com/Skypold/le-muret-releases/releases/latest).
- Pour vérifier ton fichier : `Get-FileHash LeMuret.exe` dans PowerShell, à comparer à l'empreinte affichée sur la page de la version.
- L'accès réseau et le téléphone en second écran, optionnels, ne sont pas chiffrés : à réserver à ton réseau personnel.
