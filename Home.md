Welcome to the Rapport_ROB4_GRESSARD_GIAU wiki!
Ici se trouve le rapport final
[Rapport_final_GRESSARD_GIAU.pdf](https://github.com/user-attachments/files/19719418/Rapport_final_GRESSARD_GIAU.pdf)

Voici le code Arduino 

[Arduino_jetson.pdf](https://github.com/user-attachments/files/19726907/Arduino_jetson.pdf)


Le code de la Jetson se situe dans le dossier "code" de celle-ci. Le fichier s'appelle "test.py"

Pour exécuter ce code, il faudra au préalable se mettre dans l'environnement virtuel dédié en exécutant les commande suivantes "cd venv" et "source myenv/bin/activate". Ensuite il faudra autoriser l’accès aux périphériques afin de récupérer les images de la caméra, il faudra donc exécuter les commandes suivantes "ll /dev/ttyUSB0", "chmod 777 !$" et "sudo !!" 