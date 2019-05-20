The formatting of the code is automatically done with Prettier [pretty quick](https://prettier.io/docs/en/precommit.html#option-2-pretty-quick-https-githubcom-azz-pretty-quick) pre-commit hook.

you can read hohttps://github.com/azz/pretty-quick

So there is no problem standardizing style.

Note that if new formatting rule is added, this will not automatically format the code because it is a pre-commit hook.

To format all the code, you can `npm run lint`, this will fix all the format problem according to Prettier and Eslint if possible.

The current rule of Prettier is
```
"eslintIntegration": true,
"singleQuote": true,
"jsxSingleQuote": true,
"trailingComma": "es5",
"semi": false,
"jsxBracketSameLine": true,
"useTabs": true
```

The current rule of Eslint is same with the create react app. 

Prettier rule has higher priority than Eslint, this is done using [Prettier linter integration](https://prettier.io/docs/en/integrating-with-linters.html#recommended-configuration.).