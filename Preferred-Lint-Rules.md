This is my preferred lint setup/rules

# Initial Setup

```
$ yarn add eslint --dev
$ yarn run eslint --init
√ How would you like to use ESLint? · style
√ What type of modules does your project use? · esm
√ Which framework does your project use? · react
√ Does your project use TypeScript? · No / Yes
√ Where does your code run? · browser
√ How would you like to define a style for your project? · guide
√ Which style guide do you want to follow? · airbnb
√ What format do you want your config file to be in? · JavaScript
```

And at the time of writing, it automatically adds the following plugins:

+ eslint-plugin-jsx-a11y@6.4.1
+ eslint-plugin-import@2.25.2
+ eslint-plugin-react@7.26.1
+ eslint-plugin-react-hooks@4.2.0
+ @typescript-eslint/eslint-plugin@5.0.0
