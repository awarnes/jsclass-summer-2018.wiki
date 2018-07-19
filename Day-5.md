Today we spent the day working on the [Bistromathics](https://github.com/awarnes/SummerClass/tree/master/bistromathics) project. The goal was to start from scratch with a [simple problem](https://github.com/awarnes/jsclass-summer-2018/blob/master/warmups/bistromathics.md) and build a React app around that problem.

We started by using the command `npx create-react-app bistromathics`, then [setting up ESLint for React](https://github.com/awarnes/jsclass-summer-2018/wiki/Eslint-For-React). Once we had everything setup we started by building the business logic of our app in `src/receipts.js`, and then moved onto building out a simple wireframe in `src/App.js`.

Once we had our app working on a simple level (our first iteration), we added [material-ui](https://material-ui.com/) to spruce it up a bit.

Here is an article on [Binding This in React](https://medium.freecodecamp.org/react-binding-patterns-5-approaches-for-handling-this-92c651b5af56). In this simple example we used the binding in constructor method (number 4), however in the future we may want to look into using number 5 as it is simple and elegant.