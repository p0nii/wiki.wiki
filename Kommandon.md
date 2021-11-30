# Linux Kommandon
- pwd (print working directory) Visar namnet på den katalog där du står.
- ls (list) Visar alla filer som finns i den nuvarande katalogen.
- cd (change directory) Ändrar vilken katalog du står i. 
- man (manual)
- rm (ta bort filer)
- mv (move) mv gammaltnamn nyttnamn, flyttar en fil till en ny filkatalog och/eller byter namn på den.
- cat (concatenate files) visar en fils innehåll.
- clear (rensar hela rutan)
- mkdir (make directory), (skapar en mapp) 
- sudo (administratörrättigheter) 
- nano (textredigerare/ anteckningar)
- which
- whoami (visar information om användaren)
- id
- apt
- top , visar en lista över aktiva processer. (uppdateras)
- ps , visar alla processer som är igång just nu.
- kill , dödar en process.
- cp , kopierar fil eller katalog
- echo , Skriver ut (ekot) en sträng av text i terminalfönstret.
- history

## Roliga saker
- apt install cowsay (få upp en kossa i terminalen :) ) echo | cowsay


# bash 
Vi kan navigera i bash med piltangenterna.
- uppåtpil ger oss det förra kommandot vi skrev.
- control+a (^A) flyttar markören till början av kommandoraden.
- control+e (^E) flyttar markören till slutet av kommandoraden.
- control+w (^W) suddar ut ordet före markören. 
- control+c (^C) avslutar ett program.

# Git
- git init (skapar en repository i mappen du står i på din dator)
- git add (lägger till filen till repositoryn)
- git rm (ta bort filer) 
- git commit eller git commit -m
- git status (visar filer som ändrats) 
- git log (visar alla commits och ID)
- git show
- git push (slutlig uppladdning till repository) 

# Docker
- docker rmi (remove image) 
- docker run <image> --> container
- docker ps , listar containers
- docker stop <id/namn på container>
- docker ps -a
- docker rm <id/namn på container> 
- docker --help