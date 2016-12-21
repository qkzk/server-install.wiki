# Etablir un client VPN vers airvpn à l'aide d'OpenVPN

* installer openvpn normalemnt
* récupérer le fichier de config depuis [airvpn](https://airvpn.org/topic/11431-using-airvpn-with-linux-from-terminal/) (après s'être loggué), le placer à la racine de l'user principal
* screen un terminal
* `sudo openvpn airvpn.ovpn`
* CTRL+A, D
* on peut fermer le terminal

**to do**
ajouter une option de reconnection auto, bloquer deluge si openvpn ne tourne pas

# Etablir un serveur OpenVPN pour sécuriser les connections entrantes
**to do**