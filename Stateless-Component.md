### Component

``` js
/* ./src/components/{Component}/{Component}.js */
import React from 'react';
import cx from 'classnames';

export const Component = (props) => {
  const { className, ...rest } = props;
  const sldsClasses = ['slds-component', className];
  return <div {...rest} className={cx(sldsClasses)} />;
};

Component.defaultProps = {
  className: null,
};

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

import { Component } from '../Component';

const getComponent = (props = {}) => shallow(<Component {...props} />);

describe('<Component />', () => {
  it('applies className and rest-properties', () => {
    const mounted = getComponent (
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
```
### Exports

``` js
/* ./src/index.js */

// Add another export line to the alphabetically sorted index file
export * from './components/Component';
```
