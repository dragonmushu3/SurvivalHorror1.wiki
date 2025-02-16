ODT Source and previous versions:
[BlackDeath_Methode_Fondamentaux.odt](https://github.com/user-attachments/files/18816420/BlackDeath_Methode_Fondamentaux.odt)
[BlackDeath_Methode_Fondamentaux_v0.6.pdf](https://github.com/user-attachments/files/18816421/BlackDeath_Methode_Fondamentaux_v0.6.pdf)
[BlackDeath_Methode_Fondamentaux_v0.4.1.pdf](https://github.com/user-attachments/files/18816422/BlackDeath_Methode_Fondamentaux_v0.4.1.pdf)
[BlackDeath_Methode_Fondamentaux_v0.4.2.pdf](https://github.com/user-attachments/files/18816423/BlackDeath_Methode_Fondamentaux_v0.4.2.pdf)
[BlackDeath_Methode_Fondamentaux_v0.4.pdf](https://github.com/user-attachments/files/18816424/BlackDeath_Methode_Fondamentaux_v0.4.pdf)

Présentation
Ce document expliquera les concepts nécessaire a la compréhension de la 3D et l’informatique autour. Un artiste se doit de connaître ses outils afin de les maîtriser et pouvoir analyser le travail d’un autre artiste afin d’en dégager du nouveau savoir. Après la lecture de ce document vous devriez être capables de reconnaître les techniques et algorithmes utilisées lors de la création d’art 3D qu’on vous présente, peu importe la spécificité du logiciel employé. En effet la théorie derrière la 3D informatique est la même peu importe le logiciel et les bases avaient été posées depuis des dizaines d’années.
Ceci dit, ces concepts seront exemplifies la plupart du temps sur Maya.
I. La base de la base
	A. C’est quoi un ordinateur ?
Un ordinateur est, très simplement, fait de processeurs qui effectuent des opérations simples sur des données stockées.
L’architecture d’un PC classique contient un CPU (Central Processing Unit) et un GPU (Graphics Processing Unit)

	B. C’est quoi des données ?










	C. C’est quoi un modèle 3D ?
Maintenant qu’on sait ce que sont les données, voyons comment est stocké un modèle 3D. Prenons par exemple un cube sur Maya.

On va exporter ce cube sous le format obj, en le sélectionnant puis choisissant File→Export Selection

Si je vais chercher ce fichier et je l’ouvre dans un éditeur de texte comme Notepad je vois ceci:

L’un des avantages (et le seul vraiment…) du format obj est qu’il est lisible par un être humain. D’après la partie précédente nous pouvons déduire que la taille de ce fichier en Bytes correspond tout bêtement au nombre de lettres ou autres symboles (espaces et nouvelles lignes incluses) contenus dans cette fenêtre. D’après les propriétés du fichiers il y en a 1585.
Mais grâce à sa lisibilité, on peut voir de quoi est composé ce cube. 
-Tout d’abord, chaque ligne qui commence par un v désigne un vertex. Un vertex veut dire un point, on remarque qu’il y a 8 lignes de texte commençant par un v, tout comme il y a 8 points sur notre cube. Les 3 nombres qui suivent la lettre v représentent les coordonnées x, y, z de chaque point en World Space (terme expliqué plus tard).
-Les lignes qui commencent par “vt” désignent des coordonnées UV qui servent a savoir comment mettre une texture sur le cube. On remarque qu’il y en a autant que dans L’UV Editor de Maya, c’est à dire 14. Chaque point vert représente une coordonnée U (l’axe rouge) et une coordonnée V(l’axe vert).
-Les lignes qui commencent par “vn” désignent les normales des vertices. Une normale est un vecteur unitaire perpendiculaire à quelque chose, donc les 3 nombres qui suivent les lettres “vn” sur chaque ligne correspondent aux trois composantes de chaque vecteur. On peut les voir dans Maya sous la forme de flèches vertes en sélectionnant notre cube et en choisissant Display→Polygons→Vertex Normals. Il y a plusieurs normales par vertex, chacune correspond à une face. On verra plus loin à quoi ça sert.

-La ligne qui commence par un “s” aurait décrit les Smoothing Groups de l’objet,  mais dans notre cas il n’y en a pas (car il y a écrit “off”). Plus d’infos la dessus plus tard aussi.
-La ligne qui commence par un « g » représente un groupe de faces liées par des vertices décrits au dessus, il porte le nom de notre cube « pCube1 » car il décrit concrètement notre cube. Grace aux lignes commencent par “f”, le logiciel cible peut relier les vertices ensemble pour former des faces sachant quel coordonnées et normales utiliser pour chaque vertex, piochant dans la liste précédente. La première ligne f décrit une face liée par 4 vertices dont le premier est le vertex d’indice 1 (premier vertex dans la liste de vertices) aux coordonnées uv d’indice 1 et de normale d’indice 1, le deuxième est un vertex d’indice 2... etc. On remarque qu’il y a bien 6 lignes qui commencent par la lettre “f”, tout comme il y a 6 faces sur notre cube.
Si il y avait un autre cube “pCube2” que j’aurais selectionné et exporté avec le premier, on aurait plus de vertices, coordonnées uv, normales et une autre ligne « g pCube2 » avec 6 faces décrites en dessous.
	D. Comment est-il illuminé?
		a. Shader et Lambert
Avant de parler de comment la lumière fonctionne dans la 3D temps réel/interactive, je dois d’abord expliquer ce qu’est un shader. Un shader est un bout de code qui est écrit afin d’être exécuté par une carte graphique. Par exemple pour illuminer le cube que nous aimons tant dont j’ai pas arrêté de parler depuis le début, Maya utilise un shader très simple.
Un shader est calculé sur chaque pixel où il est présent. Donc si on a un objet 3D auquel on applique un shader compliqué à calculer, plus l’objet prend de place sur l’écran, plus le PC va ramer.
Mais dans Maya on a un autre nom pour les shaders: les matériaux. Le matériau le plus simple de Maya, et celui qui est actuellement appliqué à notre cube gris, est le Lambert. Voyons voir comment il fonctionne grosso modo, car une fois que vous aurez compris celui-ci, vous aurez une très très bonne idée d fonctionnement des matériaux plus compliqués de Unreal Engine et Arnold.
J’ai placé une lumière directionnelle (Create→Lights→Directional Light) et une “sphère” dans mon viewport maya avec “Use all lights” activé.











On peut voir que plus une face pointe vers la lumière, plus elle est illuminée. En maths il est facile de savoir à quel point une face pointe vers la source de lumière si on connaît sa normale N(voila on en parle enfin). Je vais sélectionner ma sphère et choisir Display→Polygons→Vertex Normals pour illustrer.






On fait le produit scalaire entre le vecteur directeur de la lumière L, et la normale de chaque vertex, N. Ce dernier vaut 0 quand N est à 90 degrés ou plus par rapport à L, et 1 quand N est aligné a L.
Il s’agit du coefficient de… *tambours* Lambert!!
Donc si notre objet a une couleur rouge (255, 0, 0 en RGB), pour chaque face on multiplie le rouge par le coefficient de Lambert :
Si il vaut 1 bah n’importe quoi fois 1 c’est lui même, donc le rouge reste pareil (255, 0, 0). Si c’est 0,5, le rouge est à moitié obscurci (122,5, 0, 0). Si c’est 0, le rouge est annulé, on a du noir (0, 0, 0).
	b. Normales des vertices et Smoothing Groups
Il se trouve qu’il existe une manière de illuminer notre modèle de manière plus douce, sans avoir besoin de ajouter des milliers de polygones à notre modèle 3D, le Smooth Shading.
Si on reprend notre exemple précédent et on affiche de nouveau (Display→Polygons→Vertex Normals), on peut voir que les normales des vertices d’une face pointent dans la même direction que la normale de la face elle même. Notre coefficient de Lambert est donc le même sur tous les pixels de la Face, la face est donc uniformément illuminée.





Si on sélectionne notre mesh et qu’on choisisse Mesh Display→Soften Edge, les normales des vertices pointent dans une direction qui semble être la moyenne entre les normales des faces autour. Le résultat de notre coefficient de Lambert est maintenant différent a chaque vertex et la face est illuminée en faisant des dégradés entre ces valeurs, le long de sa surface.
	Le résultat est une forme qui semble plus ronde. C’est cette information la qui est exportée lorsqu’on parle de Smoothing Groups.












II. Techniques de Modélisation
	A.Box Modelling
Il s’agit de la modélisation pure et dure, partir d’une boite ou “box” en anglais. On déplace les vertices, faces et edges a la main jusqu’à ce qu’on a ce qu’on veut. Dans Maya on utiliserait beaucoup l’outil Quad Draw, Multicut et Insert Edge-Loop. Il n’y a pas grande chose d’autre à expliquer.
	B.Sculpting
Dans un logiciel comme ZBrush, on se sert d’un mesh ayant une grande densité polygonale pour sculpter le détail qu’on veut comme si c’était de l’argile. Zbrush prend le nom de “Z” “Brush” car les brush du logiciel augmentent la position sur l’axe Z des vertices qu’on touche avec le brush, qui est souvent l’axe de leur normales. C’est une méthode très facile a comprendre et efficace, surtout aujourd’hui avec la  grande puissance des ordinateurs communs.
	C.Retopology
Les mesh qu’on sculpte a partir de rien ont souvent une topologie qui est inutilisable en tant que telle car elle est trop dense pour y déplier des UV, trop dense et pas bien organisée pour être animée. On va donc créer un nouveau mesh plus clean, en se servant du sculpt comme modèle. Tel est le processus de la retopologie.
Dans Maya on se servirait surtout de l’outil Quad Draw.
	D.Workflow Subdiv
Il est profitable de modéliser sans sculpter lorsqu’on sait comment avoir la forme et la topologie qu’on veut directement. On peut faire du Box Modelling sur Maya et subdiviser notre mesh avec l’algorithme de Catmull-Clark(algorithme par défaut de Maya et pratiquement tous les logiciels de 3D au monde) pour avoir des formes complexes et rondes facilement.
Pour se faire une idée, voici un mesh simple compose de deux plans a 90 degrés l’un par rapport a l’autre, qu’on va Smooth avec Divisions à 1 dans Maya.

Non seulement ça divise les faces, mais ça arrondie aussi les formes. Si vous voulez les détails de l’algorithme, vous pouvez trouver ça sur Wikipedia, mais c’est très compliqué a suivre a la main. 
Voici un autre exemple. La subdivision d’une bonne topologie, donnera toujours une toute aussi bonne a la fin.










III. Les textures, les maps et leur utilisation
	A.Maps, textures et images… ?
Les graphismes interactifs sont calcules par un GPU, ce dernier travaille avec des shaders qui prennent en entrée des données… sous la forme de textures ou maps.
Une texture est une image qui respecte quelque contraintes mises en place par les shaders :
1. La texture doit être en carre, c’est a dire que la hauteur et la largeur de l’image doit être la même en nombre de pixels (ex : 256x256). Quand on parle de la taille d’une texture, c’est sous entendu qu’il s’agit de la hauteur ou de la largeur, qui sont les mêmes.
2. La taille de la texture doit absolument être une puissance de 2 (par exemple 2, 4, 512, 1024 etc...). Si ce n’est pas le cas, votre image va obligatoirement subir des déformations a l’importation pour que ce soit le cas.
Ces restrictions sont dues au fait que les calculs effectués par les moteurs de 3D et par les shaders supposent que c’est le cas, afin d’alléger les calculs et aller plus vite.







	B.Color map
Dans un shader classique (par exemple le lambert), la color map est la texture qui représente la couleur de l’objet tel qu’il est sans être illuminé. Elle a besoin de 3 channels (RGB) minimum et sera filtrée par défaut à l’importation dans le moteur.


















	C.Normal map
Cette texture contient, pour chaque pixel, les composantes d’un vecteur normal (x, y, z) dans l’espace desiré(d’habitude l’espace tangent), dans ses channels RGB. Le rouge représente le x, le vert le y et le z le bleu.
		Elle sert à remplacer les normales d’un objet en 3D, par les normales d’un autre,souvent plus complexe, pour pouvoir donner l’illusion a l’écran que l’objet a plus de polygones qu’il n’en a vraiment. Souvent, à certaines distances et si les détails du modèle détaillé(dit modèle high poly) ne sont pas trop éloignés de la surface du modèle peu détaillé (dit modèle low poly) qui reçoit la texture, le résultat peut être très convaincant.
	Voici une scène 3D avec différents objets sur lesquels nous avons dessiné leur normales en World Space grâce à un shader diagnostique d’Arnold:













Voici une autre vue avec une color map blanche, toujours sans aucune illumination, et avec le maillage apparent, puis l’illumination qu’il en découle d’après les normales précédentes (le shader utilise un simple coefficient de lambert), avec la lumière venant de la camera):





Nous allons maintenant appliquer la normal map de la page précédente sur tous nos objets, voyons voir à quoi ressemblent les nouvelles normales World Space avec le diagnostique, puis l’illumination (le shading) qui en découle:







Pour bien convaincre qu’il s’agit d’un effet qui agit purement et uniquement sur la façon dont l’objet est illuminé (en manipulant les vecteurs normaux de la surface, qui change donc le résultat des calculs d’illumination), voici encore quelques images avec le maillage apparent, et d’autres positions de lumières :

	D.Displacement ou Height map

Que se passe-t-il si nous avons besoin de déplacer les points d’un modèle grâce au shader qu’on applique? Par exemple, dans un environnement VFX ou un rendu dit “offline” ou non interactif, nous n’avons pas autant besoin de normal maps d’un point de vue des performances. Nous voulons la qualité absolue, et nous nous permettrions de se servir de modèles a grand nombre de polygones.
Mais, cependant le logiciel dans lequel nous travaillons (Maya) est par définition interactif. On ne peut pas importer des modèles a 30 millions de polygones dans une scène et s’attendre a ce qu’on puisse travailler en temps réel dessus. Alors comment faire pour avoir une scène dans laquelle on peut travailler interactivement, mais avoir un rendu avec des centaines de millions de polygones lorsqu’on fait un rendu Arnold?:
Les Displacement Maps et la subdivision Catmull-Clark

Prenons par exemple le petit plan au dessus, avec des mini collines, j’en ai fait une version encore moins détaillée :

La première étape, est de diviser ce modèle au moment du rendu Arnold. Voici ou trouver ces options dans l’Attribute Editor, avec le modèle sélectionné:


 Maintenant que nous avons rajouté des points a notre modele, nous pouvons changer les positions de notre modele grace au nœud displacementShader de Maya, en lui donnant une displacement map. 
 La displacement map est en noir et blanc, doit être lue telle qu’elle (c’est a dire qu’il faut choisir le Color Space Raw pour ce fichier). Voici à droite la map en noir et blanc que j’ai utilisé pour créer la normal map du chapitre précèdent, qu’on va utiliser ici pour changer les positions de nos points:


En metant cette texture dans le displacement shader, nous obtenons ceci.
Mais nous n’avons pas encore la quantité de détail voulue. Pour la retrouver, il suffit d’augmenter le nombre d’itérations de la subdivions, si je mets 8 par exemple, on peut passer de 25 points de notre viewport maya, à ceci au moment du rendu:
Deux remarques pour conclure à ce sujet:
    • Tout d’abord, cette méthode de travail permet de partir depuis une scène Maya légère d’une centaine de Mégaoctets max qui contient des centaines de modèles simples (rochers, arbres, personnages, bâtiments etc.), et retrouver une grande quantité données au moment du rendu grâce à des centaines de displacement maps qui sont aussi très légères (ma texture bruit Worley fait 104 Ko). L’ordinateur génère toutes ces données pour créer l’image et jette tout à la poubelle au fur et a mesure de sa création. Plus le PC a de RAM, plus il peut gérer en même temps et aller plus vite.
    • Ensuite, il faut savoir que souvent, on utilise un mélange entre displacement et normal map quand c’est possible. En effet le displacement shader de arnold a une fonctionnalité qui s’appelle Auto Bump. Cette dernière permet d’appliquer une normal map sur la géométrie après le déplacement des points, pour pouvoir render les parties plus détaillées, sans avoir a trop augmenter le nombre d’itérations de subdivision. Voila le mesh précédent avec seulement 5 itérations et avec le Auto Bump activé :


IV. Extras
V.Glossaire
Mesh : 
« Maillage” en français. Les vertices et les faces qui les relient. “Un modèle 3D” dans le langage courant.
HardSurface :
Ensemble de techniques servant a modéliser des objets 3D représentant des surfaces dont les formes sont artificielles, fabriquées par l’homme, d’une droiture pas naturelle (peu d’objets sont comme ça dans la nature à part les cristaux).
Par exemple des hélicoptères, machineries militaires, cyberpunk etc. L’un des menus le plus utilisé dans Maya à cette fin est le menu “Booleans”.