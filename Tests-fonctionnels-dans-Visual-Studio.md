Les tests fonctionnels sont faits pour s’assurer que les fonctionnalités de l'application font bien ce qui est attendu.<br>
<br>
<strong>Attention :<br>
Ce guide a été réalisé avec Visual Studio 2022 Entreprise : version LTS utilisée depuis le début de la formation et récupérable sur votre compte Azure. Il est impératif d'utiliser cette version pour limiter les problèmes.</strong><br>
<br>
Les manipulations suivantes vont être faites sur l'application 'Formes' : ouvrez cette application.


<h1>1. Installer l'extension SpecFlow</h1>
SpecFlow est une extension de Visual Studio qui permet de gérer les tests fonctionnels.<br>
Pour l'installer, allez dans le menu "Extensions > gérer les extensions".<br>
Dans la zone de recherche de la fenêtre, en haut à droite, tapez "SpecFlow". <br>
Vous devriez voir "SpecFlow for Visual Studio 2022" : cliquez sur "Installer".<br>
Vous devez alors fermer la fenêtre ainsi que Visual Studio pour que l'installation se finalise. <br>
La fenêtre de l'installeur va automatiquement se lancer. Cliquez sur "Modify" et laissez l'installation se terminer, puis "Close".<br>
Ouvrez à nouveau Visual Studio (application 'Formes').


<h1>2. Créer un projet SpecFlow</h1>
Le principe est le même que pour les tests unitaires : il faut ajouter un projet SpecFlow dans la solution contenant déjà le projet à tester. Voici la démarche :<br>
Faites un clic droit sur la solution (dans l'explorateur de solutions), sélectionnez "Ajouter > nouveau projet". <br>
Dans la barre de recherche, tapez "specflow". Vous devriez obtenir un seul résultat : "SpecFlow Project".<br>
Sélectionnez-le et cliquez sur 'Suivant'.<br>
Dans la nouvelle fenêtre, donnez un nom au projet (traditionnellement "SpecFlow" suivi du nom du projet à tester, donc par exemple ici, "SpecFlowFormes") et gardez le chemin par défaut qui est le chemin de la solution qui contient le projet à tester.<br>
Cliquez sur "Créer". <br>
Dans la fenêtre suivante, "Create New SpecFlow Project", prenez les valeurs suivantes :<br>
<ul><br>
<li>Framework : .NET Framework 4.8</li><br>
<li>Test Framework : MSTest</li><br>
<li>Add FluentAssertions library : coché</li><br>
</ul><br>
Cliquez sur "Create".<br>
Remarquez que dans la partie "Explorateur de solutions", le projet SpecFlow a été ajouté, en plus du projet à tester.


<h1>3. Lier le projet à tester au projet SpecFlow</h1>
Pour que le projet SpecFlow puisse tester le projet d'origine, il faut faire le lien, dans la même logique que pour les tests unitaires. <br>
Dans l'explorateur de solutions, au niveau du projet SpecFlow, faites un clic droit sur "Dépendances" et sélectionnez "Ajouter une référence de projet". <br>
Dans la nouvelle fenêtre, partie "Projets > Solution", la liste des projets apparait. Sélectionnez le projet "Formes", puis "OK".<br>
<br>
Même si vous n'avez pas encore écrit de test, commencez par générer la solution (menu "Générer > générer la solution"). <br>
Si vous obtenez une erreur du genre "Valeur 'nullable' non valide…", alors voici la démarche à suivre :<br>
Faites un clic droit sur le projet 'SpecFlowFormes' > Modifier le fichier de projet.<br>
Dans le fichier qui s'est ouvert, en dessous de la balise '<PropertyGroup>', ajoutez la ligne suivante :<br>
<pre><code><LangVersion>10.0</LangVersion><br>
</code></pre><br>
Ce groupe de balises contient déjà 3 lignes.<br>
Enregistrez le fichier puis faites à nouveau 'Générer > Générer la solution'.<br>
Normalement l'erreur doit disparaitre.<br>
<br>
Ouvrez l'explorateur de tests (menu Test). Remarquez qu’SpecFlowFormes' s'est ajouté dans la liste des projets de tests. Déroulez le projet pour voir ce qu'il contient :<br>

![img4](https://github.com/user-attachments/assets/ce765b89-f1ed-4898-bec8-ed2cb0763856)

Vous remarquez que le contenu n'a rien à voir avec votre projet (AddTwoNumbers) : c'est juste un exemple qui s'installe automatiquement.<br>
Lancez tous les tests : vous allez obtenir des triangles avec point d'exclamation pour SpecFlowFormes.<br>

![img5](https://github.com/user-attachments/assets/40c80791-b88c-4b2d-8169-01cfbb922b85)

Par la suite, plutôt que de relancer tous les tests, vous pourrez faire un clic droit sur 'SpecFlowFormes' pour n'exécuter que les tests de ce projet.


<h1>4. Créer un scénario</h1>
Pour voir à quoi ressemble un test, dans l'explorateur de solutions, projet "SpecFlow", déroulez le dossier "Features" et double cliquez sur "Calculator.feature" pour ouvrir le fichier. Vous obtenez ceci :
<pre><code>Feature: Calculator
![Calculator](https://specflow.org/wp-content/uploads/2020/09/calculator.png)
Simple calculator for adding **two** numbers

Link to a feature: [Calculator](SpecFlowFormes/Features/Calculator.feature)
***Further read***: **[Learn more about how to generate Living Documentation](https://docs.specflow.org/projects/specflow-livingdoc/en/latest/LivingDocGenerator/Generating-Documentation.html)**

@mytag
Scenario: Add two numbers
	Given the first number is 50
	And the second number is 70
	When the two numbers are added
	Then the result should be 120
</code></pre>

Le fichier contient le code d'un scénario qui doit permettre d'exécuter automatiquement un test fonctionnel. Il est écrit en langage Gherkin pour être le plus compréhensible possible. En effet, les scénarios peuvent très bien être écrits par un non-informaticien (Product owner, par exemple) qui exprime ici ce qu'il attend au niveau fonctionnalités. <br>
<br>
En gros, le scénario est sous forme d'une phrase de type "Si on donne cette information (given) lors d'un traitement précis (when), on doit alors obtenir ce résultat (then)". <br>
Ici, le scénario est un exemple qui permet de contrôler l'addition entre 2 nombres. <br>
Pour le transposer à l'application Formes, on va imaginer le scénario suivant : "si je saisis la valeur 5 et que je clique sur le bouton radio "carré", je dois obtenir le périmètre 20". <br>
<br>
Du coup, voici ce que cela pourrait donner en modifiant le fichier précédant (et en enlevant tout ce qui n'est pas utile) :<br>
<br>
<pre><code>Feature: Formes

Scenario: Calcul perimetre carre
	Given je saisi la valeur 5
	When je clic sur le bouton radio carre
	Then le perimetre est 20
</code></pre>

Bien sûr, il est pertinent aussi de changer le nom du fichier, par exemple "SpecFlowFormes.feature". Pensez à toujours renommer proprement en utilisant clic droit + renommer. <br>
Les phrases sont très claires. Et là justement vous devez vous dire "mais comment diable l'ordinateur est-il capable de les comprendre ?". C'est là que le travail de l'informaticien intervient.


<h1>5. Écrire le code correspondant au scénario</h1>
Le fichier feature va se lier à un fichier cs qui va contenir le code du test à exécuter et qui contient les tags en lien avec le scénario. Dans ce qui a été installé, ce fichier a déjà été créé : vous le trouverez dans le dossier "StepDefinitions" du projet SpecFlow. Pour le moment, il s'appelle "CalculatorStepDefinitions.cs". Double cliquez dessus pour l'ouvrir. <br>
Voici son contenu (en enlevant les commentaires et le contenu des méthodes, car tout ça va changer et le but est d'abord de comprendre le lien entre les 2 fichiers) :<br>
<pre><code>namespace SpecFlowFormes.StepDefinitions
{
    [Binding]
    public sealed class CalculatorStepDefinitions
    {
        [Given("the first number is (.*)")]
        public void GivenTheFirstNumberIs(int number)
        {
        }

        [Given("the second number is (.*)")]
        public void GivenTheSecondNumberIs(int number)
        {
        }

        [When("the two numbers are added")]
        public void WhenTheTwoNumbersAreAdded()
        {
        }

        [Then("the result should be (.*)")]
        public void ThenTheResultShouldBe(int result)
        {
        }
    }
}
</code></pre>

Remarquez les tags qui correspondent à l'ancien fichier feature. On retrouve les ordres (given, when, then) et les phrases. <br>
Certaines phrases contenaient une valeur (120…) qui devait être exploitée, d'où la présence de "(.*)" dans la phrase et la présence d'un paramètre dans la signature de la méthode, pour récupérer la valeur. <br>
Les noms des méthodes sont libres, mais ils sont par défaut créés pour correspondre aux noms des tags. <br>
<br>
Par rapport à notre nouveau scénario, on pourrait modifier le contenu du fichier cs existant. Mais l'idée est de vous montrer comment générer automatiquement le fichier déjà prérempli. <br>
Supprimez le fichier "CalculatorStepDefinitions.cs". Dans le fichier feature, faites un clic droit n'importe où et choisissez "Define Steps". La fenêtre reprend les 3 lignes du scénario : laissez les lignes cochées car il va ainsi créer les méthodes correspondantes avec les bons tags. Remarquez en bas, qu'il va créer une classe ("FormesStepDefinitions").<br>
Cliquez sur "Create".<br>
Le fichier s'est ajouté dans l'explorateur de solutions, projet "SpecFlowFormes", dossier "StepDefinitions". Il s'est normalement aussi ouvert.<br>
Remarquez que le squelette est construit. Il n'y a plus qu'à remplir.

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

Remarquez bien la correspondance entre les tags et le fichier feature. Pour vous convaincre que le lien existe bien, allez dans le fichier feature, cliquez par exemple sur la ligne "Given", faites un clic droit sur cette ligne et sélectionnez "Atteindre la définition".<br>
Vous allez être directement redirigé vers la méthode qui correspond à ce tag. <br>
<br>
Il ne reste plus qu'à remplir la classe FormesStepDefinitions pour exécuter le scénario demandé. <br>
<br>
Pour cela, il faut accéder à FrmFormes qui se trouve dans le package 'vue' du projet 'Forme'. Il faut donc ajouter le using correspondant : 

<pre><code>using Formes.vue;
</code></pre>

Pour accéder au contenu de FrmFormes, il faut ajouter une propriété de type FrmFormes :

<pre><code>private readonly FrmFormes frmFormes = new FrmFormes();
</code></pre>

Dans la première méthode (correspondant au Given), il faut récupérer l'objet graphique 'TxtValeur' pour lui affecter le contenu du paramètre (qui contient 5, dans le scénario). Sachant que l'on va manipuler des objets graphiques, il faut d'abord intégrer le using correspondant :

<pre><code>using System.Windows.Forms;
</code></pre>

Si 'Forms' n'est pas reconnu après avoir enregistré le fichier, alors, dans l'explorateur de solutions, double cliquez sur le projet SpecFlow pour ouvrir le fichier d'extension csproj. Dans le bloc '<PropertyGroup>', par exemple juste en dessous, ajoutez :

<pre><code><UseWindowsForms>true</UseWindowsForms>
</code></pre>

Enregistrez le fichier, fermez-le et retournez dans 'FormesStepDefinitions'. Normalement l'erreur doit disparaitre (pour cela, pensez à enregistrer le fichier).<br>
<br>
Vous pouvez maintenant remplir la méthode 'GivenJeSaisiLaValeur'. La récupération de l'objet graphique est identique à ce qui a été vu dans la fiche sur les tests unitaires (changez aussi le type et le nom du paramètre, les ajouts et modifications sont en gras) :

<pre><code>[Given(@"je saisi la valeur (.*)")]
public void GivenJeSaisiLaValeur(double valeur)
{
    TextBox TxtValeur = (TextBox)frmFormes.Controls["GrpForme"].Controls["TxtValeur"];
    TxtValeur.Text = valeur.ToString();
}
</code></pre>

Dans la seconde méthode (correspondant au When), il faut simuler le clic sur le bouton radio 'RdbCarre' (pour rappel, rendre visible frmFormes permet d'activer les objets graphiques et d'accéder au PerformClick) :

<pre><code>[When(@"je clic sur le bouton radio carre")]
public void WhenJeClicSurLeBoutonRadioCarre()
{
    RadioButton RdbCarre = (RadioButton)frmFormes.Controls["GrpForme"].Controls["RdbCarre"];
    frmFormes.Visible = true;
    RdbCarre.PerformClick();
}
</code></pre>

Et enfin, dans la dernière méthode (correspondant au Then), il faut récupérer le contenu de 'TxtPerimetre' qui a donc été rempli automatiquement suite aux manipulations précédentes. Il faut aussi convertir en double car ce contenu est du texte qui devra ensuite être comparé avec le paramètre 'resultat' qui est au format double. On aurait pu éviter cette conversion en mettant un paramètre de type 'string', mais l'idée ici est de bien montrer que les valeurs manipulées sont de type 'double'.<br>
Pour finir, l'Assert permet de comparer l'information récupérée dans 'perimetre' et le résultat attendu dans 'resultat'.

<pre><code>[Then(@"le perimetre est (.*)")]
public void ThenLePerimetreEst(double resultat)
{
    TextBox TxtPerimetre = (TextBox)frmFormes.Controls["GrpMesures"].Controls["TxtPerimetre"];
    double perimetre = double.Parse(TxtPerimetre.Text);
    Assert.AreEqual(resultat, perimetre);
}
</code></pre>


<h1>6. Tester</h1>
Il ne reste plus qu'à tester. <br>
Commencez par générer la solution puis, dans l'explorateur de tests, lancez le test (vous pouvez très bien sélectionner le test SpecFlow et lancer juste ce test) :<br>

![img6](https://github.com/user-attachments/assets/111cd8e0-f96c-42ec-8c7c-9d2f4fc72771)

Vous devriez obtenir toutes les lignes avec une coche verte et le message "1 Réussite" à droite.<br>
<br>
Pour tester ce qui se passe en cas d'échec, on pourrait ajouter une erreur dans le programme mais c'est plus rapide d'ajouter une erreur dans le scénario. Dans le fichier feature, remplacez "20" par "21", enregistrez puis relancez le test.<br>
Cette fois vous obtenez des croix rouges avec "1 échec" et le détail du message d'erreur dans la colonne "Message d'erreur".<br>

![img7](https://github.com/user-attachments/assets/0f774573-c5a7-4294-9bbf-3806d28f9f87)

Remettez la bonne valeur (20) dans feature et relancez le test pour obtenir un test réussi.


<h1>7. Conclusion : pourquoi utiliser SpecFlow ?</h1>
Dans la fiche sur les tests unitaires, on a vu qu'il était en fait tout à fait possible de faire des tests fonctionnels (comme l'exemple que l'on vient de montrer) sans avoir à installer SpecFlow ou quoi que ce soit d'autre. Et globalement, cela parait même plus simple à coder. <br>
Alors pourquoi SpecFlow ? <br>
Parce qu'il permet d'écrire un scénario compréhensible, donc qui peut même être rédigé par un "non-informaticien" (par exemple un product owner) qui pourra décrire le scénario voulu. C'est ensuite à l'informaticien de faire le lien avec le code. <br>
Cela permet aussi de clairement séparer les tests unitaires des tests fonctionnels dans 2 projets différents car ils n'ont pas la même vocation.<br>