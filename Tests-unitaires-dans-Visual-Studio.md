<p>Rappel :<br>
Un test unitaire est une méthode permettant de tester une méthode d'une classe. Son code sollicite la méthode et vérifie si ce qu'elle retourne correspond bien à ce qui est attendu. <br>
Une fois le test unitaire écrit, il est possible de l'exécuter à tout moment, à chaque fois que nécessaire. <br>
Cela permet de contrôler la non régression du code, au fur et à mesure de l'évolution d'une application. </p>

<p><strong>Attention : <br>
Ce guide a été réalisé avec Visual Studio 2022 Entreprise : version LTS utilisée depuis le début de la formation et récupérable sur votre compte Azure. Il est impératif d'utiliser cette version pour limiter les problèmes.</strong></p>

<p>Les manipulations suivantes vont être faites sur l'application 'Formes' : ouvrez cette application.</p>


<h4>1. Générer les classes de tests</h4>
<p>Les tests unitaires doivent être insérés dans un projet supplémentaire qui va s'ajouter à la Solution de départ. Le projet de tests unitaires doit aussi être lié au projet testé. Visual Studio propose la génération automatique du projet de tests unitaires et même des classes de tests avec au moins les signatures des méthodes. Il s'occupe aussi de créer le lien entre les 2 projets. Cela permet d'éviter les erreurs et les oublis. Il ne reste alors plus qu'à remplir les méthodes de tests. Cela se fait classe par classe. Lors de la demande de création de tests de la première classe, le projet de tests est automatiquement créé ainsi que les méthodes. Lors des demandes suivantes, donc sur d'autres classes, les classes de tests sont ajoutés au projet de tests précédemment créé. </p>

<p>Pour cela, il suffit d'ouvrir la classe concernée, dans le projet (par exemple la classe "Carre"), faire un clic droit sur le nom de la classe dans le code et choisir "Créer des tests unitaires".</p>

<p>Dans la nouvelle fenêtre : </p>
<ul>
<li>Infrastructure de tests : sélectionner "MSTest" (et non pas "MSTest2").</li>
<li>Code de la méthode de test : sélectionner "Corps vide" pour que les méthodes de tests ne soient pas préremplies.</li>
</ul>
<p>Remarquez comment vont être nommés le projet, le namespace, la classe et méthodes. <br>
Cliquez sur "OK". </p>

<p>Puisque c'est la première demande, le projet de tests est créé et, si vous regardez dans les références du projet, vous verrez que le lien avec le projet à tester (Formes) est déjà présent. La classe est aussi créée ainsi que la signature des méthodes (pour la classe "Carre", 3 méthodes). Remarquez aussi que la classe a été placée dans le package "modele", automatiquement créé dans le projet de tests, pour respecter la hiérarchie des classes du projet initial. </p>

<p>Il ne reste plus qu'à remplir les éventuelles méthodes dans la classe de tests. Il est bien sûr aussi possible de déclarer des propriétés dans la classe, voire d'autres méthodes privées qui pourraient regrouper des traitements.</p>


<h4>2. Créer un test unitaire</h4>

<h5>2A. Coder un test</h5>
<p>Dans la méthode 'PerimetreTest', il est possible d'écrire un premier test unitaire. Par exemple, si on veut tester que le la méthode 'Perimetre' de la classe Carre fonctionne correctement, voici ce que l'on peut écrire : </p>

<pre><code>public void PerimetreTest()
{
    Carre c = new Carre(5);
    double perimetre = c.Perimetre();
    Assert.AreEqual(20, perimetre);
}
</code></pre>
<p>Pensez à enregistrer.</p>
<p><strong>Attention :<br>
Si vous faites un copier/coller au lieu de saisir le code, il est possible qu'il y ait des erreurs car des imports ne se seront pas insérés automatiquement.</strong></p>


<h5>2B. Exécuter les tests</h5>
<p>Pour exécuter le test, commencez par le générer la solution (menu "Générer > générer la solution").<br>
Puis allez dans le menu "Test > Explorateur de tests". Une fenêtre s'ouvre qui va permettre de gérer les tests. Vous pouvez déplacer cette fenêtre et même la positionner au niveau des onglets où se trouvent les classes ouvertes. <br>
Si vous déroulez totalement le test (en cliquant sur la petite flèche à gauche de "FormesTests"), vous verrez les 3 méthodes implémentées, sachant qu'une seule a été remplie pour le moment. </p>

<img src=" https://github.com/user-attachments/assets/0f3d2309-b48e-455d-9b98-ef79ee03be90" alt="toutes les méthodes sont précédées d'un point d'exclamation dans un losange" />

<p>En haut à gauche de cette fenêtre se trouvent 2 flèches vertes :</p>
<ul>
<li>celle totalement à gauche, porte la mention "Exécuter tous les tests dans la vue" ;</li>
<li>celle qui est en second, porte la mention "Exécuter" qui permet d'exécuter un seul test, mais qui contient aussi un sous menu avec plusieurs possibilités.</li>
</ul>
<p>Vu qu'ici il n'y a pour le moment qu'un seul test, l'un ou l'autre donnera le même résultat. Cliquez sur "Exécuter". Au bout de quelques instants, vous obtenez le résultat. Si le test a réussi, vous aurez des coches vertes : </p>

<img src=" https://github.com/user-attachments/assets/735f4b0e-f086-4a8b-a306-e90b9542e8ff " alt="toutes les méthodes sont précédées d'une coche blanche dans un rond vert" />

<p>En réalité, pour exécuter les tests, il y a d'autres possibilités. Vous pouvez directement faire un clic droit sur le nom de la classe de tests dans le code, ou sur le nom de la méthode, puis sélectionner "Exécuter les tests". Seuls les tests de la classe (ou de la méthode) seront exécutés. Directement dans la classe, vous pouvez voir des coches vertes à droite des méthodes testées. Vous pouvez aussi voir le résultat dans l'onglet "Explorateur de tests". </p>

<p>Comme vous venez de le voir, directement dans cet onglet, il est possible de lancer tous les tests, mais aussi certains, en faisant un clic droit directement à un niveau de hiérarchie et en choisissant "Exécuter".</p>

<h5>2C. Comprendre le résultat d'un test</h5>
<p>Parlons maintenant du résultat du test. Le test peut échouer dans 2 cas : le code de la méthode à tester n'est pas correct, le test lui-même utilise une valeur incorrecte. <br>
Évidemment, dans la réalité, c'est normalement le code de la méthode à tester qui pose problème. Ici, on va juste modifier la valeur dans le test, en mettant 21 à la place de 20. Faites la modification et relancez le test. Vous obtenez le résultat suivant : </p>

<img src=" https://github.com/user-attachments/assets/be4b0163-fc16-43e2-9be1-36b7a5d36cac " alt="la méthode PerimetreTest est récédée d'une croix blanche dans un rond rouge" />

<p>Cette fois vous obtenez des croix rouges qui signifie que le test a échoué. <br>
Au niveau de la méthode qui a échouée (PerimetreTest), un message apparait. Si vous mettez la souris dessus ou su vous agrandissez la zone, vous pourrez le voir complètement : <br>
"Echec de Assert.AreEqual. Attendu : <21>, Réel : <20>."<br>
Remettez la bonne valeur et relancez le test. </p>

<p><strong>Remarque :</strong><br>
Au moment de la création d'un test, il est important de tester dans les 2 sens. <br>
Commencez par écrire le test et le tester jusqu'à ce qu'il soit correct (ou que la méthode qu'il teste soit correcte).<br> 
Ensuite, modifiez une valeur qui devrait faire échouer le test et contrôlez qu'il échoue vraiment. Ce second contrôle apporte une garantie supplémentaire sur la fiabilité du test. <br>
Vous pouvez alors revenir aux valeurs initiales.</p>

<h5>2D. Optimiser le code des tests</h5>
<p>Remarquez dans la classe de test, que l'objet c qui reçoit une instance de Carre, a été directement placé dans la méthode de test. En réalité, si on crée une classe de test dédiée à la classe Carre, c'est plus logique de créer cette instance en début de classe, en propriété privée, pour qu'elle soit accessible dans toutes les méthodes de test. </p>

<pre><code>[TestClass()]
public class CarreTests
{
    private Carre c = new Carre(5);

    [TestMethod()]
    public void CarreTest()
    {

    }

    [TestMethod()]
    public void PerimetreTest()
    {
        double perimetre = c.Perimetre();
        Assert.AreEqual(20, perimetre);
    }

    [TestMethod()]
    public void AireTest()
    {

    }
}
</code></pre>

<p>Par prudence, relancez le test pour voir s'il fonctionne toujours.</p>


<h4>3. Tester les méthodes void</h4>
<p>Tester une méthode qui ne retourne rien ne pose pas de problème particulier. Même si elle ne retourne rien, elle fait des choses (normalement une seule chose), par exemple valoriser une propriété. Si cette propriété possède un getter, alors, dans le test, il suffit d'exécuter la méthode void puis de regarder ce que retourne le getter. </p>

<p>L'exemple présenté dans la partie suivante "Tester les méthodes privées" montre justement un test sur une méthode void. Cela permet de voir le principe technique, même si, dans cet exemple, il ne faut pas faire ce genre de test.</p>


<h4>4. Tester les méthodes privées ? </h4>
<p>Et qu'en est-il des méthodes privées ? Elles ne sont pas accessibles à partir de la classe de test.</p>

<h5>4A. Ce qu'il ne faut pas faire</h5>
<p>Spontanément, on pourrait se dire : mettons-les en public le temps de faire les tests. Voyons un exemple. </p>

<p>Dans FrmFormes, mettez en public la méthode 'MajTxtPerimetre'. Si vous avez une erreur du type "Accessibilité incohérente : le type de paramètre IForme2D est moins accessible que la méthode", alors, allez dans l'interface 'IForme2D' et ajoutez  'public' devant 'interface'. Profitez-en pour faire de même pour les 2 autres interfaces (IForme3D et IForme).<br>
De retour dans FrmFormes, il ne devrait plus y avoir d'erreur. Pensez à enregistrer. <br>
Maintenant, dans FrmFormes, vous allez générer la classe de test correspondante, comme vous l'avez fait précédemment : clic droit sur le nom de la classe > Créer des tests unitaires. Pensez à bien sélectionner "MSTest" et "Corps vide", puis OK.<br>
Remarquez que la classe de tests ne contient que 2 méthodes, correspondant aux 2 seules méthodes publiques de la classe FrmFormes : le constructeur et MajTxtPrimetre (que l'on vient de passer en public). </p>

<p>Donc, imaginons que l'on veuille tester la méthode MajTxtPerimetre qui met à jour TxtPerimetre avec le calcul du périmètre, par rapport au bouton radio sélectionné (par exemple "carré").<br>
On peut simuler la saisie de "5" en valorisant TxtValeur avec cette valeur, puis il suffit d'appeler la méthode TdbCarre_CheckedChanged qui, entre autres, appelle MajTxtPerimetre, puis de contrôler que TxtPerimetre.Text contient bien "20" (la valeur du périmètre). <br>
Voici ce que cela donnerait au niveau du code (en gras le code ajouté) : </p>

<pre><code>[TestClass()]
public class FrmFormesTests
{
    <strong>private FrmFormes frm = new FrmFormes();</strong>

    [TestMethod()]
    public void FrmFormesTest()
    {

    }

    [TestMethod()]
    public void MajTxtPerimetreTest()
    {
        <strong>frm.TxtValeur.Text = "5";
        frm.RdbCarre_CheckedChanged(null, null);
        Assert.AreEqual("20", frm.TxtPerimetre.Text);</strong>
    }
}
</code></pre>

<p>On s'aperçoit qu'il y a encore des problèmes. En effet, il ne reconnait pas les objets graphiques car ils sont évidemment en privé. <br>
Si on voulait vraiment finaliser ce test, il faudrait aussi passer les objets graphiques en public. <br>
On ne va pas le faire. <br>
C'était pour vous persuader que <strong>cette solution est moche et contre-productive, donc à bannir.</strong><br>
Il n'est pas question de mettre en public ce qui doit rester en privé. </p>

<p>Dans la classe de tests (FrmFormesTest), supprimez la méthode 'MajTxtPerimetreTest()'. <br>
Dans la classe 'FrmFormes', remettez en privé la méthode 'MajTxtPerimetre'. <br>
En revanche, laissez en public les interfaces.</p>

<h5>4B. Repérer les différentes sortes de méthodes privées</h5>
<p>Il y a en fait deux sortes deux méthodes privées : </p>
<ul>
<li>celles qui sont appelées par des méthodes publiques et qui donc seront indirectement testées lors des tests des méthodes publiques ; </li>
<li>celles qui sont appelées dans un parcours utilisateur, donc suite à un événement, comme c'est le cas ici, et là, on n'est plus du tout dans la logique d'un test unitaire qui doit tester une méthode indépendamment du reste. On est plutôt dans la logique des tests fonctionnels.</li>
</ul>

<h5>4C. Créer un test de parcours utilisateur qui teste indirectement les méthodes privées</h5>
<p>Pour cet exemple qui finalement est un scénario de test fonctionnel (je saisis 5 dans 'TxtValeur', je clique sur le bouton radio 'RdbCarre' et je regarde si le résultat est 20 dans 'TxtPerimetre'), on peut alors réaliser le test de cette façon (en gras, le code ajouté, explications après le code) : </p>

<pre><code>using Microsoft.VisualStudio.TestTools.UnitTesting;
<strong>using System.Windows.Forms;</strong>

namespace Formes.vue.Tests
{
    [TestClass()]
    public class FrmFormesTests
    {
        private FrmFormes frm = new FrmFormes();

        [TestMethod()]
        public void FrmFormesTest()
        {
            <strong>TextBox TxtValeur = (TextBox)frm.Controls["GrpForme"].Controls["TxtValeur"];
            TxtValeur.Text = "5";
            RadioButton RdbCarre = (RadioButton)frm.Controls["GrpForme"].Controls["RdbCarre"];
            frm.Visible = true;
            RdbCarre.PerformClick();
            TextBox TxtPerimetre = (TextBox)frm.Controls["GrpMesures"].Controls["TxtPerimetre"];
            double perimetre = double.Parse(TxtPerimetre.Text);
            Assert.AreEqual(20, perimetre);</strong>
        }

    }
}
</code></pre>

<p>N'oubliez pas le 'using System.Windows.Forms'. Normalement dès que vous saisissez 'TextBox', il sera souligné en rouge et l'ampoule proposera l'insertion de ce using ("Ajouter la référence System.Windows.Forms").</p>

<p>Remarquez qu'il n'est plus nécessaire de mettre des objets ou méthodes en public. <br>
Sur un objet de type 'Form', il est possible d'accéder à la collection Controls qui contient tous les objets graphiques. Attention, si un objet graphique est dans un conteneur (comme un 'GroupBox'), alors il faut aller le chercher dans ce conteneur. <br>
De plus, on peut demander l'exécution d'un événement sur un objet (par exemple 'PerformClick') ce qui va provoquer l'appel de la méthode événementielle correspondante. Donc là encore, plus besoin de rendre cette méthode publique. Remarquez qu'avant d'appeler la méthode 'PerformClick' sur le bouton radio, pour déclencher l'événement, il a fallu rendre visible 'frm'. Cela permet de charger les composants graphiques pour qu'ils soient accessibles. Générez à nouveau la solution et relancez tous les tests. </p>

<p>Lancez le test pour vérifier qu'il marche. </p>

<p>Il est donc possible de gérer les tests fonctionnels de cette façon. Il existe une autre méthode, plus adaptée, que vous allez pouvoir découvrir dans un autre guide.</p>
