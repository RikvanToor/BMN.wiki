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