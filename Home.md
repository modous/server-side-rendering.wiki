Welcome to the server-side-rendering wiki!

# Analyseren

Ik ben bij de OBA gebleven als opdrachtgever. En koos ik de USER STORY #20: Als OBA lid wil ik na het zoeken details van een boek kunnen bekijken, om te beoordelen of ik het boek wil lezen. 

Dit is het miro bord met alle user storys:

<img width="678" alt="image" src="https://user-images.githubusercontent.com/34092733/229354770-8dc59baf-c241-42e9-9e9c-501a5bb38849.png">


Ik heb in de DOD gekeken om te kijken wat ik allemaal af moest hebben om klaar te zijn.

Dit zijn de punten waar je dus op moet letten bij het maken van deze opdracht:

 - Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API
 - Je website is online gepubliceerd
 - Je hebt je proces bijgehouden in de Wiki
 - Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren
 - Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen
 - Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren



# Ontwerpen

Tijdens de briefing werd er door de opdrachtgever verteld dat Netflix had gewonnen met hun design, dus koos ik ervoor om een slider te maken van mijn boeken. Ook wil ik de boeken klikbaar maken om zo meer informatie te kunnen zien over het boek en wellicht activiteiten die er bij horen.

Ik ben toen begonnen met schetsen en dit is mijn design uiteindelijk geworden:

Dit is de homepagina met boeken waar je kan zoeken op boeken:

<img width="523" alt="image" src="https://user-images.githubusercontent.com/34092733/224320166-22252353-69e8-436e-ae8c-911a5d21dbbc.png">

Je gaat naar deze pagina wanneer er op een boek wordt geklikt:

<img width="485" alt="image" src="https://user-images.githubusercontent.com/34092733/224320250-7b2236a4-ed40-44a1-85b7-c0373fe709e8.png">


Ook wil ik activiteiten laten zien die horen bij het boek waar je op hebt geklikt, alleen moet ik nog even kijken waar ik die activiteiten ga laten zien.

# Bouwen

Ik heb geprobeerd een boekenoverzicht te maken met EJS wat wel is gelukt. Alleen is het mij niet gelukt om de data op een verwezen website te laten zien van 1 specifiek boek.

Dit is hoe mijn website er nu uit ziet:

<img width="1440" alt="image" src="https://user-images.githubusercontent.com/34092733/225765964-6b6a8d40-91ea-484b-851f-85d63830b032.png">

Hiermee laat ik 20 boeken uit de API zien:

<img width="424" alt="image" src="https://user-images.githubusercontent.com/34092733/225766779-f0dfa08a-d090-424f-9999-291f39bfff4f.png">

In de Href stop ik het isbn nummer van het boek om zo alleen info van die boek op te halen wanneer je doorklikt. 


Ik heb me code gerefactored en zo de url bovenaan de JS file gedefinieerd:

<img width="595" alt="image" src="https://user-images.githubusercontent.com/34092733/225767026-fa996074-22cc-49d3-951f-08e45f2f8a6e.png">

Hier laat ik data uit de api zien voor dat bepaalde boek dat ik heb aangeklikt:

<img width="709" alt="image" src="https://user-images.githubusercontent.com/34092733/229355339-a781c1bb-cee7-48ad-a89b-e82ecb9bc97a.png">

Dit is hoe de detailpagina er uit ziet:

<img width="1104" alt="image" src="https://user-images.githubusercontent.com/34092733/229355370-6605afa2-1657-4a58-95d5-415c657d5490.png">


# Integreren
Ik heb mijn website succesvol kunnen uploaden op Cyclic.

# Testen
Ik heb een met Lighthouse een test uitgevoerd op accesibility en performance. Dit is uit de test gekomen:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/34092733/229355522-f780e29c-774a-450c-aeef-11fbfc6f9b8e.png">


## performance
Dit zijn de statistieken die ik terug kreeg van de performance van mijn website:

<img width="558" alt="image" src="https://user-images.githubusercontent.com/34092733/229355615-cbc612a6-1273-4f99-9ed2-96ef5d4e3bee.png">


## accesibility
Dit is wat ik terug kreeg over de accesibility van mijn website:

<img width="560" alt="image" src="https://user-images.githubusercontent.com/34092733/229355681-e770444f-e5b2-44d0-9ee0-7b83ef744cd4.png">

