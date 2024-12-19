C'est quoi TCP ? 

Transmission Control Protocol (TCP) est l'un des principaux protocoles de la couche transport du modèle TCP/IP. Il est conçu pour garantir une communication fiable entre deux hôtes sur un réseau. Contrairement à d'autres protocoles comme UDP, qui se concentre sur la rapidité au détriment de la fiabilité, TCP assure une transmission fiable et ordonnée des données.

# TRANSP-1 : Les mécanismes mis en œuvre pour garantir la fiabilité de la transmission : 

Voici les différents mécanismes mis en œuvre pour le protocole tcp (Source WikiPedia, technique-ingenieur, fastercapital, ionos, schoolmouv.tv, eitca : https://search.brave.com/search?q=TCP+%3A+Les+m%C3%A9canismes+mis+en+%C5%93uvre+pour+garantir+la+fiabilit%C3%A9+de+la+transmission&source=web&conversation=3b645df70022a5aba1ade0&summary=1)

1. **Numéros de séquence** : les numéros de séquence sont utilisés pour ordonner les segments TCP reçus et détecter les données perdues.

2. **Sommes de contrôle** : les sommes de contrôle sont utilisées pour détecter les erreurs dans les segments TCP.

3. **Acquittements** : les acquittements (ACK) sont utilisés pour confirmer la réception des segments TCP par le destinataire.

4. **Fenêtre glissante** : la fenêtre glissante est utilisée pour contrôler le flux de données envoyées par l'émetteur et éviter la congestion du réseau.

5. **Retransmission** : si un segment TCP est perdu ou corrompu, le destinataire peut demander une retransmission.

6. **Mécanisme de temporisation** : le mécanisme de temporisation est utilisé pour déterminer le délai avant retransmission d'un segment TCP perdu.

7. **RTT (Round-Trip Time) estimation** : l'estimation du temps de parcours aller-retour (RTT) est utilisée pour ajuster le délai avant retransmission.

8. **Alpha (α) et Beta (β) coefficients** : les coefficients α et β sont utilisés pour pondérer les échantillons de RTT et calculer la moyenne pour ajuster le délai avant retransmission.

9. **Slow Start** : le démarrage lent (Slow Start) est utilisé pour éviter la congestion du réseau en limitant l'envoi de données initiales.

10. **Fast Retransmit** : le retransmit rapide (Fast Retransmit) est utilisé pour réduire le temps d'attente avant retransmission d'un segment TCP perdu.

11. **Fast Recovery** : la récupération rapide (Fast Recovery) est utilisée pour réduire la perte de données en cas de perte de segments TCP.

Ces mécanismes travaillent ensemble pour garantir la transmission fiable des données sur le réseau, en prenant en compte les erreurs, les pertes de segments et la congestion du réseau.

# TRANSP-2 : Les mécanismes de contrôle de congestion : 

Source urilisée (golabz, wikipedia, eugen.dedu.free, forge.npafi, docs.oracle : https://search.brave.com/search?q=TCP+%3A+Les+m%C3%A9canismes+de+contr%C3%B4le+de+congestion&source=web&conversation=d215f8b519146cafa790ed&summary=1)

1. **Seuil de débit (ssthresh)** : TCP définit un seuil de débit (ssthresh) au-dessus duquel la congestion risque de se produire. Ce seuil est exprimé en octets et est divisé par le Round Trip Time (RTT) pour obtenir le débit seuil.

2. **Fenêtre de congestion (cwnd)** : L'émetteur maintient une fenêtre de congestion (cwnd) qui indique le nombre maximum d'octets qu'il peut envoyer avant de recevoir un acquittement. Lorsque cwnd dépasse ssthresh, l'émetteur prend soin de ne pas causer de congestion.

3. **Slow Start** : Lorsqu'une connexion est établie, l'émetteur commence par envoyer des segments à un débit faible et graduellement augmente le débit en fonction des acquittements reçus. Cela permet de détecter les problèmes de congestion et de réduire le débit en conséquence.

4. **Congestion Avoidance** : Lorsque le débit est élevé et que des pertes de paquets sont détectées, l'émetteur réduit le débit pour éviter la congestion. Cela est réalisé en divisant la fenêtre de congestion (cwnd) par deux et en réinitialisant le compteur de débit.

5. **Fast Retransmit** : Lorsqu'un segment est perdu, l'émetteur retransmet immédiatement le segment suivant sans attendre le temps-out. Cela permet de réduire le temps de latence et d'améliorer la fiabilité de la transmission.

6. **Fast Recovery** : Lorsqu'un segment est perdu et que le Fast Retransmit est activé, l'émetteur réinitialise la fenêtre de congestion (cwnd) à sa valeur initiale et réduit le débit pour éviter la congestion.


# Analyse de traces : 

![image](https://github.com/user-attachments/assets/36e4128c-8135-4602-900a-fa62f485cbf7)

Dans cette image, on peut voir que je fais une requête de mon ip local vers la destination 52.223.192.54. 
Je le fais via le port source 443 qui représente HTTPS et le port de destination 59888 qui est un port éphémère client.

Grâce aux numéros de séquence donnée avec le Seq, et les accusés de réception, Ack montrent que la transmission est correctement structurée. 
Exemple : Seq=1489 ACK=1 ==> numéro de séquence et confirmation d'un segment reçu. 

On peut également voir sur certaine ligne la phrase `_TCP PDU reassembled in X_` (par exemple 18, 36) 
Illustre la fragmentation et le réassemblage des données à la couche de transport pour leur livraison correcte.(Cette explication a été demandée à chat gpt)

### Problèmes dans cette trace : 

![image](https://github.com/user-attachments/assets/174ed13b-1754-461c-b6d4-0061bc2ed1cc)

Duplication d'ACK : En effet, on peut voir sur la ligne 870 jusqu'à la ligne 873 la phrase **TCP Dup ACK 861#x ** Les erreurs peuvent indiquer un segment manquant ou un retard dans la réception des données par le destinataire. Suite aux erreurs (ACK en doublon), une retransmission rapide (Fast Retransmit) est déclenchée pour le segment manquant. Dans notre image, c'est le segment = 872669.



