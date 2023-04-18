## Landing Pages
When building landing pages, such as Login and Sign Up, first use the component `LandingLayout`.

For example, to create a Login page:
- Create the file `login.tsx` in the `pages` directory.
- Then make sure to build the sign up page around the LandingLayout component:
```tsx
//Any imports
import LandigLayout from "@/components/LandingLayout";

const Login = () => {
  return (
    <LandigLayout>
      {/*Children nodes*/}
    </LandigLayout>
  );
};

export default Login;
```

<br>

## Links
**Use our own `CarbonLink` from the `components` folder!!!**

### Explanation

Links are tricky... Ideally, any link to an external site or to another page whithin our app needs to be called using the `Link` component from `next/link`.

However, in order to nailed the style for links according to Carbon Design we need to use its own `Link` component.

We could make some sort of mix of both, like this (**this is wrong!**):
```jsx
import Link from "next/link";
import {Link as CarbonLink} from "carbon-components-react";

const MyComponent = () => {
  <Link href="#" style={{ all: "revert", textDecorationLine: "none" }}>
    <CarbonLink>
      This is text for a link
    </CarbonLink>
  </Link>
}
export default MyComponent;
```

In that snippet we are using the `Link` from `next/js` for functionality, but avoiding all of its styles. Meanwhile, `CarbonLink` (in reality `Link` from `carbon-components-react`) is used only for looks.

This approach works in runtime, but it messes up the hydration between SSR and CSR of NextJS, because the stack is conflicting. Essentially, Carbon Design's `Link` is in reality an anchor tag (`<a>`). And this is conflicting with NextJS, causing a [react hydration error](https://nextjs.org/docs/messages/react-hydration-error).

Therefore I've created our own clone of the Carbon Design's `Link` but using NextJS' one.


## When Vercel Deploy/Next build logs "Module not resolve"
It turns out that when changing the casing on a file, GitHub decides to ignore this, however it is important to us since there is a lot of casing conventions on NextJS.
### Solution:
Edit the git configuration by running this command:
```bash
git config core.ignorecase false
```