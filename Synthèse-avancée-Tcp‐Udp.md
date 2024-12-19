C'est quoi TCP ? 

Transmission Control Protocol (TCP) est l'un des principaux protocoles de la couche transport du modèle TCP/IP. Il est conçu pour garantir une communication fiable entre deux hôtes sur un réseau. Contrairement à d'autres protocoles comme UDP, qui se concentre sur la rapidité au détriment de la fiabilité, TCP assure une transmission fiable et ordonnée des données.

# TRANSP-1 : Les mécanismes mis en œuvre pour garantir la fiabilité de la transmission : 

Voici les différents mécanismes mis en œuvre pour le protocole tcp (Source WikiPedia, technique-ingenieur, fastercapital, ionos, schoolmouv.tv, eitca : https://search.brave.com/search?q=TCP+%3A+Les+m%C3%A9canismes+mis+en+%C5%93uvre+pour+garantir+la+fiabilit%C3%A9+de+la+transmission&source=web&conversation=3b645df70022a5aba1ade0&summary=1)

Mécanismes de fiabilité TCP

Selon les résultats de recherche, les mécanismes mis en œuvre par le protocole TCP pour garantir la fiabilité de la transmission sont les suivants :

1. **Numéros de séquence** : chaque octet de données envoyé via une connexion TCP est attribué un numéro de séquence. Lorsque les données sont reçues par la destination, TCP utilise ces numéros de séquence pour réassembler les données dans le bon ordre. Si des segments sont manquants ou reçus dans le désordre, TCP peut demander la retransmission des segments manquants en fonction des numéros de séquence.

2. **Messages d'accusé de réception (ACK)** : lorsque le destinataire reçoit un segment, il envoie un message d'accusé de réception (ACK) à l'expéditeur, confirmant la réception du segment. Si l'expéditeur ne reçoit pas d'ACK dans un certain délai, il suppose que les données ont été perdues ou corrompues pendant la transmission et lance la retransmission des données.

3. **Délais d'attente** : TCP utilise des minuteries pour suivre le temps aller-retour entre l'envoi d'un segment et la réception d'un accusé de réception. Si l'expéditeur ne reçoit pas d'accusé de réception dans le délai prévu, il retransmet les données pour garantir une livraison fiable. La valeur du délai d'attente est ajustée dynamiquement en fonction des conditions du réseau pour optimiser les performances et la fiabilité.

4. **Fenêtrage** : le fenêtrage est un mécanisme de contrôle de flux dans TCP qui permet de gérer la quantité de données envoyées entre l'expéditeur et le destinataire. TCP utilise une fenêtre glissante pour contrôler le flux de données, permettant à l'expéditeur de transmettre plusieurs segments avant de recevoir un accusé de réception. Ce mécanisme améliore l'efficacité et le débit tout en fournissant également des capacités de récupération d'erreur en permettant à l'expéditeur de retransmettre des segments spécifiques si nécessaire.

5. **Somme de contrôle** : TCP utilise une somme de contrôle pour détecter les erreurs de transmission. La somme de contrôle est calculée à partir de l'en-tête, des données utiles et du pseudo-en-tête d'un segment. Si la somme de contrôle reçue ne correspond pas à la somme de contrôle attendue, le destinataire peut considérer que le segment a été corrompu ou perdu pendant la transmission.

6. **Retransmission rapide (Fast Retransmit)** : si un segment est perdu ou corrompu, TCP peut utiliser un mécanisme de retransmission rapide pour réduire le temps d'attente avant de retransmettre le segment manquant.

7. **Congestion avoidance** : TCP utilise également des mécanismes pour éviter la congestion du réseau, tels que l'algorithme de démarrage lent (slow start) et l'algorithme d'évitement de congestion (congestion avoidance), pour ajuster la vitesse de transmission en fonction des conditions du réseau.

Ces mécanismes travaillent ensemble pour garantir la fiabilité de la transmission de données via le protocole TCP, en permettant de détecter et de corriger les erreurs, ainsi que de gérer la congestion du réseau.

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


## Utilisation de chat gpt pour vérification et amélioration de la synthèse : 

https://chatgpt.com/share/67643cf3-32a8-8007-970a-af88735d3502


