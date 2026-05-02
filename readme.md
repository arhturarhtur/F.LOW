Ce document constitue le rapport technique complet pour la conception d'un débitmètre nomade de précision destiné à l'étalonnage des buses de pulvérisation agricole.

---

# Rapport Technique : Débitmètre Nomade pour Buses de Pulvérisation

## 1. Description du Système

L'appareil est un instrument de mesure portatif conçu pour déterminer le débit réel des buses de pulvérisation (exprimé en L/min). Il repose sur la mesure du temps de remplissage d'un volume physique entre deux points de détection optique. Le principe repose sur la méthode du déplacement positif : la mesure du temps nécessaire pour remplir un volume physique prédéfini. Cette approche garantit une précision supérieure aux débitmètres à turbine, souvent affectés par la viscosité des fluides ou l'usure mécanique.

---

## 2. Architecture Mécanique

Le dispositif est construit autour d'un système de vases communicants :

- **Corps principal :** Un tube de diamètre **32 mm** recueille le flux de la buse.

- **Jonction :** Un raccord en "U" relie la base de l'admission au tube de mesure.

- **Chambre de mesure :** Un tube vertical de diamètre **16 mm**, ouvert à l'air libre, accueille les capteurs de niveau.

- **Procédure de vidange :** Le système est purgé manuellement par renversement de l'appareil entre chaque cycle de mesure.

![](https://github.com/arhturarhtur/F.LOW/blob/main/Dessin/dessinF.LOW.png)

---

## 3. Architecture Électronique (Hardware)

La sélection des composants est dictée par des impératifs de miniaturisation, de résistance chimique et de sobriété énergétique.

### 3.1. Unité de Traitement

Le microcontrôleur retenu est le **Seeed Studio XIAO ESP32-C3**.

- **Connectivité :** Support natif du Bluetooth 5.0 (BLE).

- **Énergie :** Batterie Li-ion 18650 rechargeable. Un interrupteur physique assure la coupure totale pour le stockage.

### 3.2. Capteurs de Niveau

Le système utilise deux capteurs optiques infrarouges (type **FS-IR1902D**) à 3 fils.

![](https://github.com/arhturarhtur/F.LOW/blob/main/Capteur.jpg)

- **Technologie :** Détection par réfraction du signal infrarouge dans un prisme.

- **Avantages :** Temps de réponse quasi instantané, absence de pièces mobiles et résistance aux produits phytosanitaires.

[Lien vers Aliexpress](https://fr.aliexpress.com/item/1005006001064338.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.4.35fb6a10NNjbcW&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=72636dea-0b31-40bc-a506-7c5f94d0433f&_t=gps-id%3ApcDetailTopMoreOtherSeller%2Cscm-url%3A1007.40050.354490.0%2Cpvid%3A72636dea-0b31-40bc-a506-7c5f94d0433f%2Ctpp_buckets%3A668%232846%238110%231995&pdp_ext_f=%7B%22order%22%3A%22267%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%2C%22fromPage%22%3A%22recommend%22%7D&pdp_npi=6%40dis%21EUR%213.29%213.29%21%21%213.76%213.75%21%402103963717771452390154565e7a1d%2112000035252256308%21rec%21FR%21%21ABX%211%210%21n_tag%3A-29910%3Bd%3Acf86111f%3Bm03_new_user%3A-29895&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A%7Cx_object_id%3A1005006001064338%7C_p_origin_prod%3A#nav-specification)

- **Interface :** Écran OLED 0.96" pour l'affichage local du débit (L/min) et de l'état du système.

### 3.3. Gestion de l'Énergie (Power Gating)

Le système optimise l'autonomie par une alimentation sélective :

- **Capteur Bas :** Alimenté en permanence dès l'allumage. Il sert de source d'interruption pour le réveil de l'unité centrale.

- **Capteur Haut et OLED :** Alimentés via un MOSFET Canal P (TP0610L) agissant comme interrupteur de ligne positive.

- **Stabilité Électrique :** * Un condensateur de **10 µF** est placé en sortie de MOSFET pour absorber l'appel de courant des périphériques.
  
  - Un condensateur de découplage de **100 nF** est installé au plus près de chaque capteur pour filtrer le bruit haute fréquence.

![](https://github.com/arhturarhtur/F.LOW/blob/main/KICAD/F.LOW/F.LOW.png)

## 4. Logique Logicielle et États

Le micrologiciel est structuré autour d'une machine à états finis pilotée par des interruptions matérielles (`attachInterrupt`) :

1. **État VIDE :** Les deux capteurs sont inactifs. L'écran affiche "VIDE". Le système entre en sommeil léger.

2. **État ACQUISITION :** L'eau atteint le capteur inférieur. Le chronomètre est déclenché via `micros()`. L'écran affiche "ACQUISITION...".

3. **État RÉSULTAT :** L'eau atteint le capteur supérieur. Le chronomètre s'arrête. Le débit est calculé, affiché et stocké en mémoire tampon.

4. **État VALIDATION :** L'utilisateur valide la mesure via un bouton ou l'interface tactile du smartphone pour déclencher l'envoi Bluetooth.

---

## 5. Modèle Mathématique et Étalonnage

### 5.1. Calcul du Volume (V)

Le volume de référence est défini par la géométrie du tube de mesure entre les deux points de détection :

$$
V=π⋅r2⋅L
$$

*(Où r est le rayon interne du tube de 16 mm et L la distance verticale entre les capteurs).*

### 5.2. Calcul du Débit (Q)

Le débit est converti en litres par minute selon la formule :

$$
Q=(Tsec​Vml​​)⋅0,06
$$

### 5.3. Étalonnage

La précision du système est garantie par une procédure de calibration logicielle via l'application smartphone :

1. **Mesure de référence :** L'opérateur effectue une mesure sur une source de débit stable.

2. **Collecte physique :** Simultanément, le volume d'eau est recueilli dans un récipient gradué ou pesé sur une balance de précision (1 g=1 ml) pendant une minute.

3. **Correction :** La valeur réelle (ex: 1,25 L/min) est saisie dans l'application.

4. **Calcul du coefficient :** L'application calcule l'écart avec la mesure de l'appareil et met à jour la constante de volume (V) stockée dans le profil du débitmètre.
   
   - *Nouvelle Constante = Ancienne Constante × (Débit Réel / Débit Mesuré)

---

## 6. Communication et Gestion des Données

### 6.1. Transmission Bluetooth Low Energy (BLE)

Les données sont transmises via le protocole GATT. Le XIAO agit en tant que serveur BLE, exposant les mesures sous forme de caractéristiques lues par le smartphone de l'opérateur.

### 6.2. Interface Utilisateur (PWA)

L'interface est une **Progressive Web App (PWA)** utilisant la **Web Bluetooth API**.

- **Mode Hors-ligne :** En zone blanche, les mesures sont stockées localement dans le navigateur via **IndexedDB** (via la bibliothèque Dexie.js).

- **Synchronisation :** Une fois la connexion réseau rétablie, les données sont poussées vers le serveur central.

### 6.3. Structure de la Base de Données (Relationnelle)

Le stockage final est assuré par un système type **MariaDB** ou **PocketBase**, structuré pour le suivi agricole :

- **Propriétaires :** Identité du client.

- **Matériels :** Modèles de tracteurs et de pulvérisateurs (incluant largeur de rampe et nombre de buses).

- **Inspections :** Données de session (date, pression, vitesse prévue).

- **Mesures :** Débit individuel par buse et calcul du volume à l'hectare (L/ha).

---

### 6.4. Structure de la BDD

#### Table : `proprietaires`

- `id` (INT, Clé primaire)

- `raisonSociale` (VARCHAR)

- `commune` (VARCHAR)

- `email` (VARCHAR)

#### Table : `materiels` (Tracteurs et Pulvérisateurs)

- `id` (INT, Clé primaire)

- `proprietaire_id` (Clé étrangère vers `proprietaires`)

- `type` (ENUM: 'Tracteur', 'Pulvérisateur')

- `marque_modele` (VARCHAR)

- `identification` (VARCHAR)

#### Table : `inspections` (La session de test)

- `id` (INT, Clé primaire)

- `materiel_id` (Clé étrangère vers `materiels`)

- `date_heure` (DATETIME)

- `vitesse_prevue` (FLOAT) — *Vitesse théorique d'avancement*

- `pression_test` (FLOAT) — *Pression en bar lors du test*

- `resultat_l_ha` (FLOAT) — *Le calcul final*

- `synced` (BOOLEAN) — *Pour la gestion zone blanche*

#### Table : `mesures_buses` (Le détail)

- `id` (INT)

- `inspection_id` (Clé étrangère vers `inspections`)

- `num_buse` (INT) — *Position 1, 2, 3... sur la rampe*

- `debit_mesure` (FLOAT) — *Valeur envoyée par le XIAO
  
  ## 7. Préconisations de Fabrication

- **Étanchéité :** Utilisation de joints toriques ou de silicone sur les filetages des capteurs pour prévenir toute fuite vers l'électronique.

- **Anti-rebond :** Mise en œuvre d'un filtre logiciel (debounce) pour éviter les déclenchements intempestifs liés aux turbulences du liquide.

- **Protection :** Boîtier étanche (IP65) avec fenêtre transparente pour l'écran, protégeant contre les projections accidentelles lors de la pulvérisation.
