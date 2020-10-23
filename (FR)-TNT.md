# La TNT obligatoire pour TF1, M6 et Canal+

La TNT obligatoire pour TF1, M6 et Canal+
La freebox rev/mini4k grâce a un astucieux service de streaming de TNT, appelée option multiposte, permet de s'affranchir des limites imposées par les grands groupes privés (tf1, m6, canal+). Il est donc nécessaire de relier la box à la TNT, si vous voulez voir ces chaines apparaître sur Kodi, contrairement à une utilisation classique, au sein de la freebox player, qui, elle, peut s'en passer.

# Qualité du flux TNT

La TNT est reliée à la freebox player. Bien sur il faut d'abord s'assurer qu'elle soit complète dans la section dédiée du player avant de les voir apparaître sur Kodi. De fait, cela ne peut marcher si la player n'est pas en veille partielle, on ne peut pas l'éteindre. De même, pour bénéficier d'une bonne qualité de flux, il est essentiel d'avoir une bonne qualité de réseau local entre les deux freebox, à savoir: un câble réseau. Si vous reliez les deux freebox avec leur câble ethernet, assurez vous d'avoir complètement coupé le CPL, sinon ca n'aura aucun effet. Cela signifie ne rien brancher sur les prises ethernet des freeplugs, oui: en fonctionnement optimal, les deux freeplugs doivent clignoter en rouge.

# TNT sans freebox player

Plus rare et méconnu, avec la sortie de freebox os3.0 en 2014, il serait possible de brancher certaines clefs TNT usb, sur la server, et donc de s'affranchir complètement d'une freebox player. Bien sur, cela ne permet pas de s'affranchir de payer l'option TV sur certains abonnements TV : pour avoir la TNT, ou même le multiposte TV, il faut obligatoirement un forfait incluant la TV.

# BUG freebox rev/mini4k de la TNT

Pour diverses raisons, il arrive que la freebox ne présente plus la TNT sur son XML privé, alors qu'on les voit normalement dans le freebox player, mais donc qu'on ne les voit plus dans Kodi. C'est un bug qui n'a jamais été corrigé, il faut relancer la freebox server, puis relancer la recherche de chaines dans Kodi. Pour réinitialiser la freebox server correctement, on conseille de laisser une chaine de TNT affichée sur le player pendant qu'on reboot le server (cela n'a pas d'effet sur la TNT qui est programmée pour continuer d'afficher la TNT en cas de panne internet jusqu’à l’extinction). Il faut ensuite les relancer dans les paramètres de Kodi : \
`Paramètres` > `Enregistreur / TV` > `Général` > `Gestionnaire de chaînes`.

On peut aussi réinitialiser toutes les chaînes en cliquant `Effacer les données`.

# Pas de TNT sur POP

Free a officiellement indiqué que la pop player était incapable techniquement de permettre l’émission de son cordon TNT vers le multiposte.
