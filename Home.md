# 2020-05-13
Jag har förbättrat min felhantering och lagt till kommentarer i koden. 

# 2020-05-12
Jag har flyttat slimfiler till kataloger som matchar roternas namn och har även dömp om alla routers utifrån RESTful routers. Har även fixat krypterade lösenord med BCrypt så att passordet inte lagras i klartext i databasen. 
# 2020-05-07
Jag har börjat på kompleteringarna och har nu fixat så att det går att chatta. Jag fick problem med att det i tabellen saknades vilken av de två chattarna det var som hade skrivit så jag fick lägga till det. Jag ska fixa REST och döpa om mina routers imon

# 2020-04-26
Idag har jag fixat så att alla routers är kopplade rätt så att man exempelvis kommer tillbaka till rätt sida efter man bytt lösenord. Jag har fixat så att man inte ser lösenordet när man skriver in det, med jag har inte hashat det än men jag gör det senare om jag hinner. Jag har även fixat till min css, som fortfarande inte är värdens finaste, men jag har iaf fixat lite css på startsidan och fixat så det ser lite bättre ut när man skapar ett nytt konto. 

# 2020-04-23
Jag har fixat så att man kan ändra i sitt konto, exepmelvis ändra lösenord eller användarnamn. Jag hade problem med det först men sen märkte jag att jag hade råkat skriva "from" istället för "form" och att jag även hade blandat ihop variablerna eftersom jag hade blandat svenska och engelska, men jag ändrade det och nu fungerar det att ändra i sitt konto. Nästa gång ska jag fixa så att man kan radera konton och även börja kolla om jag kan fixa så att man kan chatta med andra användare. 

# 2020-04-16
Har lagt till css och skapat ett grid. Jag hade lite problem med gridet eftersom jag bara ville att det skulle visas ibland man jag fixade det genom att lägga till `showGrid:false` och `showGrid:true`, så att det endast visas när jag vill

# 2020-04-10
Jag har gjort det möjligt att ändra i kontot och har även fixat med sessions för att hålla reda på vilka användare som är inloggade. 

# 2020-03-27
Jag har börjat med CRUD och har nu gjort det möjligt att skapa en ny användare. När man skapar en ny användare så behövde jag sätta ett nytt id på den användaren, detta gjorde jag genom att leta upp det högsta värdet och la sedan till 1 för att alltid få fram det högsta värdet. 
``result = db.query("SELECT MAX(id) as id FROM user;")
    first_result = result.next
    id=first_result['id'];
    id=id+1;  ``
Jag tror att det finns en betydligt smartare lösning så ska kolla på det. 

# 2020-03-18
Jag har testat olika sätt att strukturera slimfilerna, är ennu inte säker på vilket sätt som är det bästa. Har även lagt till hjälpfunktion och fel hantering vid inloggning. Har även lagt till lite css. Nästa gång ska jag bestämma exakt hur slimfilerna ska vara strukturerade och skapa en ny sida för att man ska kunna skapa ett konto. 


# 2020-03-04
Jag har gjort ett ER diagram för min databasmodell. Er diagram ligger som en pdf i projektet. Sedan skapade jag databastabellerna i DB Browser. Jag la in några rader i tabellerna och testade att jag kunde köra select. 
Sedan skapade jag en layout.slim och en login sida och kopplade login sidan till en startsida där jag hämtade användare från databasen 

