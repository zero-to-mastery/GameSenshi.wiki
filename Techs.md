Here is a list of techs we use to build the project.

Frontend:

| Tech                                                                  |       Usage       |  Priority  | Difficulty |
| :-------------------------------------------------------------------- | :---------------: | :--------: | :--------: |
| [React](https://reactjs.org/)                                         |     Rendering     | ⭐️⭐️⭐️⭐️⭐️ | 🌟🌟🌟🌟🌟 |
| [Unstated](https://github.com/jamiebuilds/unstated)         | State Management  |  ⭐️⭐️⭐️⭐️  |   🌟🌟   |
| [BLK(reactstrap)](https://github.com/creativetimofficial/blk-design-system-react) |     Bootstrap     |  ⭐️⭐️⭐️⭐️  |    🌟🌟    |
|[React Final Form](https://github.com/final-form/react-final-form)|Form State Management|⭐️⭐️⭐️|🌟🌟🌟🌟🌟|
|[React Router](https://reacttraining.com/react-router/web/guides/quick-start)|Routing|⭐️⭐️⭐️|🌟🌟🌟|
| [CSS in JS](https://github.com/MicheleBertoli/css-in-js)                                           |     CSS     |   ⭐️⭐️⭐️   |   🌟🌟🌟   |
| [WorkBox](https://developers.google.com/web/tools/workbox/)           |  Service Worker   |   ⭐️⭐️⭐️   |  🌟🌟🌟  |
|[Yup](https://github.com/jquense/yup)|input validator|⭐️⭐️⭐️|🌟🌟|
| [LocalForage](https://github.com/localForage/localForage)             | IndexedDB Wrapper |    ⭐️    |     🌟     |


Backend:

| Tech                                                  |       Usage       |  Priority  | Difficulty |
| :---------------------------------------------------- | :---------------: | :--------: | :--------: |
| [Firebase](https://firebase.google.com/)              |      Backend      | ⭐️⭐️⭐️⭐️⭐️ |  🌟🌟🌟🌟  |
|[Apollo Server](https://www.apollographql.com/docs/apollo-server/)|API|⭐️⭐️⭐️|🌟🌟🌟🌟🌟|
| [Web Push](https://github.com/web-push-libs/web-push) | Push Notification |   ⭐️⭐️⭐️   |   🌟🌟🌟   |
| [CORS](https://github.com/expressjs/cors)             |       CORS        |    ⭐️⭐️    |     🌟     |
| [Request Promise](https://github.com/request/request-promise#readme)            |     HTTP call     |    ⭐️⭐️    |    🌟🌟    |
|[Yup](https://github.com/jquense/yup)|input validator|⭐️|🌟🌟|
| [Busboy](https://github.com/mscdex/busboy)            |    Form Parser    |    ⭐️    |    🌟🌟    |
| [UUID-v4](https://github.com/kelektiv/node-uuid)      |       UUID        |    ⭐️    |     🌟     |

⭐️⭐️⭐️⭐️⭐️: You need this to literally do anything.  
⭐️⭐️⭐️⭐️: Possible to contribute but extremely limited.  
⭐️⭐️⭐️ : Unable to work on certain modules but still possible to contribute significantly.  
⭐️⭐️: Highly recommend, but use native API if you don't want to use it.  
⭐️: You are free to use your favorite equivalent library.  

🌟🌟🌟🌟🌟: Ground up guidance is not possible, you must have basic in this.  
🌟🌟🌟🌟: Possible to introduce it to you, but you still need to feed yourself the documentation.  
🌟🌟🌟: Possible to explain with self-made documentation.  
🌟🌟: Can be easily explained.  
🌟: Cake.

We prioritize developing experience, so we choose techs that are easy to use and rich in resources if you have a better suggestion you are free to voice it out.

## React

It is extremely unlikely we shift to Vue or Angular, we will utilize React till the end.

We will not change existing class components of BLK (because it is too much work), but we encourage you to always use functional component if possible.

May use isomorphic rendering like Nextjs in future but seem like the bar is too high for most people to contribute.

## Unstated

The hype over redux is totally unreasonable, Unstated can be picked up in 5 minutes and basically can do most things you need in redux.

Not using the new Unstated-Next because hook cannot be used in the class component.

## React Router

React without React Router is not React.

## BLK (Bootstrap)

BLK currently is the best in the market now(as for 2019), this is not something that we should change easily, however, please let the team know if you found better, we can use it in other projects.

BLK use [reactstrap](https://reactstrap.github.io/) extensively.

## WorkBox

Seem like there is no alternative to WorkBox, so we gonna stick with this one.

Yes, this is a PWA project, no Swift, no Java, no Ionic, no Cordova, no Flutter, no React Native, only Web Tech.

## CSS

We shall fully utilize CSS in JS techs, most likely [Styled Component](https://github.com/styled-components/styled-components), [JSS](https://github.com/cssinjs/jss) or [Emotion](https://github.com/emotion-js/emotion). We encourage you to write all your CSS in JS. As for components library, you are free to use any resources you want, as long as it doesn't bloat the app and look nice.

## React Final Form

since this is an e-commerce platform, we probably going to deals with quite a number of form, in this case, we shall use react final form, this is so much better than dealing with the form state our self.

Why Final Form over Formik? This is because Final Form is more flexible, it handles validation individually and much smaller in size.

And yes, managing form is still [difficult](https://github.com/zero-to-mastery/GameSenshi/wiki/Form-State-Management) even with libraries.

## Yup

Yup is a validator, use it with react final form, a very neat library.

## Firebase

We decided to use Firebase as it greatly reduces the workload(this is very important for a small team, even big team can benefit from it), it is also a ground-up solution with nice SDK plus it comes with a free plan (which is very rare for backend service).

## Apollo Server

we are going to implement GraphQL endpoint, not much library to choose from.

=====================  
Other libraries are just standard libraries that we use, if you have better in mind, just let the team know.