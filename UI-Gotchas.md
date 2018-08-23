### Navigatie
De navigatie in de applicatie gaat via React Router. Hierbij moeten pagina's als losse React elementen worden gedefinieerd. Deze kunnen verzameld worden in de 'routes' folder in de 'frontend' folder. De routing gebeurt in de `App` class. Voor elke pagina is een losse `Route` gedeclareerd met daarbij het bijbehorende React component. De overkoepelende `BrowserRouter` reageert automatisch op de URL en geeft de juiste pagina weer. Om de pagina een menu item te geven moet deze worden toegevoegd in de `Navigation` class. 

Belangrijk is dat er per route in de frontend ook een backend route wordt gemaakt in 'routes/web.php', die verwijst naar de reguliere pagina met de React JS bundle (op dit moment `view('index')`).

### Alias routes
In de frontend moet je vaak componenten en andere dingen importen. In plaats van het moeten bijhouden waar je in het bestandssysteem zit, kun je de aliassen gebruiken die in `webpack.config.common.js` zijn gedefinieerd onder de `resolve` key. Op dit moment zijn ze allemaal geprefixt met '@' zodat je kunt zien dat dit geen echte bestandspaden zijn.

### React PropTypes
Als je nieuwe React elementen maakt is het handig om 'PropTypes' op de class te definieren. Deze geeft aan wat er verwacht wordt van de props die aan het element worden meegegeven, wat bij debuggen best chill kan zijn. Bijvoorbeeld 
```jsx
import React, { PureComponent } from "react";
import PropTypes from 'prop-types';

class ConditionalComponent extends PureComponent {
  constructor(props) {
    super(props);
  }
  render() {
      if(this.props.condition){
          return this.props.children;
      }
      return null;
  }
}
ConditionalComponent.propTypes = {
    condition: PropTypes.bool.isRequired,
    children: PropTypes.element
};
```
Bij de productie build van de UI wordt dit er allemaal uitgegooid, dus er is geen performance impact voor productie.