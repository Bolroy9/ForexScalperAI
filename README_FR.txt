FOREX SCALPER AI — PROJET ANDROID DE DÉPART

Ce ZIP contient le code source d'une application Android native de tableau de bord.
Ce n'est PAS encore un APK et ce n'est PAS un robot connecté à Exness.

Ce que fait cette maquette :
- affiche le capital de configuration (20 USD) et le risque cible (0,5 %);
- montre les paires Forex envisagées;
- permet d'activer/désactiver une simulation visuelle locale.

Ce qui manque avant tout trading réel :
1. Un moteur Expert Advisor MT5 testé et compilé.
2. Un VPS pour exécuter MT5 et l'EA en continu.
3. Une passerelle backend sécurisée entre l'application Android et le VPS.
4. Authentification, chiffrement, journalisation, limites de risque et tests démo.
Ne placez jamais le mot de passe MT5 dans l'application ou dans un chat.

Pour générer l'APK :
- Ouvrir ce dossier dans Android Studio récent.
- Laisser Gradle synchroniser et télécharger les dépendances.
- Choisir Build > Build Bundle(s) / APK(s) > Build APK(s).
- L'APK debug sera généré dans app/build/outputs/apk/debug/.

Le bouton actuel est uniquement une simulation d'interface et ne passe aucun ordre.


COMPILATION DEPUIS UN TÉLÉPHONE UNIQUEMENT :
1. Dans Chrome Android, créer/connecter un compte GitHub.
2. Créer un nouveau dépôt (repository) et y téléverser le contenu de ce ZIP
   en conservant les dossiers et le fichier caché .github/workflows/build-apk.yml.
3. Ouvrir l'onglet Actions du dépôt et lancer "Build Android APK"
   (ou attendre le lancement automatique après l'envoi sur main).
4. Ouvrir l'exécution terminée, télécharger l'artefact
   ForexScalperAI-debug-apk, puis extraire l'APK sur le téléphone.
5. Android peut demander d'autoriser l'installation depuis cette source.

La compilation distante produit une APK de démonstration. Elle ne connecte pas
encore Exness et ne doit pas être utilisée pour du trading réel.
