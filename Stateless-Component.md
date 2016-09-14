### Component

``` js
/* ./src/components/{Component}/{Component}.js */
import React from 'react';

import { prefixClasses } from '../../utils';

export const Component = (props, { cssPrefix }) => {
  const { className, ...rest } = props;
  const prefix = (classes, passThrough) => prefixClasses(cssPrefix, classes, passThrough);

  const sldsClasses = [];

  return (<div {...rest} className={prefix(sldsClasses, className)} />);
};

Component.contextTypes = { cssPrefix: React.PropTypes.string };

Component.propTypes = {
  /**
   * class name
   */
  className: React.PropTypes.string,
};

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
