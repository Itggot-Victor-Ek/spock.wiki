# Spock

### Var för sida
Min sida så ska man kunna byta med andra och ge information om hur maknaden för den saken du vill byta sett ut. Som shpock då fast bättre, och det är självklart dom som stulit min brilianta ide och nu tjänar pengar på den och inte jag som stulit deras.

### Enheter
Främst är det tänk att den ska fungera till mobilen, sedan platta och sist desktop.

 Galaxy S5 (360x630 pixlar)

 Ipad (768x1024 pixlar)

 Desktop (> 1024 px)
***

### Skisser
Ligger i min misc mapp, värt att notera är att jag har två exempel på mobil versasionen och valde med att gå efter exempel 2
***

### Vad gjorde jag?

### Lektion 2017-04-25
Började och så gjorde inget förra.
Jag kom på en ide och lite hur den ska se ut
nästa gång ska jag fortsätta på skisser och utveckla ideer

### Lektion 2017-04-27
Förra lektionen så kom jag på min ide och några skisser. Det svåra var att komma på iden.
Denna lektion har jag skissat alla vyer, kommit på ett namn, bestämt färger ( https://material.io/color/#!/?view.left=0&view.right=0&primary.color=00e575&secondary.color=1565C0 ) och lag in map osv på github. Jag har inte haft några problem, förutom kanske skissandet som var lite svårt att komma på ett generellt "tema".

Nästa gång så kommer jag nog bara skriva kod om inte något annat dyker upp. Koden ska främst vara till desktop då det är den jag tänkt man ska använda mest. 

### lektion 3 2017-05-02
Förra lektionen skissade jag vyer och denna så har jag jobbat på min logga och börjat på html koden, jag scrappade att göra den desktop first och gick för mobile first. Så därför var det mobile versionen jag började med. problem denna lektionen var att skapa loggan och (för någon anledning) att få min "Aside" att försvinna när det var mobile och platta versionen. 

Nästa gång kommer jag att göra klart loggan och förhoppningsvis vara minst 40% klar på mobil versionen.

### Lektion 4 2017-05-09
Förra lektionen började jag på min logga och lite på html koden. Denna lektion gjorde jag klar loggan men snabbt stötte jag på ett problem med att jag inte kunde göra den rund utan att det blev en vit kant ( när jag gjorde den till en cirkel och satte en skugga på den). Men jag löste det efter ett tag. Sedan så hann jag inte göra jättemycket mer dessvärre. Men förhoppningsvis är resten på mobilversionen inte så svårt.

Så nästa gång kommer jag förhoppningsvis komma längre på mobilversionen. (stor risk till sidetrack gissar jag dock)

### Lektion 5 2017-05-16
Jag har mellan denna och förra implementerat en graf som visar hur värdet på ett föremål ändras. Dessutom startat på den sista (om jag inte kommer på något annat) biten på min mobil sida. problem jag hade var koncentration, eftersom jag inte fick så mycket gjort. nästa gång ska jag förhoppningsvis bli klar med mobilversionen. 

### Lektion 2017-05-18
Mellan denna och förra lektionen fick jag mycket gjort, jag gjorde klart grafen och så gjorde och så började jag på att göra så  att man kan ta fram fler personer när man trycker på en knapp, den är inte perfekt men fungerar. Denna lektionen ska jag bli klar med mobil versionen då jag bara har hamburgar menyn kvar. Problme jag stöte på var att min label tryckte ut slärmen och gjorde den större så att den blev för stor och gjorde det fult. Har fortfarande inte fixat det men ska försöka lite idag. Det blir ingen till lektion men mellan denna gången och när den ska in ska jag göra 1 eller 2 skärmar till och i alla fall göra klart denna sidan med mobilen, ipad och desktop.

### 2017-06-02
Mellan förra lektionen och idag har jag gjort en massa, jag har fixat en massa med grafen då jag stött på en massa problem med den som att den får ett värde "undentified" när man öppnar sidan, den går utanför skärmen, den hade fel värden, den behövde en egen "media query" i javascript filen (Dvs jag förendrar den beroende på storlek) och den satte labeln ( "29 maj köptes bla bla bla" saken som kommer fram när man trycker på något.) fel. Det tog väldigt lång tid att fixa så jag han inte med fler sidor ( förutom en som jag gjorde för att visa lagermasker). sedan la jag även in hamburgarmenyn som visade sig också skapa en masså problem då när man tryckte in den så animerades den inte först in för jag använde "display:none" och och hade jag "opacity: 0" istället fanns den fortfarande där så man kunde inte trycka på något i bakgrunden. Så jag var tvungen att fixa det med en "sleeper" vilket tog tid att hitta hur man gjorde exakt. Jag hade även problem med att texten hoppade ut en split sekund efter att jag hade stängt menyn och det tog även tid att fixa. Den är fortfarande inte fel fri då om man trtcker på meny knappen tillräckligt snabbt kommer tillbaka pilen vara framme när hamburgar menyn ska vara det, detta hittade jag ingen fix till så jag lät det vara och hoppades på att man inte trycker så snabbt på den. Jag lade även till så att när man tryckte på "more" knappen så kom det 5 nya divs med namn som jag hämtade från min fakeade databas. Detta gjorde jag för att öva på erb inför slutprovet. Men det största problemet jag stötte på då var att hämta nuvareande datumet (i ruby) och göra så att den gick bak några timmar, jag fixade aldrig det då det inte var lika viktigt. Men sedan var det också att skapa div och lägga in alla värden, jämfört med alla andra problem jag stött på var denna den snabbaste att "fixa" eller komma på hur man gjorde. Jag la även in allt i sprite sheet sista dagen, det var lite klurigt att få allt att fungera med det men det gick efter en liten stund. Vad man kan säga om ipad och desktop veriasionen är att de gick mycket snabbare att göra då jag redan hade all min css och att jag inte stötte på för mångra stora problem förutom att fixa så att labeln inte stack ut ur skärmen som jag nämnde förut.