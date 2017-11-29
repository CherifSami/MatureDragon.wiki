# Serveur

- Dépendances : 
   > `jdk (8 ou 9)`

   > `gradle (si vous ne voulez pas utiliser gradlew qui est fourni avec le projet)`

- Cloner le dossier LatexDragonServer et ce déplacer dans celui ci

- Compiler avec l'une des commandes suivantes :
   > `./gradlew build (gradlew est fourni avec le projet)`

   > `gradle build`

- Lancer le serveur avec l'une des commandes suivantes (selon votre choix précédant) :
   > `./gradlew tomcatRunWar`

   > `gradle tomcatRunWar`

##### Le serveur sera lancé sur l'url `http://localhost:8080/LibreDragon` et contient aussi la documentation du serveur.


# Client

- Dépendances :
   > `npm (gestionaire de paquets)`

   > `nodeJs`

   > `electron`

- Installation des dépendances :

   > `sudo apt-get install python-software-properties`

   > `curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -`

   > `sudo apt-get install -y nodejs`

   > `npm install electron --save-dev`

- Cloner le dépôt LatexDragonClient et ce déplacer dans celui ci

- Lancer l'application :
   > `./node_modules/.bin/electron .`
