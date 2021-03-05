Le pvr.freebox nécessite de valider une autorisation sur l'écran de la freebox rev/mini4k pour fonctionner, en cas de bug d'affichage, essayez de relancer le plugin ou simplement de valider en appuyant sur le bouton tactile droite sur la freebox.
![Autorisation freebox](https://ninjaw.files.wordpress.com/2019/02/20190120_142241.jpg)

En cas d'anomalie il faut supprimer le fichier `~/.kodi/userdata/addon_data/pvr.freebox/app_token.txt`
et révoquer les droits dans Freebox OS. Les autorisations seront demandées au lancement suivant.
Si l'autorisation a rencontré un timeout une première fois, elle ne sera pas demandée à nouveau et il faudra aller la supprimer dans Freebox OS.