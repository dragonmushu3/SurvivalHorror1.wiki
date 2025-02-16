ODT source and older versions:
[BlackDeath_Methode_StaticMesh_v0.6.pdf](https://github.com/user-attachments/files/18816466/BlackDeath_Methode_StaticMesh_v0.6.pdf)
[BlackDeath_Methode_StaticMesh_v0.7.1.pdf](https://github.com/user-attachments/files/18816467/BlackDeath_Methode_StaticMesh_v0.7.1.pdf)
[BlackDeath_Methode_StaticMesh_v0.7.pdf](https://github.com/user-attachments/files/18816468/BlackDeath_Methode_StaticMesh_v0.7.pdf)
[BlackDeath_Methode_StaticMesh.odt](https://github.com/user-attachments/files/18816469/BlackDeath_Methode_StaticMesh.odt)







Présentation 
Afin de recréer un environnement 3D dans un moteur de jeu vidéo on doit créer des assets. Un asset est un objet reconnu par le moteur qui comprend plusieurs éléments de code et de logique. Ça pourrait être par exemple un tonneau placé quelque part dans le niveau, compris avec des collisions ou autre logique de jeu associe (physique etc.). 
En tant qu’artistes 3D, les éléments qui nous concernent sont le mesh, les coordonnées UV et les textures.
Ce document explique comment s’y prendre pour fabriquer ces éléments pour un asset particulier d’Unreal Engine appelé Static Mesh. Cet asset est appelé statique car il ne sera pas déformé, ou animé. On se servira des logiciels Autodesk Maya 2023.2, Pixologic Zbrush 2022.0.2 et Adobe Substance 3D Painter 8.3.1.
Pour la suite du document, imaginons qu’on nous ai demande de faire un static mesh de ce bougeoir avec sa bougie:





I Modélisation du Mesh
Le mesh (maillage en français) d’un Static Mesh correspond au nœud Shape d’un objet Maya. Dans l’exemple en dessous j’ai créé un cube dans ma scène. Nous pouvons voir dans l’Attribute Editor a droite une fenêtre appelée pCubeShape1, il s’agit du nœud qui contient les positions de tous les vertices du mesh, et les informations sur comment ils sont reliés par des faces.


C’est en fait ce a quoi l’on pense en premier lorsqu’on pense modèle 3D. Pour l’instant, ce mesh n’a ni coordonnées UV, ni textures.


a. References
Avant de commencer a modéliser le mesh du static mesh demandé, il faut se faire une petite collection de references photographiques desquels s’inspirer pour assurer la qualité et les proportions de la modélisation.
Par contre dans notre exemple, nous n’avons qu’une seule image qu’on va suivre.
b. Setup de la scène Maya
Pour s’assurer que le modèle 3D aura la bonne taille dans le moteur de jeu, nous allons ajuster la taille du Grid au sol. Pour se faire il faut ouvrir le menu Display→Grid en cliquant sur la petite boite a droite ouvrant les options du Grid.

Une unité dans Maya représente 1cm. J’ai donc un grid qui fait un mettre carre de surface, avec des lignes tous les 5cm, sans subdivisions (ce qui veut dire que les carres ne sont pas divises, chaque carre fait bel et bien 5 centimètres carres de surface). Cela me semble une bonne taille pour un objet relativement petit.
c. Modélisation du bougeoir
Je vais modéliser la plus grosse partie du bougeoir avec des méthodes Hardsurface/Box Modelling et avec un workflow Subdiv, en faisant une forme simple que je vais subdiviser (smooth) par la suite.
Je pars donc d’un cylindre, et je réduis le nombre de edges sur ses cotes dans l’Attribute Editor en cliquant sur la fenêtre du nœud “polyCylinder1”. Attention, si vous effacez l’historique du cylindre vous n’aurez plus accès a ce nœud.

Après avoir effacé les triangles en haut et en bas du cylindre, je continue avec une série de extrudes et scales en essayant au mieux de garder les proportions et en m’imaginant les arrondis que j’aurais après avoir subdivisé mon mesh.












Je peux d’ailleurs avoir un aperçu du look après subdivision (fonctionnalité appelée Smooth Preview) en appuyant sur la touche 3 du pave numérique avec mon mesh sélectionné. Pour revenir sur le vrai mesh, il faut faire pareil en appuyant sur la touche 1 du pave numérique.




Je continue donc mes extrusions de la même manière



Ensuite je vais commencer a créer l’anneau qu’on utilise pour tenir le bougeoir. Je commence par prendre un cylindre auquel j’enlève le haut et le bas, que je renverse et place au centre de la ou sera l’anneau. Je lui donne un nombre plus grand de divisions sur son axe, car je ne compte pas subdiviser cette partie la du bougeoir. Je duplique ce cylindre et je scale le duplicata.
Je m’aperçois d’un problème : Ce deuxième cylindre ne pointe pas dans le bon sens, les normales de ses faces sont vers l’extérieur mais nous on veut qu’elles soient vers le centre de l’anneau. En sélectionnant les deux cylindres et en choisissant Display→Polygons→Face Normals nous pouvons vérifier cela.
En effet pour tout modèle 3d nous voulons que les normales de toutes les faces pointent vers l’extérieur du volume de l’objet. C’est nécessaire pour que le calcul du shading (la lumière) soit effectué correctement, et l’illusion d’un objet réel soit gardée. Je vais donc sélectionner le cylindre intérieur et choisir Mesh Display→Reverse pour corriger l’orientation des normales. On s’aperçoit que l’illumination de l’anneau est maintenant comme attendue.
(Vous pouvez maintenant sélectionner les deux cylindres choisir Display→Polygons→Face Normals pour enlever les flèches vertes.)
Je vais ensuite Combine les deux cylindres en un seul objet pour pouvoir Bridge les hauts et bas des cylindres ensemble. (shift et clique droit enfoncé avec les 2 edge-loops sélectionnés pour faire apparaître le menu)












Je extrude le bas de la forme pour rattacher a la partie principale du bougeoir.
Pour la petite forme sur la partie supérieure de l’anneau qu’on voit sur la photo, je vais ajouter deux edge loops comme ceci:


Je vais les sélectionner et choisir Edit Edge Flow dans le menu contextuel (shift + clique droit enfoncé) afin de passer de de ceci a cela.

Puis je tire sur le edge du milieu pour commencer a faire sortir la forme. Je sélectionne les edges d’à coté sur lesquels je refais un coup de Edit Edge Flow pour arrondir.
(Si ça marche pas faites un Delete History)
Et je finis par un Edit Edge Flow sur le edge du milieu pour raffiner l’arrondi encore plus.


Pour finaliser l’anneau nous allons Bevel ses edges pour lui donner un aspect plus doux.

Nous allons aussi corriger le N-gon que le Bevel a crée avec le Multi-Cut. Ici les triangles quelques triangles n’est pas problématique, car cela ne nous empêche pas de modéliser efficacement (on est à la fin pour l’anneau) ni de déplier les UV. Ne pas oublier de le faire de l’autre coté aussi !











Maintenant que l’anneau est fini on peut donc faire un Smooth sur la partie principale que nous avions modélisé avant



Nous avons donc modélisé le Mesh du bougeoir. On peut assembler l’anneau avec la petite assiette et se préparer a commencer la modélisation de la bougie.

d. Modélisation de la bougie
	i. Sculpture
Pour modéliser la bougie nous allons utiliser une autre technique. Nous allons sculpter la bougie sur Zbrush, après avoir créé une forme de base sur maya. Je vais donc créer un cylindre dans, ce qui va me suffir pour importer dans Zbrush.

Nous allons sélectionner la bougie, le bougeoir et l’anneau et les exporter en fbx (c’est mieux que le format obj car il est plus optimisé en taille, c’est un format binaire qui ne perd pas son temps a être lisible par un être humain.). File→Export Selection

Maintenant nous allons ouvrir Zbrush. Le logiciel est un petit peu moins intuitif que Maya selon moi (ce qui semblait au premier abord impossible j’avoue). Ceci dit, c’est le meilleur logiciel de sculpture de loin si ce n’est pour une première très bonne raison: il peut gérer le plus grand nombre de polygones de travail de tous les autres logiciels. Plus on peut avoir de polygones en une fois sur notre modèle, moins on est obligé de le scinder en plusieurs parties pour travailler dessus, c’est un gain de temps énorme.



Lorsque vous lancez Zbrush pour la première fois il y a une fenêtre News qui apparaît. Cette fenêtre est relativement inutile et une perte de temps a fermer a chaque démarrage, je recommande de cliquer sur l’icône en forme d’engrenage en haut a droite de cette fenêtre et choisir Show if News Updated. Vous ne verrez cette fenêtre qu’une fois a chaque update du logiciel, plutôt qu’ à chaque démarrage.
Votre écran ressemblera probablement a ceci, après avoir ferme la fenêtre de News:
Vous pouvez fermer la grande fenêtre contenant des icônes et des dossiers en appuyant sur la touche “,” du clavier.
On va maintenant pouvoir importer notre modèle 3D que nous avions exporté tout à l’heure. On trouve cette fonctionnalité dans le menu (Zbrush appelle les menus des “Palettes”) Tool. Ce menu est déjà ouvert par défaut a droite de l’écran.













Quand cette prochaine fenêtre apparaît, choisissez les mêmes options que moi puis faites “Ok”. (les rectangles noirs veulent dire que l’option est désélectionnée, les rectangles jaunes veulent dire que l’option est activée.)















C’est la que ça devient vraiment bizarre. Si vous essayez de faire clique gauche dans le viewport Zbrush il ne se passe pas grande chose, et si vous le tenez enfoncé et tirez ça dessine la bougie en l’agrandissant, autant de fois que vous refaites la manip.
C’est vraiment le bordel, mais tout n’est pas perdu! J’aimerais attirer votre attention sur deux endroits de l’ecran.
-On remarque que le mode “Draw” est activé. Dans ce mode, on “dessine” avec notre modèle 3D sur un Canvas(Toile en français), comme si c’était un brush. C’est une analogie pour la peinture et Zbrush appelle ce mode “2.5D”. Ce mode ne nous sert pas a grande chose actuellement, donc nous allons voir comment le quitter


-On remarque aussi que dans le menu Tool, Un gros carré présentant le cylindre que nous avions créé dans Maya pour sculpter notre bougie. Ce qui est dans ce carre est le “Tool” selectionné pour la peinture 2.5D. Un Tool est en gros la façon dont Zbrush appelle ce que Maya appelle un objet. Je ne dirais pas que un tool c’est la mème chose qu’un mesh, parce qu’il contient bien plus d’informations que ça.

Pour passer au mode 3D il faut d’abord nettoyer notre Canvas, en appuyant sur Ctrl + N sur le clavier. Le bordel est maintenant disparu.
Ensuite on va dessiner un seul tool sur l’écran, avec un clique gauche tiré.
Pour passer en mode 3D, on va appuyer sur la touche “T” du clavier. On remarque que le voyant du mode “Edit” (mode 3D) s’allume.










Nous pouvons maintenant tourner autour de notre Tool avec clique droit, panner notre vue avec Alt + clique droit et zoomer dezoomer avec Ctrl + clique droit. (Pour les vrais « gamers », on zoom dezoom en faisant Alt + clique droit enfoncés, lâcher Alt, et bouger la souris avec le clique droit toujours enfoncé. C’est ma méthode préférée, je vous laisserai en faire votre choix.)

Pour pouvoir sculpter notre bougie, nous allons explorer quelques sous-menus de notre menu/palette Tool à droite de l’écran. Commençons par le sous-menu Subtools. On peut le déplier en cliquant dessus.
On peut voir 3 “Subtools” qui correspondent aux trois objets qu’on a exporté depuis notre scène Maya. Nous allons cliquer sur celui qui s’appelle “Bougie, pour être surs qu’on travaille sur le bon.
Avec la molette on peut descendre plus bas dans le menu Tool pour trouver un sous menu intitulé ”Geometry”.
Dans ce nous allons trouver un fonctionalite clé de Zbrush: “DynaMesh”. Dynamesh permet de faire en sorte que lorsqu’on sculpte dans Zbrush, c’est aussi proche que possible du sculpting a l’argile traditionnelle. Sans DynaMesh, vu que les brush dans Zbrush poussent juste les vertices vers l’extérieur du modèle, au bout d’un moment notre modèle n’aura pas assez de résolution pour créer les formes qu’on veut. Notre cylindre a très peu de points avec lesquels travailler, si j’essaye de dessiner dessus avec ma brush Standard…






Je me rends assez vite compte que je ne peux pas faire grande chose si je n’ai que très peu de points a déplacer.



Avant de passer a DynaMesh, faisons Shift + F sur notre clavier pour mieux visualiser le mesh du cylindre. (Vous pouvez aussi cliquer sur l’icône que j’ai pointé en bleu)



Maintenant déplions Tool→Geometry→Dynamesh. Désactivons aussi le bouton “Project”, pas la peine de toucher aux autres options. Enfin, cliquons sur le gros bouton “DynaMesh”.
DynaMesh transforme notre mesh en un autre avec beaucoup plus de polygones qui sont régulièrement espaces, tout en gardant notre forme initiale (à peu près). Je vais tout de suite intervenir pour dire qu’il ne s’agit pas du tout d’une subdivion Catmull-Clark ici. Les plus attentifs d’entre vous savent qu’une subdivision (quand j’en parle, c’est implicite que c’est l’algorithme Catmull-Clark) arrondie les formes. Voici le cylindre après un Smooth dans Maya à 2 divisions:

Contrairement au Dynamesh, la subdiv n’a pas gardé la forme du cylindre, et ne l’a pas divisé de manière régulière. C’est le contraire de ce qu’on veut pour sculpter notre bougie.






On peut donc commencer à faire notre forme de bougie avec les brush Zbrush. Pour ouvrir le menu des Brush on doit appuyer sur la touche B du clavier. D’ailleurs le brush sélectionné est affiché à gauche de l’écran.



Ceux dont on va se servir au depart vont être le Standard et le Move, pour rester simple au début. Lorsqu’on est dans le menu des Brush (B sur le clavier) on peut appuyer sur d’autre touches en guise de raccourcis. Pour rapidement sélectionner le brush Standard, on peut appuyer sur B pour le menu puis S et T. Pour le brush Move on peut faire B,M, et V.
Supposons que j’ai pris le brush Move (BMV) et que j’ai étiré de la cire sur le coté pour m’approcher de ma référence. Nous avons le problème que j’ai énoncé au dessus: Mes polygones s’étirent et je n’ai plus assez de vertices pour travailler.



Si vous êtes précoces votre première idée serait de tout simplement DynaMesh a nouveau, et c’est exactement ce qu’on va faire! Cependant, il n’y a pas besoin de retourner dans le menu pour le faire à chaque fois. Si on tiens appuyé sur Ctrl et on dessine avec clique gauche un rectangle de sélection dans le vide dans le viewport, Zbrush va DynaMesh notre Subtool de nouveau. Ceci nous permet de continuer a sculpter tranquillement. 












On remarque que a chaque fois qu’on DynaMesh, on perd totalement l’ancien mesh, ce dernier étant remplace par un nouveau qui n’a a priori rien a voir avec le dernier, contrairement a la subdivision, pour laquelle il est facile de retrouver le mesh à l’origine avant division. C’est parce que l’algorithme Catmull-Clark est réversible, mais DynaMesh est destructif.
(Vous pouvez aussi désactiver la vue des polygones en faisant Shift + F a nouveau vu qu’on en a plus besoin)



Si vous avez besoin de plus de résolution, il suffit d’augmenter le slider “Resolution” dans Tool→Geometry→Dynamesh. Moi j’ai doublé le mien, à 256. Ce nombre ne représente pas du tout le nombre de polygones qu’on aura sur notre mesh, comme vous pouvez vous en douter. Il représente en combien de petites parties l’espace 3D est “coupé » pour ensuite fabriquer ce modèle avec des polygones réguliers. Plus la résolution du DynaMesh est grande, plus il respecte la forme originale. Voici ce que ça donne avec une résolution de 8, le minimum, puis 256:












Pour finaliser notre sculpture, on va utiliser un autre brush utile, le DamStandard (BDS). Dam est raccourci de Damien, prénom de la personne ayant créé ce Brush. Il est très précis, et permet de faire des petits détails facilement. Je vais m’en servir pour faire rentrer la cire et mieux délimiter les goûtes qui coulent sur le coté.
Une fois qu’on est satisfait de la forme globale de la cire (pas besoin de trop rentrer dans les détails pour l’instant, Nous allons exporter notre bougie pour revenir dans Maya avec.


	Pour exporter le Subtool sélectionné il faut aller dans Zplugin→FBX ExportImport et déplier les Options. Voici les options que j’utilise en bas. “Selected” veut dire qu’on va seulement exporter le Subtool sélectionné, dans notre cas c’est la Bougie. “bin” veut dire que le fichier sera binaire. Vous avez certainement remarqué que les normales actuelles sur notre modèle de Bougie sont “dures” qu’on appelle Hard, et on peut donc distinguer chaque polygone individuel dans le shading(Comme le cube du document Fondamentaux).“SNormals” va adoucir les normales des vertices pour que dans Maya ça ait un aspect plus doux.
Quand on est prêts on appuie sur “Export”.


Je importe ce même fichier dans ma scène Maya (je l’ai appelé Bougie_sculpt)(File->Import). Sauf que il ne se passe rien. Ceci est du au fait qu’il y a déjà un objet nommé ”Bougie” dans ma scène Maya, c’est notre ancien cylindre. Je vais donc effacer ce cylindre avant de pouvoir importer ma bougie sculpté.

	ii. Retopologie
Nous allons donc dans cette dernière étape de la modélisation voir une autre technique phare de modélisation: la Retopologie. C’est a dire créer un nouveau mesh avec une topologie plus avantageuse, en se servant de notre sculpt comme modèle. Déjà, expliquons pourquoi la topologie de notre bougie n’est pas désirable a ce moment la de la production de l’asset :
-Le maillage est trop dense pour ce que c’est, nous avons vu dans le documents Fondamentaux comment donner l’illusion d’un objet arrondi avec beaucoup moins de polygones en adoucissant les normales (Mesh Display→Smooth Edge dans Maya). Même si Unreal Engine nous aide à afficher un nombre très grand de polygones sur les assets statiques, nous avons malgré tout des contraintes de mémoire. Nous allons donc essayer d’avoir suffisamment de polygones pour avoir la forme désirée, mais pas plus.
-Avoir moins de polygones nous permettra de déplier facilement les coordonnées UV de notre objet.
-En ayant une topologie simple, en quads, on pourra facilement contrôler la résolution voulue grâce a une subdivision. De plus les coordonnées UV seront conservées.
Passons à l’action.
Je vais d’abord sélectionner mon Bougeoir et le cacher en appuyant sur la touche “H” du clavier. Ensuite on va sélectionner la Bougie et cliquer sur l’icône en forme d’aimant de la fenetre Status Line.



Ceci va rendre notre mesh “Live”. Ça veut dire que lorsqu’on modélisera avec l’outil Quad Draw, les nouvelles vertices vont rester collés à la surface de la bougie.
On sélectionne l’outil Quad Draw dans le menu contextuel (Shift + clique droit enfoncés) lorsque rien n’est sélectionné dans la scène. Pour tout désélectionner, on fait Alt + “D” sur le clavier.





Le premier moyen de créer un quad sur notre bougie est de cliquer a quatre endroits en faisant la forme de notre quad, puis de cliquer au milieu avec Shift enfoncé pour le créer.

La deuxième manière est de tenir la touche Tab enfoncée, et de tirer avec clique gauche sur un edge d’un quad existant. Si je tire avec le clique molette d’un des edges du haut, ça va extrude tout le edge loop.

En termes de stratégie, on veut entourer la forme avec des quads, pour pouvoir extrude la forme de base facilement avec tab clique molette.	Lorsque j’arrive sur les goûtes de cire, je fais en sorte de prendre en considération leur forme, et leur donner un peu plus de quads que aux autres endroits.	
Si vous n’êtes pas satisfaits de l’emplacement d’un quad é un moment donné, vous pouvez faire glisser et repositionner quad, vertex ou edge en tirant dessus avec clique gauche.

Quand on a fait le tour entier il est temps de relier les deux parties ensembles. Faites glisser avec clique gauche chaque vertex sur celui du quad en face pour qu’ils deviennent un.	

Le reste du processus est plus ou moins comme un puzzle, ou on se pose toujours la question de comment relier les différentes parties ensemble sans trop perdre la forme de départ.
Une fois que nous avons réussi a fermer notre forme ( je ne l’ai pas fermée en bas car on ne verra pas le bas de la bougie), je vais appliquer un Smooth sur la retopo de ma Bougie. (on peut quitter l’outil mode Quad Draw en appuyant sur la touche “Q” du clavier)



	Ces nouveaux points ne sont pas encore collés à notre Sculpt, il faut donc revenir dans le mode Quad Draw et “poncer” le modèle avec le clique gauche en tenant appuyé sur Shift. On appelle cette fonctionnalité ”Relax” car ça uniformise les vertices du modèle. Si vous appuyez sur la touche “B” du clavier vous pouvez activer le mode Soft Select pour élargir la zone d’influence du relax. Les points vont se coller a la forme de la Bougie sculptée qui est toujours “Live”.
Une fois le travail fini, “Q” pour sortir de l’outil, Alt + “D” pour tout désélectionner et cliquer sur l’aimant en haut de l’ecran dans la Status Line pour enlever la Bougie “Live”.

La Retopo nous a permis de passer d’une Bougie a 30 000 triangles à seulement 1660, sans perdre trop de qualité. (D’ailleurs on aura plus que recupere cette qualité lorsqu’on aura passé au Baking de Normales dans le chapitre Texturing)



Avec quelques derniers ajustements a notre modèle, comme le fait de extrude un peu l’intérieur du bougeoir, lui appliquer u nouveau Smooth, et créer un cylindre pour la mèche de la bougie, nous avons le mesh final qu’on exportera dans Unreal Engine.