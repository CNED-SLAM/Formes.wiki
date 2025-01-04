<p>Les tests fonctionnels sont faits pour s’assurer que les fonctionnalités de l'application font bien ce qui est attendu.</p>

<p><strong>Attention :<br>
Ce guide a été réalisé avec Visual Studio 2022 Entreprise : version LTS utilisée depuis le début de la formation et récupérable sur votre compte Azure. Il est impératif d'utiliser cette version pour limiter les problèmes.</strong></p>

<p>Les manipulations suivantes vont être faites sur l'application 'Formes' : ouvrez cette application.</p>


<h4>1. Installer l'extension SpecFlow</h4>
<p>SpecFlow est une extension de Visual Studio qui permet de gérer les tests fonctionnels.<br>
Pour l'installer, allez dans le menu "Extensions > gérer les extensions".<br>
Dans la zone de recherche de la fenêtre, en haut à droite, tapez "SpecFlow". <br>
Vous devriez voir "SpecFlow for Visual Studio 2022" : cliquez sur "Installer".<br>
Vous devez alors fermer la fenêtre ainsi que Visual Studio pour que l'installation se finalise. <br>
La fenêtre de l'installeur va automatiquement se lancer. Cliquez sur "Modify" et laissez l'installation se terminer, puis "Close".<br>
Ouvrez à nouveau Visual Studio (application 'Formes').</p>


<h4>2. Créer un projet SpecFlow</h4>
<p>Le principe est le même que pour les tests unitaires : il faut ajouter un projet SpecFlow dans la solution contenant déjà le projet à tester. Voici la démarche :<br>
Faites un clic droit sur la solution (dans l'explorateur de solutions), sélectionnez "Ajouter > nouveau projet". <br>
Dans la barre de recherche, tapez "specflow". Vous devriez obtenir un seul résultat : "SpecFlow Project".<br>
Sélectionnez-le et cliquez sur 'Suivant'.<br>
Dans la nouvelle fenêtre, donnez un nom au projet (traditionnellement "SpecFlow" suivi du nom du projet à tester, donc par exemple ici, "SpecFlowFormes") et gardez le chemin par défaut qui est le chemin de la solution qui contient le projet à tester.<br>
Cliquez sur "Créer". <br>
Dans la fenêtre suivante, "Create New SpecFlow Project", prenez les valeurs suivantes :
<ul>
<li>Framework : .NET Framework 4.8</li>
<li>Test Framework : MSTest</li>
<li>Add FluentAssertions library : coché</li>
</ul>
Cliquez sur "Create".<br>
Remarquez que dans la partie "Explorateur de solutions", le projet SpecFlow a été ajouté, en plus du projet à tester.</p>


<h4>3. Lier le projet à tester au projet SpecFlow</h4>
<p>Pour que le projet SpecFlow puisse tester le projet d'origine, il faut faire le lien, dans la même logique que pour les tests unitaires. <br>
Dans l'explorateur de solutions, au niveau du projet SpecFlow, faites un clic droit sur "Dépendances" et sélectionnez "Ajouter une référence de projet". <br>
Dans la nouvelle fenêtre, partie "Projets > Solution", la liste des projets apparait. Sélectionnez le projet "Formes", puis "OK".</p>

<p>Même si vous n'avez pas encore écrit de test, commencez par générer la solution (menu "Générer > générer la solution"). <br>
Si vous obtenez une erreur du genre "Valeur 'nullable' non valide…", alors voici la démarche à suivre :<br>
Faites un clic droit sur le projet 'SpecFlowFormes' > Modifier le fichier de projet.<br>
Dans le fichier qui s'est ouvert, en dessous de la balise '&lt;PropertyGroup&gt;', ajoutez la ligne suivante :
<pre><code>&lt;LangVersion&gt;10.0&lt;/LangVersion&gt;
</code></pre>
Ce groupe de balises contient déjà 3 lignes.<br>
Enregistrez le fichier puis faites à nouveau 'Générer > Générer la solution'.<br>
Normalement l'erreur doit disparaitre.<br>
Si des erreurs persistent, cela vient peut-être du chemin de votre solution : trop long, trop complexe et/ou avec des caractères spéciaux, accents ou espaces. Copiez le dossier contenant la solution (contenant le fichier sln) dans un dossier au nom simple ("formes"), dont l'accès se fait avec un chemin simple.</p>

<p>Ouvrez l'explorateur de tests (menu Test). Remarquez qu’SpecFlowFormes' s'est ajouté dans la liste des projets de tests. Déroulez le projet pour voir ce qu'il contient :</p>

<img src="https://github.com/user-attachments/assets/ce765b89-f1ed-4898-bec8-ed2cb0763856" alt="toutes les lignes du projet Specflow sont précédées d'un point d'exclamation dans un losange bleu" />

<p>Vous remarquez que le contenu n'a rien à voir avec votre projet (AddTwoNumbers) : c'est juste un exemple qui s'installe automatiquement.<br>
Lancez tous les tests : vous allez obtenir des triangles avec point d'exclamation pour SpecFlowFormes.</p>

<img src="https://github.com/user-attachments/assets/40c80791-b88c-4b2d-8169-01cfbb922b85" alt="toutes les lignes du projet Specflow sont précédées d'un point d'exclamation dans un triangle jaune" />

<p>Par la suite, plutôt que de relancer tous les tests, vous pourrez faire un clic droit sur 'SpecFlowFormes' pour n'exécuter que les tests de ce projet.</p>


<h4>4. Créer un scénario</h4>
<p>Pour voir à quoi ressemble un test, dans l'explorateur de solutions, projet "SpecFlow", déroulez le dossier "Features" et double cliquez sur "Calculator.feature" pour ouvrir le fichier.</p>

<p>Le fichier contient le code d'un scénario qui doit permettre d'exécuter automatiquement un test fonctionnel. Il est écrit en langage Gherkin pour être le plus compréhensible possible. En effet, les scénarios peuvent très bien être écrits par un non-informaticien (Product owner, par exemple) qui exprime ici ce qu'il attend au niveau fonctionnalités. </p>

<p>En gros, le scénario est sous forme d'une phrase de type "Si on donne cette information (given) lors d'un traitement précis (when), on doit alors obtenir ce résultat (then)". <br>
Ici, le scénario est un exemple qui permet de contrôler l'addition entre 2 nombres. <br>
Pour le transposer à l'application Formes, on va imaginer le scénario suivant : "si je saisis la valeur 5 et que je clique sur le bouton radio "carré", je dois obtenir le périmètre 20". </p>

<p>Du coup, voici ce que cela pourrait donner en modifiant le fichier précédant (et en enlevant tout ce qui n'est pas utile) :</p>
<pre><code>Feature: Formes<br>
<br>
Scenario: Calcul perimetre carre
	Given je saisi la valeur 5
	When je clic sur le bouton radio carre
	Then le perimetre est 20
</code></pre>

<p>Bien sûr, il est pertinent aussi de changer le nom du fichier, par exemple "SpecFlowFormes.feature". Pensez à toujours renommer proprement en utilisant clic droit + renommer. <br>
Les phrases sont très claires. Et là justement vous devez vous dire "mais comment diable l'ordinateur est-il capable de les comprendre ?". C'est là que le travail de l'informaticien intervient.</p>


<h4>5. Écrire le code correspondant au scénario</h4>
<p>Le fichier feature va se lier à un fichier cs qui va contenir le code du test à exécuter et qui contient les tags en lien avec le scénario. Dans ce qui a été installé, ce fichier a déjà été créé : vous le trouverez dans le dossier "StepDefinitions" du projet SpecFlow. Pour le moment, il s'appelle "CalculatorStepDefinitions.cs". Double cliquez dessus pour l'ouvrir. <br>
Voici son contenu (en enlevant les commentaires et le contenu des méthodes, car tout ça va changer et le but est d'abord de comprendre le lien entre les 2 fichiers) :</p>
<pre><code>namespace SpecFlowFormes.StepDefinitions
{
    [Binding]
    public sealed class CalculatorStepDefinitions
    {
        [Given("the first number is (.*)")]
        public void GivenTheFirstNumberIs(int number)
        {
        }
<br>
        [Given("the second number is (.*)")]
        public void GivenTheSecondNumberIs(int number)
        {
        }
<br>
        [When("the two numbers are added")]
        public void WhenTheTwoNumbersAreAdded()
        {
        }
<br>
        [Then("the result should be (.*)")]
        public void ThenTheResultShouldBe(int result)
        {
        }
    }
}
</code></pre>

<p>Remarquez les tags qui correspondent à l'ancien fichier feature. On retrouve les ordres (given, when, then) et les phrases. <br>
Certaines phrases contenaient une valeur (120…) qui devait être exploitée, d'où la présence de "(.*)" dans la phrase et la présence d'un paramètre dans la signature de la méthode, pour récupérer la valeur. <br>
Les noms des méthodes sont libres, mais ils sont par défaut créés pour correspondre aux noms des tags.</p>

<p>Par rapport à notre nouveau scénario, on pourrait modifier le contenu du fichier cs existant. Mais l'idée est de vous montrer comment générer automatiquement le fichier déjà prérempli. <br>
Supprimez le fichier "CalculatorStepDefinitions.cs". Dans le fichier feature, faites un clic droit n'importe où et choisissez "Define Steps". La fenêtre reprend les 3 lignes du scénario : laissez les lignes cochées car il va ainsi créer les méthodes correspondantes avec les bons tags. Remarquez en bas, qu'il va créer une classe ("FormesStepDefinitions").<br>
Cliquez sur "Create".<br>
Le fichier s'est ajouté dans l'explorateur de solutions, projet "SpecFlowFormes", dossier "StepDefinitions". Il s'est normalement aussi ouvert.<br>
Remarquez que le squelette est construit. Il n'y a plus qu'à remplir.</p>

<pre><code>using System;
using TechTalk.SpecFlow;

namespace SpecFlowFormes.StepDefinitions
{
    [Binding]
    public class FormesStepDefinitions
    {
        [Given(@"je saisi la valeur (.*)")]
        public void GivenJeSaisiLaValeur(int p0)
        {
            throw new PendingStepException();
        }

        [When(@"je clic sur le bouton radio carre")]
        public void WhenJeClicSurLeBoutonRadioCarre()
        {
            throw new PendingStepException();
        }

        [Then(@"le perimetre est (.*)")]
        public void ThenLePerimetreEst(int p0)
        {
            throw new PendingStepException();
        }
    }
}
</code></pre>

<p>Remarquez bien la correspondance entre les tags et le fichier feature. Pour vous convaincre que le lien existe bien, allez dans le fichier feature, cliquez par exemple sur la ligne "Given", faites un clic droit sur cette ligne et sélectionnez "Atteindre la définition".<br>
Vous allez être directement redirigé vers la méthode qui correspond à ce tag.</p>

<p>Il ne reste plus qu'à remplir la classe FormesStepDefinitions pour exécuter le scénario demandé.</p>

<p>Pour cela, il faut accéder à FrmFormes qui se trouve dans le package 'vue' du projet 'Forme'. Il faut donc ajouter le using correspondant : </p>

<pre><code>using Formes.vue;
</code></pre>

<p>Pour accéder au contenu de FrmFormes, il faut ajouter une propriété de type FrmFormes (à positoinner, comme d'habitude, en début de classe, donc en dessous de son entête et avant la première méthode) :</p>

<pre><code>private readonly FrmFormes frmFormes = new FrmFormes();
</code></pre>

<p>Dans la première méthode (correspondant au Given), il faut récupérer l'objet graphique 'TxtValeur' pour lui affecter le contenu du paramètre (qui contient 5, dans le scénario). Sachant que l'on va manipuler des objets graphiques, il faut d'abord intégrer le using correspondant :</p>

<pre><code>using System.Windows.Forms;
</code></pre>

<p>Si 'Forms' n'est pas reconnu après avoir enregistré le fichier, alors, dans l'explorateur de solutions, double cliquez sur le projet SpecFlow pour ouvrir le fichier d'extension csproj. Toujours dans le bloc '&lt;PropertyGroup&gt;', par exemple juste en dessous, ajoutez :</p>

<pre><code>&lt;UseWindowsForms&gt;true&lt;/UseWindowsForms&gt;
</code></pre>

<p>Enregistrez le fichier, fermez-le et retournez dans 'FormesStepDefinitions'. Normalement l'erreur doit disparaitre (pour cela, pensez à enregistrer le fichier).</p>

<p>Vous pouvez maintenant remplir la méthode 'GivenJeSaisiLaValeur'. La récupération de l'objet graphique est identique à ce qui a été vu dans la fiche sur les tests unitaires (changez aussi le type et le nom du paramètre, les ajouts et modifications sont en gras) :</p>

<pre><code>[Given(@"je saisi la valeur (.*)")]
public void GivenJeSaisiLaValeur(<strong>double valeur</strong>)
{
    <strong>TextBox TxtValeur = (TextBox)frmFormes.Controls["GrpForme"].Controls["TxtValeur"];
    TxtValeur.Text = valeur.ToString();</strong>
}
</code></pre>

<p>Dans la seconde méthode (correspondant au When), il faut simuler le clic sur le bouton radio 'RdbCarre' (pour rappel, rendre visible frmFormes permet d'activer les objets graphiques et d'accéder au PerformClick) :</p>

<pre><code>[When(@"je clic sur le bouton radio carre")]
public void WhenJeClicSurLeBoutonRadioCarre()
{
    <strong>RadioButton RdbCarre = (RadioButton)frmFormes.Controls["GrpForme"].Controls["RdbCarre"];
    frmFormes.Visible = true;
    RdbCarre.PerformClick();</strong>
}
</code></pre>

<p>Et enfin, dans la dernière méthode (correspondant au Then), il faut récupérer le contenu de 'TxtPerimetre' qui a donc été rempli automatiquement suite aux manipulations précédentes. Il faut aussi convertir en double car ce contenu est du texte qui devra ensuite être comparé avec le paramètre 'resultat' qui est au format double. On aurait pu éviter cette conversion en mettant un paramètre de type 'string', mais l'idée ici est de bien montrer que les valeurs manipulées sont de type 'double'.<br>
Pour finir, l'Assert permet de comparer l'information récupérée dans 'perimetre' et le résultat attendu dans 'resultat'.</p>

<pre><code>[Then(@"le perimetre est (.*)")]
public void ThenLePerimetreEst(<strong>double resultat</strong>)
{
    <strong>TextBox TxtPerimetre = (TextBox)frmFormes.Controls["GrpMesures"].Controls["TxtPerimetre"];
    double perimetre = double.Parse(TxtPerimetre.Text);
    Assert.AreEqual(resultat, perimetre); </strong>
}
</code></pre>


<h4>6. Tester</h4>
<p>Il ne reste plus qu'à tester. <br>
Commencez par générer la solution puis, dans l'explorateur de tests, lancez le test (vous pouvez très bien sélectionner le test SpecFlow et lancer juste ce test) :</p>

<img src="https://github.com/user-attachments/assets/111cd8e0-f96c-42ec-8c7c-9d2f4fc72771" alt="toutes les lignes du projet Specflow sont précédées d'une coche blanche dans un rond vert" />

<p>Vous devriez obtenir toutes les lignes avec une coche verte et le message "1 Réussite" à droite.</p>

<p>Pour tester ce qui se passe en cas d'échec, on pourrait ajouter une erreur dans le programme mais c'est plus rapide d'ajouter une erreur dans le scénario. Dans le fichier feature, remplacez "20" par "21", enregistrez puis relancez le test.<br>
Cette fois vous obtenez des croix rouges avec "1 échec" et le détail du message d'erreur dans la colonne "Message d'erreur".</p>

<img src="https://github.com/user-attachments/assets/0f774573-c5a7-4294-9bbf-3806d28f9f87" alt="toutes les lignes du projet Specflow sont précédées d'une croix blanche dans un rond rouge" />

<p>Remettez la bonne valeur (20) dans feature et relancez le test pour obtenir un test réussi.</p>


<h4>7. Conclusion : pourquoi utiliser SpecFlow ?</h4>
<p>Dans la fiche sur les tests unitaires, on a vu qu'il était en fait tout à fait possible de faire des tests fonctionnels (comme l'exemple que l'on vient de montrer) sans avoir à installer SpecFlow ou quoi que ce soit d'autre. Et globalement, cela parait même plus simple à coder. <br>
Alors pourquoi SpecFlow ? <br>
Parce qu'il permet d'écrire un scénario compréhensible, donc qui peut même être rédigé par un "non-informaticien" (par exemple un product owner) qui pourra décrire le scénario voulu. C'est ensuite à l'informaticien de faire le lien avec le code. <br>
Cela permet aussi de clairement séparer les tests unitaires des tests fonctionnels dans 2 projets différents car ils n'ont pas la même vocation.</p>
