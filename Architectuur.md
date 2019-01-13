# Architectuur

We maken gebruik van Lumen op de backend en React in combinatie met Flux voor 
de frontend. Lumen lijkt erg op Laravel, maar is wat lichter. De meeste 
documentatie voor Laravel is dus ook van toepassing voor Lumen. Lumen is een 
MVC (Model-View-Controller) framework in PHP. Wij maken echter alleen gebruik 
van models en controllers, aangezien we de backend puur als REST API inzetten. 
Je zou kunnen zeggen dat React de Views vervangt. Dit doen we zodat alle server 
functies ook te benaderen zijn via een andere frontend, zoals een eventuele app 
in de toekomst.

## Lumen

Die architectuur die men gebruikt ligt redelijk vast en wij wijken hier ook 
niet vanaf. Een paar belangrijke dingen:

* In `routes/web.php` worden alle routes gedefinieerd. Dit wil zeggen: Hier 
  worden URLs aan controller functies gekoppeld.
* In `app/Models` staan alle backend models. Dit zijn eigenlijk classes die een 
  database tabel representeren.
* In `app/Http/Controllers` vind je alle controllers. Dit zijn classes met 
  methodes die via je browser benaderd kunnen worden.
* In `database/migrations` staan verschillende bestanden die gebruikt kunnen 
  worden om stapsgewijs de database tabellen aan te maken en/of aan te passen. 
  Verander de architectuur van de database dus nooit zelf via SQL, maar gebruik 
  deze migrations. Het is handig om de documentatie van Lumen en/of Laravel 
  hierover door te lezen.

## Frontend

Dit spreekt iets minder voor zich als je niet eerder met React en Flux hebt 
gewerkt. Er zijn hier een aantal rollen.

* `frontend/src/components/wrapper.jsx` is het 'hoofd' component. Hier worden 
  alle Route objecten aangemaakt. Dit is vergelijkbaar met routes op de 
  backend: URLS worden gekoppeld aan een bepaald React component. 
  **Belangrijk**: Als je een nieuwe route aanmaakt op de frontend, voor 
  bijvoorbeeld een nieuwe pagina, dan moet je zorgen dat dezelfde route in 
  `routes/web.php` wijst naar `view(index)`. Er staan al een hoop voorbeelden 
  hiervan in het bestand, dus dat moet voor zich spreken. Als je dit niet doet 
  kun je niet refreshen.
* De routes in `wrapper.jsx` verwijzen allemaal naar een component. Deze componenten kunnen een `Container` zijn, of een functioneel component, aangemaakt met `Container.createFunctional()`. De `Container` componenten bevinden zich in
`frontend/src/containerclasses`. Als er gebruik gemaakt wordt van `Container.createFunctional()`, dan zul je deze vinden in de route waarop die wordt toegepast, in `frontend/src/routes`. 
* Containers zijn te vergelijken met Controllers op de backend. Ze zijn een 
  soort communicatielijn tussen de gewone Components en de Stores.
* Stores zijn te vinden in `frontend/src/stores`. Stores regelen de 
  communicatie met de backend. Zo hebben we bijvoorbeeld een NewsStore die 
  nieuwsartikelen ophaalt en in zichzelf opslaat. Dezelfde store regelt ook het 
  bewerken en nieuw aanmaken van nieuwsartikelen. Er staat iets meer over 
  geschreven op de [[API en React|API-en-React]] pagina.
* De container classes maken gewone Components aan, gebruik makend van de 
  Stores. Meestal zijn dit components die een hele pagina representeren. Deze 
  zijn te vinden in `frontend/src/routes`. Dit is niet altijd zo, soms zijn het 
  eenvoudigere components. Die staan allemaal in `frontend/src/components`.