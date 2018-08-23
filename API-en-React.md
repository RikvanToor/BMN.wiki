# Interactie
De interactie van React met de API verloopt als volgt
1. Een actie object wordt verstuurd via de `AppDispatcher` singleton class. 
2. Een `Store` reageert op de actie door een request te sturen via de `ApiService` singleton class. Deze bevat methodes als `sendRequest` en `sendCrudRequest` die connectie maken met de API. Deze methodes geven een [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) terug.
3. Als de request succesvol was, dan resolvet de `Promise` met de JSON geparste waarde van de response.
4. Deze data wordt weer gebruikt om een nieuwe actie te versturen die de `Store` update met deze data.
5. Een special [Flux](https://facebook.github.io/flux/docs/overview.html#content) container ziet dat de `Store` is veranderd en wijzigt zijn state.
6. Het React element dat onder de conainer hangt wordt geupdate.