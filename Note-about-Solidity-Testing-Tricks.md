# Test Solidity Code without launching testRPC explicitly!

## details: https://www.npmjs.com/package/solidity-coverage

## https://github.com/sc-forks/solidity-coverage/blob/master/docs/faq.md#continuous-integration-installing-metacoin-on-travisci-with-coveralls

1. In `truffle.js`, add network settings:

```
// config for solidity-coverage
    coverage: {
      host: 'localhost',
      network_id: '*',
      port: 7545, // <-- If you change this, also set the port option in .solcover.js.
      gas: 0xfffffffffff, // <-- Use this high gas value
      gasPrice: 0x01, // <-- Use this low gas price
    },
```

2. create hidden file in root directory called: `.solcover.js`
```
module.exports = {
  // use the local version of truffle
  testCommand: '../node_modules/.bin/truffle test --network coverage',
  // start blockchain on the same port specified in truffle.js
  // use the default delicious Ganache mnemonic
  testrpcOptions: '-p 7545 -m "candy maple cake sugar pudding cream honey rich smooth crumble sweet treat"'
};
```

3. Add scripts in `package.json`
```
  "scripts": {
    "install": "truffle install",
    "compile": "truffle compile",
    "coverage": "solidity-coverage",
    "deploy-rinkeby": "truffle migrate --network rinkeby",
    "deploy-mainnet": "truffle migrate --network mainnet",
    "test": "npm run lint ./ && truffle test",
    "fix": "eslint --fix",
    "lint": "eslint"
  },
```

and package dependency of `solidity-coverage`:
```
"devDependencies": {
    "eslint": "4.15.0",
    "eslint-config-airbnb-base": "12.1.0",
    "eslint-plugin-import": "2.8.0",
    "solidity-coverage": "^0.4.15"
  }
```
As such, without launching testRPC explicitly, simply use `truffle test` to launch the test network and finish the testing. 

```
Using network 'test'.

  81 passing (22s)
  5 pending
```
