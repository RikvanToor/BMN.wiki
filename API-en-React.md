# Interactie
De interactie van React met de API verloopt als volgt
1. Een actie object wordt verstuurd via de `AppDispatcher` singleton class. 
2. Twee mogelijkheden:
  *  1. Een `Store` reageert op de actie door een request te sturen via de `ApiService` singleton class. `ApiService` bevat methodes als `sendRequest` en `sendCrudRequest` die connectie maken met de API. Deze methodes geven een [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) terug.
     2. Als de request succesvol was, dan resolvet de `Promise` met de JSON geparste waarde van de response.
     3. Deze data wordt weer gebruikt om een nieuwe actie te versturen die de `Store` update met deze data.
  *  1. De actie is gewrapt met een van de speciale ApiActions helpers in `frontend/src/actions/ApiActions.js`. De `AppDispatcher` vangt de actie en stuurt de API call.
     2. De response wordt geaccepteerd en de actie wordt doorgestuurd naar de Stores.
     3. Een Store vangt de actie en wijzigt zijn eigen data.
3. Een speciale [Flux](https://facebook.github.io/flux/docs/overview.html#content) container ziet dat de `Store` is veranderd en wijzigt zijn state.
4. Het React element dat onder de container hangt wordt geupdate.

### `Container` object
Het Flux `Container` object kan worden gedefinieerd als (voorbeeld is Login hier)
```jsx
class LoginContainer extends Component {
    static getStores() { 
        return [UserStore]; 
    } 
    static calculateState(prevState) { 
        return {
            isLoggedIn: UserStore.user.isLoggedIn
        }; 
    }
    render() {
        return (
            <LoginPage isLoggedIn={this.state.isLoggedIn} />
        );
    }
}
```
waarbij de methods `getStores()` en `calculateState` verplicht zijn. Dit gebeurt per onderdeel van de UI die een specifieke informatievraag heeft.

Alternatief is
```jsx
Container.createFunctional(
    (state)=>(<LoginPage isLoggedIn={state.isLoggedIn}/>), //View function
    
    ()=>[UserStore], //Required stores
    
    (prevState)=>{ //Determine the state needed
        return {isLoggedIn: isLoggedIn: UserStore.user.isLoggedIn};
    }
);
```
waarbij geen losse class expliciet gemaakt hoeft te worden, maar in plaats daarvan pure functions gegeven moeten worden.

# Immutables
Voor React is het gunstig om [Immutable-js](https://facebook.github.io/immutable-js/) objecten te gebruiken. Deze zorgen ervoor dat je React component als `PureComponent` kunt definiëren, wat weer beter is voor performance. Bij voorkeur gebruiken we Immutables in de `Stores`. 

# Mogelijkheden
* We zouden de `ReduceStore` van Flux kunnen gebruiken, wat nog meer functioneel achtig is dan de huidge `Store` voor bijvoorbeeld de `UserStore`.
* Het is misschien handig om ook models aan de client kant te hebben die (ongeveer) parallel lopen met die op de server. Maakt de conversie naar UI models wat gestructureerder.