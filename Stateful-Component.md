### Component

``` js
/* ./src/components/{Component}/{Component}.js */
import React from 'react';
import omit from 'lodash.omit';

import { prefixClasses } from '../../utils';

class Component extends React.Component {
  static contextTypes = { cssPrefix: React.PropTypes.string };
  static defaultProps = {}

  static propTypes = {
    /**
     * class name
     */
    className: React.PropTypes.string,
  };

  constructor(props, context) {
    super(props, context);
    this.state = {};
    this.prefix = (classes, passThrough) => prefixClasses(this.context.cssPrefix, classes, passThrough);
  }

  render() {
    const rest = omit(this.props, Object.keys(Component.propTypes));
    const sldsClasses = [];

    return (
      <div {...rest} className={this.prefix(sldsClasses, this.props.className)} />
    );
  }
}

export default Component;

```

### Tests

``` js
/*  ./src/components/{Component}/{Component}/___tests/{Component}.spec.js */
import React from 'react';
import { shallow } from 'enzyme';

import { Component } from '../';

jest.unmock('../Component');

describe('<Component />', () => {
  let mounted = null;

  const context = { cssPrefix: 'slds-' };
  const childContextTypes = { cssPrefix: React.PropTypes.string };
  const options = { context, childContextTypes };

  beforeEach(() => {
    mounted = shallow(<Component />, options);
  });

  it('applies className and rest-properties', () => {
    mounted.setProps({ className: 'foo', 'data-test': 'bar' });
    expect(mounted.find('.slds-component').hasClass('foo')).toBeTruthy();
    expect(mounted.find('.slds-component').prop('data-test')).toEqual('bar');
  });
});
```

### Component Index

``` js
/* ./src/components/{Component}/{Component}/index.js */

// If the component just exports a default component, use this syntax
export { default as Component } from './Component';
// Otherwise export the component directly
export { Component } from './Component';
```
### Exports

``` js
/* ./src/index.js */

// Add another export line to the alphabetically sorted index file
export * from './components/Component';
```
