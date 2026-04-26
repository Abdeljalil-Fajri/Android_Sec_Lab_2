Rapport de Laboratoire : Rooting d'un Android Virtual Device (AVD)
Ce document résume la procédure technique suivie pour obtenir les privilèges superutilisateur (root) et l'accès en écriture sur la partition système d'un émulateur Android.

1. Configuration de l'environnement
Avant de commencer, les chemins d'accès au SDK Android ont été ajoutés aux variables d'environnement système (PATH) pour permettre l'exécution globale des outils :

...\Android\Sdk\emulator

...\Android\Sdk\platform-tools

2. Procédure de Rooting et Déverrouillage
Étape A : Identification et lancement
L'identifiant de l'appareil virtuel est récupéré, puis l'émulateur est lancé avec le flag autorisant la modification du système de fichiers.

Bash
emulator -list-avds
emulator -avd Pixel_6 -writable-system
Étape B : Élévation des privilèges et désactivation de Verity
Pour modifier les partitions protégées sur les images récentes (API 29+), le mécanisme d'intégrité dm-verity doit être désactivé après avoir activé le mode root sur le démon ADB.

Bash
adb root
adb disable-verity
adb reboot
Étape C : Remontage de la partition système
Après le redémarrage, la partition /system est remontée en mode lecture-écriture (RW).

Bash
adb root
adb remount
3. Vérification des privilèges
La commande suivante permet de confirmer que l'utilisateur actuel possède l'UID 0 (root) et que l'état de sécurité du démarrage est compromis (état "orange").

Bash
adb shell id
adb shell getprop ro.boot.verifiedbootstate
4. Journalisation des activités
Conformément aux bonnes pratiques de sécurité, les logs de l'opération ont été exportés pour archivage et preuve de succès.

Bash
adb logcat -d > logcat_root_check.txt

Conclusion
L'environnement est désormais prêt pour des tests de sécurité avancés. La partition système est accessible en écriture et le serveur ADB opère avec les privilèges les plus élevés.
