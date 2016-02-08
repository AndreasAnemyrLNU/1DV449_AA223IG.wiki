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
Vid inloggning saknas länkat script.

***

##Javascript
En grundregel som är rekommenderat att följa är att man gör inlänkning till javascript efter att större delen av DOM-trädet har genomförts. Det betyder att om man som profesionell webbutvecklare väljer att placera en inlänkning på ett annat ställe än precis innan sluttaggen av body gör man det för att man vet att det inte påverkar användaren på ett negativst sätt. För denna applikationen bör man troligen placera inlänkningen från head till body.[1][5]

####Anrop:
GET: localhost:3000

####Åtgärd:
Analysera koden och eventuellt flytta precis innan sluttaggen för body.

<img src="./head_js.png" alt="Drawing" style="width: 20px;"/>
* Bildtext: Tveksam placering av inlänkade javascript

***

##Minifiera Javascript
För att påskynda inladdningn av javascript kan man till exempel använda sig av Douglas Crockfords minifieringsverktyg JSMin. Verktyget kan analysera koden och ta bort tecken som inte behöver finnas i den kod som publiceras. Detta omfattar till stor del kommentarer och white spaces 

######Exempelkod (ej från laborationens applikation)
    var is={ie:navigator.appName=='Microsoft InternetExplorer',java:navigator.javaEnabled(),ns:navigator.appName=='Netscape',ua:navigator.userAgent.toLowerCase(),version:parseFloat(navigator.appVersion.substr(21))||parseFloat(navigator.appVersion),win:navigator.platform=='Win32'}is.mac=is.ua.indexOf('mac')>=0;if(is.ua.indexOf('opera')>=0{is.ie=is.ns=false;is.opera=true;}if(is.ua.indexOf('gecko')>=0){is.ie=is.ns=false;is.gecko=true;}  

* Exempel på minifierad javascript med hjälp av Crockfords JSMin. [2]

***

####Ej minisierad Jquery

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
Vad gäller jquery kan behöver man inte själv minifiera befintlig kodbas. Istället länkar man om till minifierad version. Det rekommenderas då jquery blir tungt