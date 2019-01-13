Actions zijn de manier om te communiceren met `Stores` vanuit de UI. Actions definieer je in principe in een `<Naam>Actions.js` bestand in de `frontend/src/actions` directory. Hierin plaats je meestal de volgende onderdelen:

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

### API call extra
We hebben in `frontend/src/actions/ApiActions.js` een aantal helper functions die kunnen worden gebruikt om een API call te maken. Deze functies pas je toe op je originele action object. De functies voegen een paar speciale velden toe op je action object, zodat de API call eerst wordt gemaakt, waarna de actie naar de `Store`s wordt gestuurd. Voor implementatie, zie 
