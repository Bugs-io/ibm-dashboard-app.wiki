## Typing errors
#### The problem
We are using NextJS with TypeScript and `carbon-components-react` does not have typing!
To solve this, a helper dependency was installed: [@types/carbon-components-react](https://www.npmjs.com/package/@types/carbon-components-react) by [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped).
However, `carbon-components-react` is still constantly changing and components like `Theme`, `Flex Grid` and `Row` are yet to be implemented by DefinitelyTyped.
This causes non disruptive errors of TypeScript in the local dev environment, however, while doing a build this errors are indeed disruptive.

#### The **TEMPORAL** solution
We can make NextJS' build script ignore this errores by adding the following to `next.config.js`:
```js
typescript: {
    ignoreBuildErrors: true,
},
```

## "module not resolve" during Vercel Deploy and/or Next build logs
It turns out that when changing the casing on a file, GitHub decides to ignore this, however it is important to us since there is a lot of casing conventions on NextJS.
### Solution
Edit the git configuration by running this command:
```bash
git config core.ignorecase false
```