# 18-23 Maart

## Analyseren

Voor deze sprint ligt de focus op progressive enhancement. Dit betekent dat de gebruiker alsnog de gebiste functioneel kan gebruiken als er iets niet werkt. Dan moet je bijvoorbeeld denken aan javascript dat niet kan inladen of als een bepaald attribuut niet bestaat in die browser.

### Post routes

Voor de nieuwe sprint moesten we weer bedenken welke post-routes we willen gebruiken. We kwamen erachter dat we users, ratings en notities nodig hebben voor de api. Deze moeten ook allemaal aan elkaar gekoppeld worden.

Hiervoor heb ik ook weer een nieuw UML diagram voor getekend, deze is hieronder ingevoegd:


## Ontwerpen

### Schetsen 

Ook ben ik alvast begonnen met nieuwe schetsen te maken. Dit was erg lastig omdat het een groot systeem is dat ook responsive moet zijn. De kans op design flaws is ook heel groot aangezien er veel mensen in de lijst moeten zitten die allemaal een rating willen achterlaten.



### HTML Breakdown schets


### Ontwerp in Figma



### Schetsen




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