# Etablir un client VPN vers airvpn à l'aide d'OpenVPN

* installer openvpn normalement : `sudo apt-get install openvpn`
* récupérer le fichier de config depuis [airvpn](https://airvpn.org/topic/11431-using-airvpn-with-linux-from-terminal/) (après s'être loggué), le placer à la racine de l'user principal, le déplacer à la racine de l'user principal (ou ailleurs)
* screen un terminal : `screen` (puis `ENTER` si c'est la première fois) 
* lancer le script `sudo openvpn airvpn.ovpn`. (...) `Wed Dec 21 20:45:02 2016 Initialization Sequence Completed` 
* CTRL+A, D pour se détacher de l'écran
* on peut fermer le terminal
* `screen -r` pour récupérer le terminal
* `CTRL+C` pour arrêter openvpn

**to do**
ajouter une option de reconnection auto, bloquer deluge si openvpn ne tourne pas

# Etablir un serveur OpenVPN pour sécuriser les connections entrantes
**to do**

# Solution fin 2018 : Nordvpn

Utilise soit un soft perso (qui semble encapsuler openvpn) soit une configuration particulière d'openpvn
Dans tous les cas c'est assez robuste mais demande de rebooter après une mise à jour majeure. Pénible sur un nas...