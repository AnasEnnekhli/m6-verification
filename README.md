# Vérification des reçus – Copropriété M6 Imm. 3

Page hors ligne de vérification des reçus de paiement (QR code + code de contrôle HMAC-SHA256).

- La page **ne contient ni clé secrète ni donnée de reçu** : sans le fichier de clé du bureau, elle ne peut ni valider ni fabriquer un code.
- La clé est choisie sur l'appareil (fichier `recus_hmac.key`) et reste mémorisée localement dans le navigateur ; rien n'est envoyé sur internet.
