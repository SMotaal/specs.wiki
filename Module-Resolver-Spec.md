Save this file in [`make-importer/src/`](/Agoric/make-importer/tree/master/src/)`resolve.spec.js`

```js
import { makeRootedResolver } from '.';

export const testRootedResolve = async ({ test, thrownFrom }) => {
  const resolve = makeRootedResolver('file:///some/where/over');
  const referrer = 'file:///some/where/over/rainbow/place.js';
    
  const dotFoo = resolve('./foo', referrer);
  await test(() => dotFoo === 'file:///some/where/over/rainbow/foo');
 
  const dotDotRoot = resolve('../root.js', referrer);
  await test(() => dotDotRoot === 'file:///some/where/over/root.js');

  const superRootThrows = thrownFrom(() => resolve('./foo/../../../superroot.js', referrer));
  await test(() => superRootThrows instanceof TypeError);

  const dotWithSlash = resolve('.', 'file:///some/where/over/');
  await test(() => dotWithSlash === 'file:///some/where/over/');

  const dotWithReferrer = resolve('.', referrer);
  await test(() => dotWithReferrer === 'file:///some/where/over/rainbow/');

  const explicitDirectory = resolve('./foo/', referrer);
  await test(() => explicitDirectory === 'file:///some/where/over/rainbow/foo/');

  const trailingDot = resolve('./foo/.', referrer);
  await test(() => trailingDot === 'file:///some/where/over/rainbow/foo/');

  const twoDots = resolve('..', `${referrer}/bar`);
  await test(() => twoDots === 'file:///some/where/over/rainbow/');

  const trailingTwoDots = resolve('./foo/..', referrer);
  await test(() => trailingTwoDots === 'file:///some/where/over/rainbow/');
};
```