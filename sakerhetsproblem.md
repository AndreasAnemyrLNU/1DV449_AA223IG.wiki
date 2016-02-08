##Säkerhetsproblem

##CSRF (Problem)
####Teori
[X]

####Påverkan/Följder


####Åtgärd
[X]

***

##CSRF (Problem)
Applikationen är sårbar genom att anrop inte kontrolleras.
####Teori
[X]

####Påverkan/Följder
Någon som lyckas med CSRF kan troligen göra allt som den inloggade användaren kunnat gjort.

####Åtgärd
En vanlig åtgärd för att förhinra en CSRF-attack är att implementera ett Synchronizer token pattern.
I korthet innebär det att om servern har en route öppen för inkommande http förfrågan med verbet POST så kontrollerar servern om det finns en bifogad token i anropet. Finns det inte så behandlas inte anropet och detta ger ett bra skydd.

* Exempel på inplmentation i ett html form
    <input type="hidden" name="csrfmiddlewaretoken" value="KbyUmhTLMpYj7CD2di7JKP1P3qmLlkPt" />
[X]

***