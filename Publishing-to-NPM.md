This is a **scoped** package => it is prefixed with ```@source360/``` (which is the name of my npm org) in the package.json

Scoped packages are private by default. To publish private modules, you need to be a paid private modules user.
However, public scoped modules are free and don’t require a paid subscription. To publish a public scoped module, set the access option when publishing it. This option will remain set for all subsequent publishes.

```npm publish --access=public```

_**Pro tip!** When creating a scoped module, it’s a good idea to check your package.json before publishing just to make sure that the name of your package is “@username/project-name” — otherwise it won’t be scoped and if it’s meant to be private, it will end up being public by accident._

info from: https://codeburst.io/how-to-create-and-publish-your-first-node-js-module-444e7585b738