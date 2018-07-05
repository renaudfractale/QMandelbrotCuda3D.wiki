= Présentation =

QMandelbrotCuda3D est un logiciel de calcul de fractals à partir des quaternions. Avec quelques paramètres, il crée un nuage de point. Un traitement avec le scripte txt2stl permet de créer le maillage et ainsi obtenir un objet 3D.

= Prérequis : =

Il y a des prérequis pour utiliser QMandelbrotCuda3D.

== Logiciel / OS : ==

QMandelbrotCuda3D est programmé sur W10 avec les dernières mise à jours. Le code est compatible Linux mais avec des adaptions.

== Matériel : ==

QMandelbrotCuda3D est en cuda, donc uniquement compatible avec des cartes graphique nvidia Kepler ou Pascal afin de bénéficier des fonctionnalités de la mémoire Unifiée (Unified Memory).

De même, je conseil d’avoir deux cartes graphiques, une pour les applications et l’autre pour les calculs intensifs.

Si vous ne savez pas combien de carte graphiques sont détectables, lancez le scripte Help.cmd.

[[File:media/image1.PNG|604x341px]]

== Logiciels complémentaires (non indispensable) ==

Vous avez besoin de deux logiciels complémentaires :

* CloudCompare : il permet de visualiser le fichier txt généré par QMandelbrotCuda3D
** Il est conseillé pour afficher les fractales non filtrées, car il accepte des fichiers avec 2 milliards de point maximum.
** Site officiel : [http://www.danielgm.net/cc/ <span class="underline">www.danielgm.net/cc/</span>]
* MeshLab : il permet de faire le maillage, le scripte txt2stl utilise plus précisément le serveur MeshLab 
** Il est conseillé pour maillé les fractales filtrées, car l’affichage est limité en terme de nombres de point.
** Site officiel : [http://www.meshlab.net/ <span class="underline">http://www.meshlab.net/</span>]

Mode d'emploi :

== Installation de QMandelbrotCuda3D ==

Décompresser l’archive dans le dossier QMandelbrotCuda3DV_0.1

== Installation des logiciels complémentaires ==

Allez sur le site de CloudCompare et de MeshLab  pour les installer.

== Phase de test de QMandelbrotCuda3D ==

=== Génération des données ===

Afin de tester l’installation, lancer le scripte :

* Test_dev0.cmd si vous avez une seule carte graphique
* Test_dev1.cmd si vous avez deux cartes graphiques

Le test consiste à faire une simulation rapide afin d’obtenir ceci :

[[File:media/image2.PNG|604x174px]]

Vous obtenez quatre fichiers avec la même Racine « OutputFile », mais avec 4 extensions différentes :

* .csv : Fichier tableur, s’ouvre avec Excel. Il contient la liste des points et l’itération correspondante. Attention sans filtre, le fichier peut dépasser rapidement le million de ligne (limite de Excel)
* .histo : histogramme des points, permet de connaitre la répartition des points en fonction de leurs itération maximale. Il s’ouvre avec Excel.
* .stat : statistique de la simulation, il synthétise :
** Les paramètres de la simulation.
** La ligne de commande à lancer pour réexécuter la simulation.
** Les points limites (min, max) ayant une itération supérieure à 0.
* .txt : Fichier de la liste des points (X,Y,Z), utiliser pour la visualisation et le traitement

=== Visualisation des données ===

==== Aperçu 3D de la fractale avec CloudCompare ====

# Lancer CloudCompare
# Ouvrir le fichier « OutputFile.txt »
#* File --&gt;Open --&gt;OutputFile.txt
#* Cliquer sur Open
# Une fenêtre de configuration apparait, cliquer sur « Apply »
#* [[File:media/image3.PNG|511x304px]]
# Vous pouvez maintenant visualiser la forme du contour de la fractale.
#* [[File:media/image4.PNG|482x371px]]

==== Analyse des statistiques : ====

# Ouvrir le fichier « OutputFile.stat » avec le Bloc-notes
# Vous devriez voir cet écran :
#* [[File:media/image5.PNG|494x209px]]
# Dans la partie « Parameter Current », vous avez tous les paramètres utilisé pour la simulation, même ceux qui sont fixés en dure dans le programme, comme par exemple itermax,Rmax …
# Dans la seconde partie, vous avez la ligne de commande avec les arguments pour reproduire la simulation.
# Dans la dernière partie vous avec les limites mini et maxi des points de la fractale.

