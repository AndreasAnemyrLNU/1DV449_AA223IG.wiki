##Säkerhetsproblem

##CSRF (Problem)
####Teori
[X]

####Påverkan/Följder


####Åtgärd
[X]

***

##CSRF (Problem)
####Teori
Applikationen är sårbar genom att anrop inte kontrolleras.

[9]

####Påverkan/Följder
Någon som lyckas med CSRF kan troligen göra allt som den inloggade användaren kunnat gjort.[9]

####Åtgärd
En vanlig åtgärd för att förhinra en CSRF-attack är att implementera ett Synchronizer token pattern.
I korthet innebär det att om servern har en route öppen för inkommande http förfrågan med verbet POST så kontrollerar servern om det finns en bifogad token i anropet. Finns det inte så behandlas inte anropet och detta ger ett bra skydd.[9]

* Exempel på implmentation i ett html form
    
    input type="hidden" name="csrfmiddlewaretoken" value="KbyUmhTLMpYj7CD2di7JKP1P3qmLlkPt"


***

##Hantering av session (Problem)
####Teori
När man loggar in aktiveras en giltig session för användaren som endast borde vara giltig tills man väljer att logga ut. 
[X]

####Påverkan/Följder
Loggar en användare in och genomför sina ärenden och sedan loggar ut så ska man inte längre komma åt ämnades sidor som hör till en inloggad.

####Åtgärd
När man väljer att logga ut måste man döda sessionen så att man inte ska kunna nå en sida ämnad för inloggad.
[X]

***