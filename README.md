# AgriSense - TP Final : L'objet qui mesure, publie et décide

Système d'irrigation connectée intelligent basé sur microcontrôleur (architecture WiFiNINA). L'objet réalise des mesures de l'humidité du sol filtrées, publie son état et sa télémétrie sur un broker MQTT, et gère de manière autonome l'arrosage grâce à un automate de décision local (Edge Computing), garantissant un fonctionnement continu même en cas de rupture de la connexion réseau.

---

## 1. Câblage Matériel

| Composant | Broche Arduino | Détails de connexion |
| :--- | :--- | :--- |
| **Sonde d'humidité** (ou potentiomètre) | `A0` (Entrée analogique) | VCC $\rightarrow$ `3.3V`, GND $\rightarrow$ `GND`, Signal $\rightarrow$ `A0` |
| **Vanne d'irrigation** (LED indicatrice) | `D5` (Sortie numérique) | `D5` $\rightarrow$ Résistance de $220\,\Omega$ $\rightarrow$ Anode (+), Cathode (-) $\rightarrow$ `GND` |

---

## 2. Valeurs de Calibration (TP1)

La conversion analogique-numérique s'effectue sur 12 bits (valeurs brutes de $0$ à $4095$) :

- **`SOL_SEC`** : `2720` (relevé de la sonde à l'air libre)
- **`SOL_HUMIDE`** : `1560` (relevé de la sonde immergée dans l'eau)

### Formule de calcul de l'humidité :
$$\text{humidité (\%)} = \text{constrain}\left(\frac{\text{SOL\_SEC} - \text{brut}}{\text{SOL\_SEC} - \text{SOL\_HUMIDE}} \times 100.0,\; 0.0,\; 100.0\right)$$

Un indicateur de validité de mesure `q` est évalué à chaque acquisition :
- $q = 0$ : Mesure valide et stable.
- $q = 1$ : Mesure invalide (sonde déconnectée, valeur hors limites ou dispersion des 9 échantillons supérieure à $300$).

---

## 3. Constantes Temporelles et Paramètres

Les constantes temporelles sont configurées avec des durées courtes pour le banc de test en TP et documentées pour un déploiement réel sur le terrain :

| Constante | Valeur en TP | Valeur Terrain | Rôle |
| :--- | :--- | :--- | :--- |
| `PERIODE` | `2000` ms ($2\text{ s}$) | `900000` ms ($15\text{ min}$) | Fréquence d'échantillonnage et de publication |
| `DUREE_MAX` | `10000` ms ($10\text{ s}$) | `600000` ms ($10\text{ min}$) | Sécurité anti-noyade : durée max d'une irrigation |
| `DUREE_PAUSE` | `20000` ms ($20\text{ s}$) | `1800000` ms ($30\text{ min}$) | Pause pour laisser l'eau s'infiltrer |
| `SEUIL_BAS` | `35.0` % | `35.0` % | Seuil en-dessous duquel l'irrigation s'active |
| `SEUIL_HAUT` | `50.0` % | `50.0` % | Seuil au-dessus duquel l'irrigation s'arrête |

---

## 4. Automate de Décision (Machine à États)

L'automate local assure une autonomie totale (décision réflexe locale indépendante du cloud) :

```text
               +-------------------------------------------------+
               |                                                 |
               v                                                 |
         +-----------+      sol < SEUIL_BAS      +--------------+|
         |   REPOS   | ------------------------> |  IRRIGATION  ||
         +-----------+                           +--------------+|
               ^                                   |          |  |
               |                                   |          |  |
               | duree >= DUREE_PAUSE              |          |  |
               |                                   |          |  |
         +-----------+     duree >= DUREE_MAX      |          |  |
         |   PAUSE   | <---------------------------+          |  |
         +-----------+                                        |  |
               ^                                              |  |
               |                                              |  |
               +----------------------------------------------+  |
                             sol > SEUIL_HAUT                    |
                                                                 |
   [ n'importe quel état ] --( q != 0 )--> [ DEFAUT ] -----------+
                                                (revient en REPOS dès q == 0)
```

- **`REPOS`** : La vanne est fermée. Si `sol < SEUIL_BAS`, passage en `IRRIGATION`.
- **`IRRIGATION`** : La vanne est ouverte. Si `sol > SEUIL_HAUT`, l'arrosage a suffi $\rightarrow$ retour en `REPOS`. Si `duree >= DUREE_MAX`, sécurité anti-sur-arrosage $\rightarrow$ basculement en `PAUSE`.
- **`PAUSE`** : La vanne est fermée. Lorsque `duree >= DUREE_PAUSE`, retour en `REPOS` pour réévaluer le besoin en eau.
- **`DEFAUT`** : Si une anomalie de sonde est détectée ($q \neq 0$), la vanne est immédiatement fermée. Retour en `REPOS` dès que $q = 0$.

---

## 5. Configuration et Sujets MQTT

- **Compte groupe** : `g02`
- **Broker MQTT** : `172.20.10.2:1883`
- **Identifiant client (`ID_OBJET`)** : `agrisense-g02`

### Tableau des Sujets MQTT :

| Sujet | Type | Payload exemple | Rétention (*retain*) | Description |
| :--- | :--- | :--- | :--- | :--- |
| `agrisense/g02/mesures` | Publication | `{"sol":47.3,"q":0,"etat":"REPOS","timestamp":1730881234,"sync":true}` | `false` | Télémétrie périodique (humidité, qualité, état de l'automate, timestamp en secondes, indicateur de synchronisation NTP) |
| `agrisense/g02/etat` | Statut / LWT | `en ligne` / `hors ligne` | `true` | Disponibilité de l'objet sur le réseau |

---

## 6. Comment Téléverser le Projet

### Prérequis logiciels dans Arduino IDE :
1. Installer la carte cible (ex. : **Arduino SAMD Boards** pour Arduino Nano 33 IoT).
2. Installer les bibliothèques officielles via le gestionnaire de bibliothèques (`Ctrl + Shift + I`) :
   - **`WiFiNINA`**
   - **`ArduinoMqttClient`**

### Configuration des secrets :
Créer ou compléter le fichier `agrisense_final/secrets.h` avec vos identifiants réseau :
```c
#define WIFI_SSID "nom_du_reseau"
#define WIFI_PASS "mot_de_passe_wifi"
#define MQTT_USER "g02"
#define MQTT_PASS "votre_mot_de_passe_mqtt"
```

### Téléversement :
1. Brancher la carte en USB.
2. Ouvrir `agrisense_final/agrisense_final.ino`.
3. Sélectionner le bon port série et la carte dans **Outils > Port** et **Outils > Type de carte**.
4. Cliquer sur **Téléverser** (`Ctrl + U`).
5. Ouvrir le moniteur série réglé sur **115200 bauds** pour observer les logs de connexion et les mesures.

### Vérification avec le client Mosquitto :
Depuis un terminal sur le même réseau :
```bash
mosquitto_sub -h 172.20.10.2 -u g02 -P <VOTRE_MOT_DE_PASSE> -t "agrisense/g02/#" -v
```

---

## 7. Les Quatre Réflexes de Conception IoT

1. **État sûr immédiat au démarrage (`setup()`)** :
   La première instruction exécutée est `pinMode(LED_VANNE, OUTPUT); digitalWrite(LED_VANNE, LOW);`. Avant toute initialisation lente (Wi-Fi, calibration, moniteur série), la vanne est physiquement forcée à l'état fermé. En cas de reboot inattendu, aucun arrosage incontrôlé ne peut survenir.

2. **Source unique de vérité pour l'actionneur** :
   La fonction `changerEtat(Etat nouveau)` est l'unique endroit du code qui pilote la broche `LED_VANNE`. Cela garantit la cohérence entre la variable d'état et le composant matériel, évitant les effets de bord ou commandes concurrentes.

3. **Boucle principale non bloquante** :
   La boucle `loop()` est cadencée avec `millis()`. Le seul `delay(2)` autorisé se trouve dans la boucle d'acquisition analogique (9 lectures consécutives, soit $18\text{ ms}$ au total). Ce délai minime est nécessaire pour laisser le condensateur d'échantillonnage-blocage (*Sample & Hold*) du convertisseur analogique-numérique (ADC) se stabiliser entre deux mesures consécutives.

4. **Hygiène de sécurité et gestion des identifiants** :
   Aucun identifiant, clé ou mot de passe n'est écrit en dur dans le code source principal. Tous les secrets sont confinés dans `secrets.h`, exclu du gestionnaire de versions Git via `.gitignore`.

