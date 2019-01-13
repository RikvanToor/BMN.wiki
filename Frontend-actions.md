Actions zijn de manier om te communiceren met `Stores` en/of de API vanuit de UI. Actions definieer je in principe in een `<Naam>Actions.js` bestand in de `frontend/src/actions` directory. Hierin plaats je meestal de volgende onderdelen:

```js
export const <Naam>Actions = {
  <ACTIE_NAAM_CONSTANTE>: '<ACTIE_NAAM_CONSTANTE>',
  <etc...>
}
export function <actionCreator>(){
  return <action>;
}
```
De action creators hebben meestal beschrijvende namen, e.g. `getAllNews()`, `getSuggestions`, etc. In de action creator geef je een JS object terug met een key 'action' met de bijbehorenden `<Naam>Actions` constante. Deze wordt later gebruikt in de `Store`s om te bepalen wat er moet gebeuren met de actions.

### Gemakkelijk een API call maken
We hebben in `frontend/src/actions/ApiActions.js` een aantal helper functions die kunnen worden gebruikt om een API call te maken. Deze functies pas je toe op je originele action object. De functies voegen een paar speciale velden toe op je action object, zodat de API call eerst wordt gemaakt, waarna de actie naar de `Store`s wordt gestuurd. Voor implementatie, zie `frontend/src/services/dispatcherMiddleware/dispatchRemote.js`. 

Als voorbeeld nemen we de helper function `readAuth(action, endpoint)`. Deze accepteert als argumenten de originele actie en een endpoint voor de API. Alle endpoints worden verwacht relatief ten opzichte van `https://<bmn-website>/api/`. Deze actie wordt gestuurd als een read API call (`GET` methode) naar het gegeven endpoint, en stuurt daarbij authenticatie data mee. Nadat de call succesvol was, wordt de action gestuurd naar de `Store`s, met een speciaal veld `responseData` waarin de reponse van de API call is opgeslagen.

Het actions bestand voor dit voorbeeld ziet er als volgt uit. Zeg dat we `getSuggestions` aan het maken zijn:
```js
import * as ApiActions from '@Actions/ApiActions.js';
export const SuggestionsActions = {
  GET_SUGGESTIONS: 'GET_SUGGESTIONS' // Deze gebruiken we later in een Store.
};

//Het is wat overzichtelijker om ook de endpoints los te houden voor eventueel hergebruik
const Endpoints = {
  getSuggestions: 'songs/suggestions'
};

export function getSuggestions(){
//Wrap de actie in de functie readAuth
return ApiActions.readAuth({
    action: SuggestionsActions.GET_SUGGESTIONS,
    //Hier eventueel meer parameters, als nodig voor de API call
  }, Endpoints.getSuggestions //Endpoint waar we het naartoe sturen
);
}
```
Eventuele parameters die worden verwacht worden door de API call kunnen rechtstreeks in de action worden opgeslagen, deze worden ook (in gepaste vorm) meegestuurd. 


