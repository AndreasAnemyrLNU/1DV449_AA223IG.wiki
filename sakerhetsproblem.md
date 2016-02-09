##Säkerhetsproblem

##Hantering av session (Problem)
####Teori
Vid inloggning med giltig användare når man labby message formulär. Loggar man ut så dödas ej sessionen utan lever vidare.

####Påverkan/Följder
Loggar en användare in och genomför sina ärenden och sedan loggar ut så ska man inte längre komma åt ämnades sidor som avser inloggad användare. Eftersom sessionen fortfarande existerar har man tillgång till formuläret återigen om man anropar http://localhost:3000/message med en GET. Dessutom ges full tillgång till en komplett lista av samtliga användares postade meddelanden vilket i övrigt tyder på en felaktig implemention.

![](./session_lever.png) 

 * Bilden visar att session lever vidare trots att användaren loggar ut. Vill man som utvecklare ta till det säkra före det osäkra är bästa alternativet att helt döda sessionen hos node.js.

![](./session_expired.png) 
 
 * Bilden visar terminalfösnter för aktivitet hos node.js. Servern verkar vara inställd på en automatisk rensning av session vid efter en tid. Det är absolut inte tillräckligt[13]

####Åtgärd
Döda/radera session så att den inte kan stjälas av någon annan part. [10]

***

##Säkerhetsproblem

##JSON ej skyddat (Problem)
####Teori
Json är ett flexibelt format för hantering av data. Känslig data är lätt åtkomligt om det lagras i klartext.
[12]

####Påverkan/Följder

![](./message_data.png) 

 * Bilden visar att man kan komma JSON-data där man enkelt kan se vad en användare skrivit.

####Åtgärd
Radera JSON data efter utloggning. Eventuell kryptering är ett alternativ på den lokala datorn för att försvåra för en vanlig användare att komma åt känslig daga. Vill man dessutom införa persistent lagring av meddelande får man lagra JSON mot någon form av databas.[11]

***

##SQL Injection (Problem)
####Teori
Genom att göra en sql injection genom exempelvis ett formulär är det fullt möjligt att få en databashanterare att utföra andra saker än de sakerna som utvecklarens avsikt var. 
[14]

####Påverkan/Följder
Risken finns att känslig data från databasen läcker ut och att en illasinnad person åsamkar skador på databasen och dess användare. 

![](./injection.png) 

 * Bild visar genomför Sql injection som tillträde till att posta meddelanden. Noterbart är att inte användarnamn ens existerar.

####Åtgärd
Förhinda postningar av otillåtna tecken och parameterisera samtliga mot databasen. 
Skapa en roll med begränsad rättighet för applikationen. På det sättet kan man förhindra skador av värre sort.
[14]

***

##XSS (Problem)
####Teori
För att förhindra att man får in skadlig kod via ett formulär på exempelvis ett forum __måste__ indata valideras och escapas. Det bör betonas att validering på klient är till för en bättre användarupplevelse. Avsaknad av validering på server är strängeligen förbjudet.[13]

####Påverkan/Följder
En illasinnad hacker kan stjäla sessioner genom att placera en länk på ett forum. Vid klick på länken (skadlig kod) kommer man anropa hackerns server och kan på detta sätt sno åt sig sessioner. Därefter kan hackern agera som inloggad användare på forumet.[13]

![](./leitet_xss.png) 

 * Johan Leitet (Linnéuniversitetet, Kalmar) föreläser 2011 i ämnet XSS lättbegripligt.

![](./mess_xss.png) 

 * Testar att trycka in skadlig kod på applikationen. Med ett olyckligt? resultat. Bilden visar här att informationen kan fås genom en popup vilket i sig inte innebär något speciellt. Men säg att en hacker istället väljer att vidarebefordra session till en server för att läsa av id för sessionen så är det en allvarlig säkerhetsbrist.

####Åtgärd
Förhindra att skadlig kod (t.ex inline javascript) kan postas till formuläret.
[13]


