# Fiche de synthèse AgriSense – groupe g02

## 1. Le besoin

Le maraîcher veut arroser selon l’humidité du sol, consulter ses mesures à distance et repérer les anomalies malgré une couverture réseau irrégulière. Deux exigences structurent le prototype. **EX4** place la décision d’arrosage sur la carte pour qu’elle puisse fonctionner sans broker. **EX5** impose une limite à la durée d’ouverture pour réduire le risque de sur-arrosage.

## 2. La chaîne

1. **Objet.** La sonde analogique est raccordée à A0. La carte filtre neuf lectures par médiane, convertit la mesure en pourcentage avec les références 2720 à sec et 1560 dans l’eau, puis produit un indicateur de qualité `q`. Elle commande sur D5 une LED qui simule la vanne.
2. **Passerelle.** La carte rejoint le réseau IP local par Wi-Fi. Cette liaison transporte les messages MQTT vers l’infrastructure de la salle.
3. **Service.** Le broker MQTT reçoit et redistribue les mesures sur `agrisense/g02/mesures` et le statut de connexion sur `agrisense/g02/etat`. La passerelle et le service peuvent être hébergés sur le même Raspberry Pi en salle.
4. **Application.** Node-RED s’abonne au broker via MQTT et présente les mesures sur un tableau de bord Web. Le programme fournit l’heure Unix si elle est disponible, sinon le temps écoulé depuis le démarrage, signalé par `sync=false`.

## 3. Les chiffres

- **Volume annuel.** À une publication toutes les 15 min, un objet envoie 96 messages par jour, soit 35 040 par an. Avec l’hypothèse du CM1 de 100 octets par message JSON, cela représente environ **3,5 Mo/an par objet** ou **105 Mo/an pour 30 objets**, hors en-têtes réseau et messages de statut.
- **Autonomie estimée.** Avec le scénario A du TD3, un cycle de 900 s comprend 8 s à 120 mA et 892 s à 6 mA. Le courant moyen vaut (120 × 8 + 6 × 892) / 900 ≈ **7,01 mA**. Une batterie de 2 600 mAh donnerait **371 h**, soit **15,5 jours**, contre 30 jours demandés. C’est une estimation avec sommeil entre les réveils. Le programme du TP ne met pas la carte en sommeil.

## 4. Les décisions

Sous **35 %**, l’automate ouvre la vanne. Au-dessus de **50 %**, il la ferme. L’écart entre les seuils évite les ouvertures et fermetures répétées quand la mesure fluctue. Le TP fixe une durée maximale de **10 s**, suivie d’une pause de **20 s** après un arrêt sur cette limite. Les valeurs terrain prévues sont de 10 min et 30 min. La vanne est fermée à l’initialisation et lorsqu’une mesure est signalée invalide (`q=1`). L’automate décide localement même sans broker, mais une opération réseau qui retarde la boucle peut aussi retarder la fermeture.

## 5. Ce que l’objet ne fait pas

La LED représente la commande de la vanne. Le prototype ne vérifie ni son mouvement ni le débit d’eau. Les mesures prises hors ligne ne sont pas stockées pour un envoi ultérieur. L’accéléromètre, le sommeil de la carte et le chiffrement MQTT ne sont pas mis en œuvre. Pour un déploiement, il faudrait notamment commander une vanne normalement fermée, rendre la limite d’ouverture indépendante du traitement réseau, sécuriser les échanges et mesurer l’autonomie avec la radio et l’actionneur. Les vérifications disponibles et les essais matériels encore à faire figurent dans le [rapport de tests](tests.md).
