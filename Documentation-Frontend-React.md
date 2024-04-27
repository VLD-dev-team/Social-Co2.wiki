## Sommaire 

* Initialisation d’un nouveau projet
  * Installation de Nextjs, React, Tailwind CSS
  * Initialisation du projet 
  * Arborescence du projet  
* Commandes de base 
  * Next start 
  * Next dev
  * Next build 
* Composants React
  * Qu’est ce qu’un composant 
  * Définition d’un composant
* Tailwind CSS 
  * Utilisation des classes pour la mise en forme 
* Déploiement 
  * Export dynamique/statique 
  * Résultat de la commande 
* Ressources 
  * Documentation React 
  * Documentation NextJS
  * Documentation Tailwind CSS

## Initialisation d'un nouveau projet  
1. Installation des paquets nécessaires à la création d’un projet `NextJS` (nécessite au préalable d’installer `NojeJs` sur sa machine) :

```
npm install next@latest react@latest react-dom@latest
```
2. Ensuite on utilise la commande : 
```
npx create-next-app@latest 
```
3. On peut ensuite définir le nom du projet ainsi que différents paramètres : 

![image](https://github.com/VLD-dev-team/Social-Co2/assets/158568718/421d9a66-983b-4dec-9393-246643f1acb6)

Dans notre cas, nous avons choisi d'utiliser `Tailwind CSS` et le langage `Typescript`

### Arborescence du projet 

Le projet se structure en 2 dossiers de fichier distinct : un dossier /app contenant les différentes pages et composants `React`, et dans notre cas un dossier /public contenant les différentes images utilisés dans la page. 

## Commandes de bases 

* ```npm run dev``` : Permet de lancer `NextJs` en mode développement, ainsi on obtient en local une version de notre projet mise à jour en temps réel au fur et à mesure que l’on code. 
* ```npm run start``` : Permet de lancer le serveur `NodeJS` pour un éventuel déploiement.
* ```npm run build``` : Permet d’obtenir une version de notre projet optimisé à des fins d’hébergement sur un serveur et de publication en ligne. 

## Composants React 

### Qu’est ce qu’un composant React

Un composant `React` peut se définir comme une fonction `Javascript` avec du code `HTML` à l’intérieur. Traditionnellement, on utilise le préfixe `export default` suivi du nom de notre composant en utilisant la syntaxe `function Nom_de_la_fontion`, ici il est important de noter l’usage obligatoire d’une lettre majuscule pour le nom de notre composant sinon cela ne fonctionne pas.

![image](https://github.com/VLD-dev-team/Social-Co2/assets/158568718/4314e936-96b0-4a3e-a73c-f8b87a3270f3)

## Tailwind CSS

Dans le cadre de la création de la page web en `React`, le choix à été fait d’utiliser le framework `CSS` `Tailwind CSS`. Globalement, `Tailwind CSS` repose sur l’utilisation de classes prédéfinies qui nous évite d’écrire des lignes entières de code en CSS. Pour donner un exemple plus précis : 

```
<div ClassName='bg-blue'><h1>Rend l'arrière-plan bleu</h1></div>
```

## Déploiement 

Le déploiement à des fins de production se fait en utilisant la commande `npm run build`. Cependant cette commande permet d’obtenir 2 types de rendus : un rendu statique et un autre dynamique. La différence majeure entre ces 2 types d’export réside dans le fait que certaines fonctionnalités ne sont pas supportées dans le cadre d’un rendu statique. Nous avons préféré un rendu statique car nous n’avions qu’une seule page web (en `React`) à déployer. Pour obtenir ce type de rendu, il faut modifier le fichier de configuration de `Nextjs` afin de préciser que l’on souhaite un rendu statique comme ceci : 

![image](https://github.com/VLD-dev-team/Social-Co2/assets/158568718/8bcf6235-075a-41f8-8e7a-77c41e00237a)


L’exécution de la commande produit un dossier `out` avec des fichiers au format `HTML` que l’on peut ensuite déployer sur un serveur. 


## Ressources 

* Documentation React : https://react.dev/learn

* Documentation NextJS : https://nextjs.org/docs

* Documentation Tailwind CSS : https://tailwindcss.com/docs/installation
