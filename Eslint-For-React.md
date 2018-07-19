Previously we've looked at using ESLint with javascript. In order to make it work well with React and the new forms that are presented, we'll need to use a different `.eslintrc` file.

First, we'll switch to use a JSON file for our configuration, and fill it with the following, which can also be found [here](https://github.com/awarnes/SummerClass/blob/master/redux-todo/.eslintrc.json):
```
{
    "plugins": [
        "react"
    ],
    "parserOptions": {
        "ecmaVersion": 6,
        "sourceType": "module",
        "ecmaFeatures": {
            "jsx": true
        }
    },
    "env": {
        "es6": true,
        "browser": true,
        "node": true,
        "jest": true
    },   
    "extends": [
        "eslint:recommended", 
        "plugin:react/recommended",
        "standard"
    ],    
    "rules": {
    }
}
```

Next, we'll need to make sure that we have all the correct plugins for ESLint to use. The following is an excerpt from a `package.json` file with the correct devDependencies (a full example can also be found [here](https://github.com/awarnes/SummerClass/blob/master/redux-todo/package.json)):
```
 "devDependencies": {
    "eslint": "^5.1.0",
    "eslint-config-standard": "^11.0.0",
    "eslint-plugin-import": "^2.13.0",
    "eslint-plugin-node": "^6.0.1",
    "eslint-plugin-promise": "^3.8.0",
    "eslint-plugin-standard": "^3.1.0",
    "eslint-plugin-react": "^7.10.0"
  }
```

Once we have the correct devDependencies for ESLint, we just need to make sure our node modules are properly up to date, which we can do by running the `npm i` command (fully `npm install`) from our root directory.