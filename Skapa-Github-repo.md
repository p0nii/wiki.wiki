# Hur man skapar Github-repo 

- Börja med att skapa en ssh nyckel genom att skriva "ssh-keygen"
- Lägg sedan in nyckeln på Github settings> SSH and GPG keys. Välj "New SSH key" och klistra in koden till nyckeln och spara.
- Gå till den mapp du vill skapa ditt respository och skriv "git init" 
- Om man vill så kan man lägga till en "README" genom att skriva git add README.md
- För att spara ändringen så skriver vi "git commit"
- Slutligen så laddar vi upp ändringarna till Github genom att skriva "git push" eller "git push -u origin main" om det är första gången vi laddar upp.