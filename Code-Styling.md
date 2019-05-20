The formatting of the code is automatically done with Prettier and Husky on commit, automatically.

So there is no problem standardizing style.

Note that if new formatting rule is added, this will not automatically format the code because Husky is a commit hook, it will only format on commit. 

To format all the code, you can `npm run lint`, this will fix all the format problem according to Prettier and Eslint if possible.


