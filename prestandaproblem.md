##HTTP 404 (PROBLEM)
####Teori:
För att eliminera risken för onödigt många anrop mot en webbserver ligger det på webbutvecklarnas ansvar att rensa bort eventuell kod som genererar onödiga frågor som servern måste besvara/behandla. I det fall att webbutvecklare inte tar det ansvaret riskerar man att användaren får en sämre laddningstid. Vilket även innebär sämre upplevelse för användaren.[4]

***

####Anrop:
GET: localhost:3000

<img src="./materialize.png" alt="Drawing" style="width: 20px;"/>
* Chrome Inspector markerar saknad resurs med röd markering

####Åtgärd:
Kontroller vikten av resursen. Alternativt rensa eller kommentera ut kod. 

***

####Anrop:
POST: http://localhost:3000/message

<img src="./missing_js.png" alt="Drawing" style="width: 20px;"/>
* Chrome Inspector markerar bla ett saknar javascript som är inlänkat

####Åtgärd:
Vid inloggning saknas länkat script. Kontrollera vad skriptet är ämnat för innan länken tas bort. Ett alternativ är att kommentera ut det tills vidare.

***

##Javascript i slutet av body (Problem)
####Teori
Den grundregel som brukar rekommenderas är att inlänkning till javascript genomförs först efter att större delen av DOM-trädet har genererats. Det betyder att om man som profesionell webbutvecklare väljer att placera inlänkningar på ett annat ställe gör man det förhoppningsvis, för att man vet att det inte påverkar användaren på ett negativt sätt. Vad gäller aktuell applikation gör man förmodligen en bättre alternativ genom att flytta länkningarna till position strax innan stängningen av bodytaggen skett.[1][5]

####Anrop:
GET: localhost:3000

####Åtgärd:
Analysera koden och eventuellt flytta precis innan sluttaggen för body.

<img src="./head_js.png" alt="Drawing" style="width: 20px;"/>
* Bildtext: Tveksam placering av inlänkade javascript

***

##Minifiera Javascript (Problem)
####Teori
För att påskynda inladdningn av javascript kan man till exempel använda sig av Douglas Crockfords minifieringsverktyg JSMin. Verktyget kan analysera koden och ta bort tecken som inte behöver finnas i den kod som publiceras. Detta omfattar till stor del kommentarer och white spaces[7]

######Exempelkod (ej från laborationens applikation)
    var is={ie:navigator.appName=='Microsoft InternetExplorer',java:navigator.javaEnabled(),ns:navigator.appName=='Netscape',ua:navigator.userAgent.toLowerCase(),version:parseFloat(navigator.appVersion.substr(21))||parseFloat(navigator.appVersion),win:navigator.platform=='Win32'}is.mac=is.ua.indexOf('mac')>=0;if(is.ua.indexOf('opera')>=0{is.ie=is.ns=false;is.opera=true;}if(is.ua.indexOf('gecko')>=0){is.ie=is.ns=false;is.gecko=true;}  

* Exempel på minifierad javascript med hjälp av Crockfords JSMin. [2]

***

####Ej minifierad Jquery

    	for ( ; i < length; i++ ) {
		// Only deal with non-null/undefined values
		if ( (options = arguments[ i ]) != null ) {
			// Extend the base object
			for ( name in options ) {
				src = target[ name ];
				copy = options[ name ];

				// Prevent never-ending loop
				if ( target === copy ) {
					continue;
				}

				// Recurse if we're merging plain objects or arrays
				if ( deep && copy && ( jQuery.isPlainObject(copy) || (copyIsArray = jQuery.isArray(copy)) ) ) {
					if ( copyIsArray ) {
						copyIsArray = false;
						clone = src && jQuery.isArray(src) ? src : [];

					} else {
						clone = src && jQuery.isPlainObject(src) ? src : {};
					}

					// Never move original objects, clone them
					target[ name ] = jQuery.extend( deep, clone, copy );

				// Don't bring in undefined values
				} else if ( copy !== undefined ) {
					target[ name ] = copy;
				}
			}
		}
	}

	// Return the modified object
	return target;

* Exempel på ej minifierad jquery kod från messy labbage.

####Åtgärd:
Vad gäller jquery så behöver man inte som webbutvecklare minifiera befintlig kodbas på egen hand. Istället länkar man om till identisk skript i minifierad form. Detta skript finna hos Jquery. Det rekommenderas starkt då jquery blir tungt[2]

***

##CDN för bättre prestanda (PROBLEM)
####Teori:
För att få ytterligare snabbare laddningstid rekommenderas i många fall att man flyttar länkade resurser till ett "content delivery network". Något som absolut talar för ett CDN, är att användaren har/får tillgång till resurser på kortare avstånd. Vilket kommer att innebära kortare svarstider och snabbare leveranser av resurser. [6]

***

####Åtgärd:
En första åtgärd är att testa att länka jquery till existerande CDN för att se om laddningstiderna blir bättre. Noterbart är att det är när applikationen publiceras som jämförelsen blir rättvis. Sitter man i sin lokala miljö har givetvis ett CDN mycket svårt att matcha din lokala dator.

##Inline ska beaktas (Problem)
Den aktuella applikationen innehåller både inline javascript och inline css. Detta kan orsaka problem då detta inte erbjuder samma möjligheter för cache. Däremot finns möjlighet för en länkad resurs att sparas i webbläsarens cache. Vid ett första anrop av en sida kommer det givetvis att innebära en tidsmässigt längre sidladdning, än om allt hade legat i ett enda dokument. Men detta beror på att det görs ett anrop på själva sidan, men givetvis även för samtliga länkade resurser. Vinsten kan man säga kommer nästa gång ett anrop görs till en tidigare laddad resurs. 

####Åtgärd:
Eventuell flytta över inlines till länkade filer. En eventuell prestandaförbättring kan dock vara tveksam då det inte görs speciellt många anrop till webbapplikationen. Åtgärden ses eventuellt som ej nödvändig. Däremot kan man ha det i åtanke om applikationen väsxer och blir mer omfattande.
