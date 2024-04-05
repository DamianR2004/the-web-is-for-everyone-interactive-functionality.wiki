# 18-23 Maart

## Analyseren

Voor deze sprint ligt de focus op progressive enhancement. Dit betekent dat de gebruiker alsnog de gebiste functioneel kan gebruiken als er iets niet werkt. Dan moet je bijvoorbeeld denken aan javascript dat niet kan inladen of als een bepaald attribuut niet bestaat in die browser.

### Post routes

Voor de nieuwe sprint moesten we weer bedenken welke post-routes we willen gebruiken. We kwamen erachter dat we users, ratings en notities nodig hebben voor de api. Deze moeten ook allemaal aan elkaar gekoppeld worden.

Hiervoor heb ik ook weer een nieuw UML diagram voor getekend, deze is hieronder ingevoegd:

![IMG_4605](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/4d2793ec-acbf-4bd7-a86c-b9f86679d7b0)

### POST-ROUTES

Omdat ik nog een vraag had over de toevoeging van de nieuwe tabbellen aan de API ben ik nog bij een docent langsgeweest om te kijken hoe het in elkaar zat. hier hebben we dan nog een ander soort UML diagram gemaakt waarvan de post-routes ook echt worden gebruikt. 
Hieronder heb ik daarvan een image ingevoegd:

![IMG_4563 (1)](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/37a5616f-6cb0-4418-936b-1c3b2b0907be)







## Ontwerpen

### Schetsen 

Ook ben ik alvast begonnen met nieuwe schetsen te maken. Dit was erg lastig omdat het een groot systeem is dat ook responsive moet zijn. De kans op design flaws is ook heel groot aangezien er veel mensen in de lijst moeten zitten die allemaal een rating willen achterlaten.

Hieronder heb ik een paar basic schetsen ingevoegd:

![IMG_4601](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/6ea69fe3-3244-494f-9b85-96edbbfd3da0)
![IMG_4602](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/f2f7221c-6a09-472b-844c-c8a061fc3772)
![IMG_4603](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/9c7aad4a-5a3d-4994-9deb-b2ec3a4a4abb)



### HTML Breakdown schets

Toen ik over het design uit was heb ik nog een kleine breakdownschets gemaakt met de HTML die ik nodig heb, deze heb ik hieronder ingevoegd:

![IMG_4604](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/f747bb2e-e4b9-49fd-be3d-91773075a83f)



### Ontwerp in Figma

Ten slotte ben ik ook nog in Figma bezig geweest om het beter in beeld te krijgen. Ik heb hier 3 verschillende states ontworpen waarin het systeem zich bevind. Hieronder heb ik een link ingevoegd:

https://www.figma.com/file/bWmYaP2CBNsAimIO2CI9q9/Untitled?type=design&node-id=0%3A1&mode=design&t=CTNPoTmodIOe39PH-1


## Bouwen

In deze week ben ik ook begonnen met het bouwen van dit systeem. Het lastige hier was het bouwen van de sterretjes. Deze moeten goed toegankelijk zijn en werken met de database. In de code hieronder heb ik gebruik gemaakt van een partial zodat ik niet elke keer het form moet herschrijven. Ook maak ik hier gebruik van type zodat elke ster rating zijn eigen waarde heeft.


```
<ul>
        <li><%- include('./partials/rating', {type: 'Keuken'}) %><p>Keuken</p></li>
        <li><%- include('./partials/rating', {type: 'Tuin'}) %><p>Tuin</p></li>
        <li><%- include('./partials/rating', {type: 'Ligging'}) %><p>Ligging</p></li>
        <li><%- include('./partials/rating', {type: 'Badkamer'}) %><p>Badkamer</p></li>
        <li><%- include('./partials/rating', {type: 'Prijs'}) %><p>Prijs</p></li>
        <li><%- include('./partials/rating', {type: 'Oppervlakte'}) %><p>Oppervlakte</p></li>
        <li><button type="submit"><p>+ Voeg critirea toe</button></p></li>
    </ul>
```






# 25-30 Maart

## Analyseren

### Can I use?

Vandaag kregen we de opdracht om in kaart te brengen welke attributen binnen HTML en CSS niet gebruikt kunnen worden in alle browsers. Soms kan het voorkomen dat een attribuut pas kort bestaat dus niet werkt op oude apparaten. En daarbij de vraag wat je er tegen kan doen.

Ik heb 5 verschillende attributen uitgekozen dit zijn: 

* Resize

In mijn code heb ik dit gebruikt om een textarea te stylen. Als ik dit niet gebruik kunnen de gebruikers zelf kiezen hoe groot hun textarea is en kan de site daarmee kapot gaan. Dit attribuut werkt al in vele browsers maar niet in Safari voor iOS. Ook oudere versies van Microsoft Edge hebben hier problemen mee. Zelf heb ik het nog in safari geprobeerd maar ik kon het textarea veld niet aanpassen.


Hieronder heb ik mijn code en een foto neergezet:

[Resize Code](https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/blob/193b54b5340ff9ea536906c87630ebf80338a5b6/public/style.css#L106-L111)


<img width="500" alt="Scherm­afbeelding 2024-03-25 om 13 50 45" src="https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/3a96ab71-fdd8-4717-9184-e6a504fbe547">

<img width="500" alt="Scherm­afbeelding 2024-03-25 om 13 57 45" src="https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/8da4074d-2e9c-4d5d-a439-4233affaa1dc">


* Gap

Het tweede wat ik had geprobeerd was het gebruik van gap. Dit omdat het nog een redelijk nieuwe functie is. Het is een handige functie zodat je bijna geen negatieve margins hoeft te gebruiken. Het kwam voor het eerst voor Safari uit in 2017 dus apparaten die op een oudere iOS versie draaien kunnen het niet zien. Ik heb dit niet kunnen testen omdat ik geen ouder apparaat heb.

Hieronder heb ik mijn code en een foto neergezet:

```
.header-container{
    padding-left: 1em;
    padding-right: 1em;
    width: 100%;
    display: flex;
    align-items: center;
    gap: 10px;
    justify-content: space-between;


}

```

<img width="500" alt="Scherm­afbeelding 2024-03-25 om 14 01 39" src="https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/assets/144007686/c5d64fd5-7126-4d71-9dea-b6f13f4b47f9">




* focus-visible

Ook kreeg ik nog een tip om naar focus-visible te kijken. Dit wordt gebruikt voor tabben op de website en een element kan hiermee een outline krijgen. Net zoals gap is het nog een redelijk nieuwe functie aangezien dit pas in 2021 uitkwam. Dus kunnen gebruikers van een oudere web versie het niet gebruiken en komt er waarschijnlijk een 'normale' focus voor in de plaats.

* style type

## Bouwen

Deze week heb ik ook gefocust op het gebruik van Progressive enhancement binnen mijn site. Ik heb dit op 2 verschillende manieren gedaan namelijk:

* Aparte pagina met overlay gebruiken i.p.v. dialog

* Ster rating met checked

Het eerste wat ik in mijn design heb gemaakt is een aparte pagina voor de rating en notities. Eerst was ik van plan een dialog of popover te gebruiken maar als javascript voor de gebruiker niet werkt of aanstaat dan werkt de site niet meer. Met een support attribuut kan je dit ombuigen.

https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/blob/f122693a48ef75e67d86048017582f39dbcef31d/views/lijst.ejs#L17

Het tweede is gebruik maken van de checked pseudo-class. In de CSS heb ik de code geschreven in een has attribuut. Het enige probleem is dat deze functie nog erg nieuw is en niet in oudere browsers werkt. Met checked is het alsnog mogelijk dat de gebruiker kan zien hoeveel sterren hij of zij heeft achtergelaten. 

[MDN :has](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)

https://github.com/DamianR2004/the-web-is-for-everyone-interactive-functionality/blob/f122693a48ef75e67d86048017582f39dbcef31d/public/style.css#L236-L259

## Analyseren
####  User Stories

Met dit werk heb ik op de laatste 2 van de user stories gewerkt. Dit waren:

As a User, I want to be able to create custom ratting points so that so I have a better control over qualities of the object that I value.

As a User, I want be able to create custom lists of houses that can then be shared with another user so that we can together and on asynchronous way veto or approve houses that we like.

De user stories heb ik 'opgelost' door rating points (met sterren) toe te voegen aan de pagina. Daarbij is het voor de gebruiker nog mogelijk om nog extra criteria-punten aan te maken. Zo kan de gebruiker bijvoorbeeld een zwembad of openbaar vervoer in de buurt beoordelen. Het systeem voor het toevoegen van huizen aan een lijst had ik in de vorige sprint al gemaakt.



# Donderdag 4 April
## Testen

Op deze dag hebben we weer een springreview gehad van Funda. Hier hebben we ons werk weer laten zien en daarbij ook weer feedback gekregen. De feedback die ik heb gekregen is op 4 verschillende punten namelijk:

1. Let op de styling

Ik heb mijn pagina nog niet helemaal goed gestyled en gefocust op de huisstijl omdat ik daarvoor nog geen tijd had. Dus dit moet ik voor de volgende keer nog doen.

2. Kijk even naar de delete button.

Het tweede dat ik als feedback kreeg was het verplaatsen of dupliceren van de delete button. Als er nu op wordt geklikt dan wordt zowel de sterren rating als de notities verwijderd. Ik kan dit oplossen door een nieuwe knop toe te voegen of door de huidige op een andere plek neer te zetten. 

3. Gebruik andere avatars of namen

Momenteel gebruik ik nog voor elk persoon de zelfde avatar. Ik ben nog aan het wachten tot de database wordt aangevuld met users. Vanaf dan kan ik verschillende avatars en namen gaan gebruiken. 

4. Goed bezig! 

Ook kreeg ik positieve feedback over het gemaakte werk. Zo was het plan erg goed en was er al over nagedacht hoe het met de database gekoppeld moet worden. En hoe ik al progressive enhancement in mijn pagina heb verwerkt.


Ook heb ik alvast deze issues aangemaakt voor de volgende sprint:

https://github.com/DamianR2004/user-experience-enhanced-website/issues