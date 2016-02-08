###HTTP 404
För att eliminera risken för onödigt många anrop mot en webbserver ligger det utvecklarens ansvar att rensa bort all kod som genererar något som servern måste behandla. Att servern returnerar en 404 på en applikations startsida bör inte förekomma

***

####Anrop:
GET: localhost:3000

####Åtgärd:
Kontroller vikten av resursen. Alternativt rensa eller kommentera ut kod.

<img src="./materialize.png" alt="Drawing" style="width: 20px;"/>

Chrome Inspector markerar saknad resurs med röd markering

***