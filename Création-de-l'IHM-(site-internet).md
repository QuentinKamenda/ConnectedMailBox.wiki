# Création d'un site internet pour la balance connectée:

`En cours...`

## 1. Introduction:

La finalité de ce tutoriel est de se créer une interface homme-machine qui permettra de visualiser les données intéressantes, liées à notre boîte aux lettre bien évidemment! Cette interface prendra la forme d'une page html (avec un peu de code en AngularJS tout de même!). On y retrouvera notamment la section `Archives` où nous pourrons retrouver les dernières photos prises par notre "Connected MailBox" et également une section plus informative, permettant de récupérer en temps réel le poids du contenu de notre boîte.

L'objectif n'est pas ici détailler chaque ligne de code html/AngularJS mais plutôt d'y identifier quelques parties que vous pourrez modifier à votre guise. 

> La page utilisée pour le projet est diponible sur le GitHub `ConnectedMailBox` sous le nom `index.html`.

## 2. Création du fichier

Pour créer la page html, rien de plus simple. Créez un fichier texte: `NouveauTexte.txt` et le renommer `index.html`. En executant le fichier, votre navigateur internet préféré ouvre une page web (vierge bien sûr). 

Pour remplir cette page, il vous suffit d'écrire dans le fichier comme dans un fichier texte classique (Clic droit, Ouvrir Avec..., Bloc Notes). 
> Je vous conseille de télécharger un logiciel style "NotePad++" pour avoir les couleurs et autres indentations.

Passons maintenant au squelette de la page:

La partie `head` contient le code fonctionnel de la page. C'est là qu'on y importe les bibliothèques et scripts utiles à l'execution de la page.

Les liens et scripts déjà présents permettent la connexion à la constellation, aux codes JQuery et à Bootstrap (permettant d'avoir un affichage adaptatif et nettement plus ergonomique que la version de base). On y définit également l'encodage (ici l'UTF-8). 
```ruby
<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml" ng-app="MyDemoApp">
```
```ruby
<head>
    <title>Boîte aux lettres connectée</title>
```
```ruby	
<!-- Bibliothèques à importer>	</!-->
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/css/bootstrap.min.css" integrity="sha384-rwoIResjU2yc3z8GV/NPeZWAv56rSmLldC3R/AZzGRnGxQQKnKkoFVhFQhNUwEyJ" crossorigin="anonymous">
    <script type="text/javascript" src="https://code.jquery.com/jquery-2.2.4.min.js"></script>
    <script type="text/javascript" src="https://ajax.aspnetcdn.com/ajax/signalr/jquery.signalr-2.2.1.min.js"></script>
    <script type="text/javascript" src="https://cdn.myconstellation.io/js/Constellation-1.8.1.min.js"></script>
    <script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.7/angular.min.js"></script>
    <script type="text/javascript" src="https://cdn.myconstellation.io/js/ngConstellation-1.8.1.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-alpha.6/js/bootstrap.min.js" integrity="sha384-vBWWzlZJ8ea9aCX4pEW3rVHjgjt7zpkNpZk+02D9phzyeVkE+jo0ieGizqPLForn" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/magnific-popup.js/1.1.0/jquery.magnific-popup.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mixitup/2.1.11/jquery.mixitup.min.js"></script>
```
```ruby
<!-- Déclaration de l'encodage>	</!-->	
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
```   
```ruby
<script>
/* On code ici en AngularJS */
</script		
<style>
/* On code ici en CSS */	
</style>
</head>
<body ng-controller="MyController" onload="$archives();">
/* On code ici en html */
</body>
</html>`
```

## 3.Partie Javascript

La partie JavaScript est destinée à contenir les scripts nécessaires à l’exécution de la page, sa partie fonctionnelle.

C'est notamment dans cette partie que la page va se connecter à contellation:

On crée une varible servant à stocker l'IP du serveur où est hébergée la constellation. Remplacer l'IP par `window.location.origin` permettra de récupérer automatiquement l'adresse du serveur en passant par le site.
```ruby
var serveur = 192.28.10.2;
```				
On se crée un client pour nous connecter à la Constellation en question:

> Il vous aura fallu, au préalable, créer un Credential dans le Credentil repository sur la page constellation de votre serveur. Nous prenons par exemple comme clé: User, 123.

((screen de la constellation))
```ruby	
        var myDemoApp = angular.module('MyDemoApp', ['ngConstellation']);
        myDemoApp.controller('MyController', ['$scope',  'constellationConsumer', function ($scope, constellation) {
	
		constellation.initializeClient(serveur+":8088", "123", "User");

		$scope.Name = serveur;			// Variable de stackage du nom de la constellation.
        }
```
Et on s'y connecte:
```ruby
		constellation.connect();
```
Pour effectuer quelques actions en lien avec la Constellation , il faut écrire juste à la suite de  
`InitializeClient`, par exemple on écrit juste que nous sommes connectés dans la console:
```ruby
constellation.onConnectionStateChanged(function (change) {
			if (change.newState === $.signalR.connectionState.connected) {
					// Code tant qu'on est connecté à la constellation.
			
				console.log("Je suis connecté");
				$scope.Isconnected = true;
}
else {
					// Code si on n'est pas connecté à la constellation.
					
				console.log("Je ne suis pas connecté");
				$scope.Isconnected = false;
			}
			$scope.$apply();
```
Nous avons maintenant la possibilité de communiquer pleinement avec notre constellation. Pourquoi pas, par exemple, s'abonner à un State Object:
Nous créons une variable de stockage:
```ruby				
		$scope.bal = {};
```
Et nous abonnons au State Object (le code pour chaque State Object est disponible sur la Page développeur de Constellation:

((screen constellation </>))

```ruby
constellation.registerStateObjectLink("*", "BalancePackage", "Balance", "*", function (so) 		// S'abonne au State Object "Balance" du package "BalancePackage".
				{
					$scope.$apply(function() {
						$scope.bal = so;
					});
				});
```
De même maintenant nous pouvons invoquer des Messages Callbacks (le code est lui aussi disponible sur la page Constellation de votre serveur:) Il s'agit d'une fonction qui sera appelée lors d'un clic sur un bouton (à définir plus tard dans le html, vous verrez).
```ruby
((screen Constellation </>))
			
		$scope.takePhoto = function () {	
				// Message CallBack "TakePhoto"
			constellation.sendMessage({ Scope: 'Package', Args: ['PackCamera'] }, 'TakePhoto', {});
		}
```
## Partie html:

Je ne vais ici pas détailler chaque ligne de code. Chaque élément est trouvable sur le site de bootstrap: http://getbootstrap.com/components/.
Vous pouvez user (et abuser) de chaque élément comme vous désirez.

```ruby
<body ng-controller="MyController" onload="$archives();">
```


Pour avoir la bannière de connexion en haut de la page:
```ruby
<!-- Alerte: Etat de connexion> 
	<div ng-show=!Isconnected>
		<div class="alert alert-danger" role="alert">
			<span class="glyphicon glyphicon-exclamation-sign" aria-hidden="true"></span>
			<span class="sr-only">Error:</span>
			Je ne suis connecté à aucune constellation.
			</div>
	</div>
	<div ng-show=Isconnected>
		<div class="alert alert-success" role="alert">
			<span class="glyphicon glyphicon-ok" aria-hidden="true"></span>
			<span class="sr-only">Success:</span>
			Je suis connecté à la constellation.
			</div>
	</div>	
</!-->	
	
<!-- Titre> 
	<h1>Page Angular pour la boîte aux lettres.</h1>
</!-->

<!-- Etat de connection> </!-->	
	<div ng-show=Isconnected>
		<div class="well">
			<h3>Vous êtes connecté sur {{ Name }}.  </h3>	
		</div>
	</div>	
```
```ruby	
<!-- Bouton du menu déroulant pour le choix de page> </!-->	
<div class="dropdown">
  <button class="btn btn-info dropdown-toggle" type="button" id="dropdownMenu1" data-toggle="dropdown" aria-haspopup="true" aria-expanded="true">
    Menu
  </button>
  <ul class="dropdown-menu" aria-labelledby="dropdownMenu1">
    <li><a href="#" ng-click="controle()">Contrôle</a></li>
    <li><a href="#" ng-click="archives()">Archives</a></li>
  </ul>
</div>
```
Pour utiliser le menu déroulant, il vous faut ajouter les fonctions suivantes dans le script:
```ruby
$scope.current = "0";			// Variable correspondant à la page en cours.
```
```		
<!-- Gestion des pages en cours> </!-->		 
		$scope.acceuil = function (){
			$scope.current = "0";
			$scope.$apply;
		}
		$scope.controle = function (){
			$scope.current = "1";
			$scope.$apply;
		}
		$scope.archives = function (){
			$scope.current = "2";
			$scope.$apply;
		}
        }]);
```


Si vous désirez utiliser une page de login, en voici un exemple. Il s'agit juste de l'affichage, la fonction de connexion n'est pas implémentée:
```ruby	
<!-- Login Page> 
	<div class="well">
		<h1>Page de connexion</h1>
		<p>Cette page n'est pas fonctionnelle, si vous n'êtes pas connecté, vérifiez bien l'addresse IP de votre constellation (et si celle ci est bien configurée).</p>
		<div class="col-md-6 col-md-offset-3">
			<h2>Login</h2>
			<form name="form" ng-submit="vm.login()" role="form">
				<div class="form-group" ng-class="{ 'has-error': form.ipadd.$dirty && form.ipadd.$error.required }">
					<label for="IPadd">IPv4 address</label>
					<div class="input-group">
						<span class="input-group-addon" role="group">http://</span>
						<input type="text" class="form-control" ng-model="ipadd" id="ipadd" aria-describedby="ipadd" placeholder="IPv4 address" aria-label="IP address">
						<span class="input-group-addon">:8088</span>
						<span ng-show="form.ipadd.$dirty && form.ipadd.$error.required" class="help-block">IP URL is required</span>
					</div>
				</div>
				<div class="form-group" ng-class="{ 'has-error': form.username.$dirty && form.username.$error.required }">
					<label for="username">Credential Key Name</label>
					<input type="text" name="username" id="username" class="form-control" ng-model="vm.username" placeholder="Username" required />
					<span ng-show="form.username.$dirty && form.username.$error.required" class="help-block">Username is required</span>
				</div>
				<div class="form-group" ng-class="{ 'has-error': form.password.$dirty && form.password.$error.required }">
					<label for="password">Credential Acess Key</label>
					<input type="password" name="password" id="password" class="form-control" ng-model="vm.password" placeholder="Password" required />
					<span ng-show="form.password.$dirty && form.password.$error.required" class="help-block">Password is required</span>
				</div>
				<div class="form-actions">
					<button type="submit" ng-disabled="form.$invalid || vm.dataLoading" class="btn btn-primary">Login</button>
					<img ng-if="vm.dataLoading" src="data:image/gif;base64,R0lGODlhEAAQAPIAAP///wAAAMLCwkJCQgAAAGJiYoKCgpKSkiH/C05FVFNDQVBFMi4wAwEAAAAh/hpDcmVhdGVkIHdpdGggYWpheGxvYWQuaW5mbwAh+QQJCgAAACwAAAAAEAAQAAADMwi63P4wyklrE2MIOggZnAdOmGYJRbExwroUmcG2LmDEwnHQLVsYOd2mBzkYDAdKa+dIAAAh+QQJCgAAACwAAAAAEAAQAAADNAi63P5OjCEgG4QMu7DmikRxQlFUYDEZIGBMRVsaqHwctXXf7WEYB4Ag1xjihkMZsiUkKhIAIfkECQoAAAAsAAAAABAAEAAAAzYIujIjK8pByJDMlFYvBoVjHA70GU7xSUJhmKtwHPAKzLO9HMaoKwJZ7Rf8AYPDDzKpZBqfvwQAIfkECQoAAAAsAAAAABAAEAAAAzMIumIlK8oyhpHsnFZfhYumCYUhDAQxRIdhHBGqRoKw0R8DYlJd8z0fMDgsGo/IpHI5TAAAIfkECQoAAAAsAAAAABAAEAAAAzIIunInK0rnZBTwGPNMgQwmdsNgXGJUlIWEuR5oWUIpz8pAEAMe6TwfwyYsGo/IpFKSAAAh+QQJCgAAACwAAAAAEAAQAAADMwi6IMKQORfjdOe82p4wGccc4CEuQradylesojEMBgsUc2G7sDX3lQGBMLAJibufbSlKAAAh+QQJCgAAACwAAAAAEAAQAAADMgi63P7wCRHZnFVdmgHu2nFwlWCI3WGc3TSWhUFGxTAUkGCbtgENBMJAEJsxgMLWzpEAACH5BAkKAAAALAAAAAAQABAAAAMyCLrc/jDKSatlQtScKdceCAjDII7HcQ4EMTCpyrCuUBjCYRgHVtqlAiB1YhiCnlsRkAAAOwAAAAAAAAAAAA==" />
					<a href="#!/register" class="btn btn-link">Register ?! (WTF ??)</a>
				</div>
			</form>
		</div>
	</div>
</!-->	
```
La dernière photo s'affiche qu'elle que soit la page:
```ruby	
<!-- Cadre photo de la dernière> </!-->	
	<div class="album text-muted">
		<div class="container">
			<div class="row">
				<div class="col-sm-12">
					<div class="card" style="width: auto;">
						<div class="card-block">
							<h3 class="card-title">Dernière photo prise:</h3>
							<img class="img-responsive" src="1.jpg" alt="Card image cap">
							<p class="card-text"><object data="1.txt" type="text/html" width="500" height="100"></object></p>
						</div>
					</div>
				</div>	
			</div>
		</div>
	</div>	
	
	<br></br>	
```
Les State Objects et les Messages Callbacks s'affichent sur la partie contrôle:
```ruby
<!-- Affichage des StateObjects> </!-->		
<div class="panel" ng-hide="'Isconnected === false" ng_show="current === '1'">
	<div class="panel panel-info" >
		<div class="panel-heading"><h3>State Objects</h3></div>
		<div class="panel-body">
			<p>Vous trouverez ci-dessous la liste de tous les State Objects disponibles sur la constellation {{Name}} :</p>
			<table class="table table-hover">
				<thead>
					<tr>
						<th>Sentinelle</th>
						<th>Package</th>
						<th>Name</t>
						<th> = </th>
						<th>Value</th> 
						<th>Unit</th>
					</tr>
				</thead>
				<tbody>
					<td>{{ bal.SentinelName }}</td>
					<td>{{ bal.PackageName }}</td>
					<th>{{ bal.Name }}</th>
					<td> = </td>
					<td>{{ bal.Value.Value }}</td> 
					<td>{{ bal.Value.Unit }}</td>
				</tbody>
			</table>
		</div>
	</div>
```
```ruby
<!-- Bouton de Message Callback "TakePhoto"> </!-->	
	<div class="panel panel-info" ng-hide="Isconnected === false" ng_show="current === '1'">
		<div class="panel-heading"><h3>Message Callbacks</h3></div>
		<div class="panel-body">
			<p>Vous trouverez ci-dessous la liste de tous les Message Callbacks disponibles sur la constellation {{Name}} :</p>
			<ul>
			<button ng-click="takePhoto()" type="button" class="btn btn-primary btn-lg">
				<span class="glyphicon glyphicon-camera"> <b>Cheese !</b> </span>
			</button>
			</ul>
		</div>
	</div>
</div>	
```	
Pour pouvoir cliquer sur une photo pour l'agrandir, on crée un modal qui n’apparaîtra que lors d'un clic:
	
<!-- Modal Pop Up> </!-->	
	<div class="modal fade" id="enlargeImageModal" tabindex="-1" role="dialog" aria-labelledby="enlargeImageModal" aria-hidden="true">
		<div class="modal-dialog modal-lg" role="document">
		  <div class="modal-content">
			<div class="modal-body">
			  <img src="" class="enlargeImageModalSource" style="width: 100%;">
			</div>
		  </div>
		</div>
	</div>

Il faudra cependant rajouter la fonction JS suivante:
```ruby
		$(function() {
				$('img').on('click', function() {
					$('.enlargeImageModalSource').attr('src', $(this).attr('src'));
					$('#enlargeImageModal').modal('show');
				});
		});
```
Et, petit bonus, pour avoir le curseur zoom au survol d'un photo, on rajoute un peu de CSS:
```ruby
	<style>
	img {
		cursor: zoom-in;
	}	
	</style>
```
Enfin l'album photo des archives. Chaque photo est également cliquable pour l'agrandir:
```ruby
<!-- Album Photo> <!-->
<div class="panel" ng_show="current === '2'">
	<div class="album text-muted">
		<li>
			<div class="container">
				<div class="row">
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 1</h3>
								<img class="img-responsive" src="2.jpg" alt="Card image cap">
							<p class="card-text"><object data="2.txt"></object></p>							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 2</h3>
								<img class="img-responsive" src="3.jpg" alt="Card image cap">
							<p class="card-text"><object data="3.txt"></object></p>
							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 3</h3>
								<img class="img-responsive" src="4.jpg" alt="Card image cap">
							<p class="card-text"><object data="4.txt"></object></p>
							</div>
						</div>
					</div>
				</div>
			</div>	
		</li>	
		<li>
			<div class="container">
				<div class="row">
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 4</h3>
								<img class="img-responsive" src="5.jpg" alt="Card image cap">
							<p class="card-text"><object data="5.txt"></object></p>
							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 5</h3>
								<img class="img-responsive" src="6.jpg" alt="Card image cap">
							<p class="card-text"><object data="6.txt"></object></p>
							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 6</h3>
								<img class="img-responsive" src="7.jpg" alt="Card image cap">
							<p class="card-text"><object data="7.txt"></object></p>
							</div>
						</div>
					</div>
				</div>
			</div>	
		</li>	
		<li>
			<div class="container">
				<div class="row">
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 7</h3>
								<img class="img-responsive" src="8.jpg" alt="Card image cap">
							<p class="card-text"><object data="8.txt"></object></p>
							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 8</h3>
								<img class="img-responsive" src="9.jpg" alt="Card image cap">
							<p class="card-text"><object data="9.txt"></object></p>
							</div>
						</div>
					</div>
					<div class="col-sm-4">
						<div class="card" style="width: auto;">
							<div class="card-block">
								<h3 class="card-title">Photo n° 9</h3>
								<img class="img-responsive" src="10.jpg" alt="Card image cap">
							<p class="card-text"><object data="10.txt"></object></p>
							</div>
						</div>
					</div>
				</div>
			</div>	
		</li>	
	</div>	
</div>	
</body>
```

