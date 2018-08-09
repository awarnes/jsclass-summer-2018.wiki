Tonight we worked on testing our application with unit tests with Jest, Enzyme, and the MaterialUI test-utils. We looked at coverage reports and different rendering and simulation tests.

Checkout the testing information at the following links as well as the create-react-app documentation [here](https://github.com/awarnes/SummerClass/tree/SetupTesting/pointing-poker#running-tests):
[jest](https://jestjs.io/)
Jest is our test runner and gives us our basic structure (describe, it) and assertions (expect). It also helps us with setup and tear down for our tests with convenience methods like beforeEach, beforeAll, afterEach, and afterAll, as well as much more.
[jest mock functions](https://jestjs.io/docs/en/mock-functions)
In order to play with functions we can mock them with `jest.fn()`. This does nothing by itself, but allows us to pretend that it's a normal function that can be called and can return different data.
[enzyme](http://airbnb.io/enzyme/)
Enzyme is what we use to render our components in our tests. We use `shallow()` to render a specific component without the rest of the application structure, and `mount()` to render the entire application (or deeper trees of components). This library also allows us to find elements and components in the structure and interact with them during testing.
[jest-enzyme plugin](https://github.com/FormidableLabs/enzyme-matchers/tree/master/packages/jest-enzyme)
This plugin helps to bridge the gap between jest and enzyme and comes with several convenience methods. This is an _optional_ plugin.
[MaterialUI testing](https://material-ui.com/guides/testing/)
Material UI is notoriously difficult to test using normal means. Luckily they have come up with some of their own utilities that come with `@material-ui/core/test-utils`. The ones that we would use are `createShallow` and `createMount`. These convenience methods create wrappers around the enzyme `shallow` and `mount` methods in order to interact with MaterialUI components in a better way.