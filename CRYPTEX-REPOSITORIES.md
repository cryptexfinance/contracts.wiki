### 1. TCAP v1
- [Github Link](https://github.com/cryptexfinance/contracts)
- Most of the code in this project is legacy code as most the contracts are not used anymore.
- However, The repository also contains governance contracts that are still in use, they are:
   - [GovernanceBeta](https://github.com/cryptexfinance/contracts/blob/master/contracts/governance/GovernorBeta.sol): This is the contract that the DAO uses to create proposals, votes on them and executes them. Here are the [deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/mainnet/GovernorBeta.json).
   - [Timelock](https://github.com/cryptexfinance/contracts/blob/master/contracts/governance/Timelock.sol): This contract ensures that proposals are executed with a delay. It is also used as a treasury for holding CTX. Here are the [deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/mainnet/Timelock.json). 
   - [Ctx](https://github.com/cryptexfinance/contracts/blob/master/contracts/governance/Ctx.sol): This is the governace token of Cryptex Finance. Here are the [deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/mainnet/Ctx.json). 
   - [ArbitrumTreasury](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/ArbitrumTreasury.sol): This holds the DAO's funds on abitrum like fees charged by cryptex's products. [Here are the deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/arbitrum/ArbitrumTreasury.json). 
- The repository has code for controling an Arbitrum Bridge from ethereum Mainnet:
   - [L1MessageRelayer](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/L1MessageRelayer.sol): This is the mainnet contract that sends the ethereum mainnet message to Arbitrum's Inbox contract, so that it can be relayed to arbitrum mainnet. Here are the [deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/mainnet/L1MessageRelayer.json).
   - [L2MessageExecutor](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/L2MessageExecutor.sol): This is a contract on arbitrum mainnet that receives messages relayed by `L1MessageRelayer`. Please note that this is an implementation contract and its deployed as a proxy. 
   - [L2MessageExecutorProxy](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/L2MessageExecutorProxy.sol): This is proxy contract that has `L2MessageExecutor` as implementation. Here are the [deployment detais](https://github.com/cryptexfinance/contracts/blob/master/deployments/arbitrum/L2MessageExecutorProxy.json).
   - [L2AdminProxy](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/L2AdminProxy.sol): This is the admin contract that can change the implementation of `L2MessageExecutorProxy`. Here are the [deployment details](https://github.com/cryptexfinance/contracts/blob/master/deployments/arbitrum/L2AdminProxy.json).    
- There are also some generic CCIP bridge contracts that can be used to relay governance proposals across any layer 2 provided the network is supported by CCIP.
   - [GovernanceCCIPRelay](https://github.com/cryptexfinance/contracts/blob/master/contracts/ccip/GovernanceCCIPRelay.sol): This contract relays messages from ethereum mainnet to teh destination chain. It's not deployed yet. 
   - [GovernanceCCIPReceiver](https://github.com/cryptexfinance/contracts/blob/master/contracts/ccip/GovernanceCCIPReceiver.sol): This contract receives messages relayed by `GovernanceCCIPRelay` on the destination chain and then executes the message.
  
 **Note for creating a DAO proposal**
  - For creating propoals, look at the [scripts](https://github.com/cryptexfinance/contracts/tree/master/scripts) for generating proposal parameters.
  - eg. This [script](https://github.com/cryptexfinance/contracts/blob/master/scripts/CIP-37.ts) transfers 120k CTX from the treasury to the core team's multisig wallet.
  - Write a foundry test [over here](https://github.com/cryptexfinance/contracts/blob/master/test/proposals/TestProposal.t.sol) with the generated 
  - Once the parameters are generated, a crypt keeper needs to create the proposal. Only keepers with 100k CTX delegated can make proposals.
  - Give the proposal parameters to one of the keepers. Here's an example of instructions given to crypt keeper to create the proposal:
     ```markdown
    Proposal to send 125k CTX to the subDAO
    Instructions:
    
    - Visit https://eth.blockscout.com/address/0x874C5D592AfC6803c3DD60d6442357879F196d5b?tab=write_contract
    
    - Under the propose dropdown enter the following details:
    
        targets (address[]):    0x321C2fE4446C7c963dc41Dd58879AF648838f98D
    
        values (uint256[]):     0
    
        signatures (string[]):  transfer(address,uint256)
    
        calldatas (bytes[]): 0x00000000000000000000000041187c70eb8eeefdaed4ed0bff20005c53c3a7dd000000000000000000000000000000000000000000001a784379d99db4200000
    
        description (string)*:  CIP-36: Regulatory Advocacy & Public Affairs Strategy
    
    - Connect your wallet, click on simulate. If the simulation returns a number like 32, then the simulation is successful.
    
    - If the simulation looks good then execute the transaction by clicking the write button.
    ```
  - Once the proposal is created, it will appear in tally [over here](https://www.tally.xyz/gov/cryptex).
  - Once the proposal is passed, someone needs to queue it. Use tally to queue it.
  - After the queuing delay has passed, the proposal can be executed. Use tally to execute the proposal.

 **Note for creating cross-chain proposals on arbitrum**
 - The arbitrum bridge contracts were added to control [ArbitrumTreasury](https://github.com/cryptexfinance/contracts/blob/master/contracts/arbitrum/ArbitrumTreasury.sol).
 - The arbitrum parameters like `maxSubmissionCost`, `maxGas`, `gasPriceBid` can be calulated using a script like [this](https://github.com/cryptexfinance/contracts/blob/3e2266c02177b77694ea33f7267a8ebeeeb9282e/scripts/CIP-23.ts#L14-L93). Please note that this script is very old and some of the libraries used might be outdated.
 - Here's a [foundry test](https://github.com/cryptexfinance/contracts/blob/3e2266c02177b77694ea33f7267a8ebeeeb9282e/test/arbitrum/ArbitrumBridgeTest.t.sol#L130-L214) that shows how the proposal parameters are calculated and also how its corectness is verified.
 - Once the proposals are calculated, the steps for creating the proposal are the same as the ones stated before.
  
  **Note for creating cross-chain proposals using CCIP**
  - These contracts aren't deployed yet. However, use these [deployment scripts](https://github.com/cryptexfinance/contracts/pull/177) as inspiration to deploy the contracts. 
  - Here's a [test](https://github.com/cryptexfinance/contracts/blob/3e2266c02177b77694ea33f7267a8ebeeeb9282e/test/ccip/GovernanceCCIPIntegrationTest.t.sol#L244-L305) that shows how the contracts are meant to be used.


### 2. Perps API
  - [Github Link](https://github.com/cryptexfinance/perps-api)
  - This is an API built using chailink data streams.
  - This was built to act an offchain oracle for creating a perps market on pereenial finance.
  - This was specifically built for aggregating the price of [5 tokens](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/chainlink/data_streams.py#L31-L37), all [equally weighted](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/chainlink/data_streams.py#L49-L55).
  - The aggregated price is written to [database](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/api/tasks.py#L21).
  - There are several tasks that make sure the data is collected and summarized in the background using [celery](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/perps/celery.py#L24-L50).
  - There are several parameters that need to be configured, they can be found [here](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/.env.sample#L1-L8).
  - The aggregated data is [signed by a private key](https://github.com/cryptexfinance/perps-api/blob/062d2ec2c486ed35f76c4480afb47b902e575328/chainlink/data_streams.py#L169), so that perennials contracts can validate that the price is valid.
  - This is a centralized oracle solution. This was done because chainlink didn't have a way to aggregate their data stream feeds.
  - The project was deployed on heroku and the deployment details can be found in the [Procfile](https://github.com/cryptexfinance/perps-api/blob/main/Procfile).

  **Note for restarting the perps API**
  - The perps API was deployed on heroku under cryptex finances heroku account.
  - Get access to crytex finance's heroku account from matz.
  - Previously two porjects were deployed, one for staging and the other for production.
  - The settings have been kept as is. Just restarting the dynos should do the trick.
  - However, you'll need to attach a redis, sentry and a postgres databse. All of these are provided as add-ons by heroku.


### 3. Price Bot
 - [Github Link](https://github.com/cryptexfinance/perps-price-bot/tree/main)
 - The purpose of this bot is to make sure that the Perps API is up and running all the time.
 - It will send error notifications in discord if the API goes down for some reason.
 - The bot can be deployed on heroku.

### 4. Crypdex
 - [Github Link](https://github.com/cryptexfinance/crypdex)
 - This project is a fork of index coops contracts.
 - The details about the contracts can be found [here](https://github.com/cryptexfinance/crypdex?tab=readme-ov-file#smart-contracts).
 - The project has a lot of foundry tests written for our [understanding](https://github.com/cryptexfinance/crypdex/tree/main/test/unit).
 - The deployment scripsts can be found [here](https://github.com/cryptexfinance/crypdex/tree/main/test/unit).
 - all deployed contracts can be found [here](https://github.com/cryptexfinance/crypdex/tree/main/test/unit).
 - The project also has a contract that allows users to buy multiple tokens from a dex aggregator and issue an index token. The contract can be found [here](https://github.com/cryptexfinance/crypdex/blob/main/contracts/extensions/TokenExchangeSetIssuer.sol).

 **ARFII Index token**
 - The ARB index token is a basket of [6 tokens](https://github.com/cryptexfinance/crypdex/blob/9011390d80cd3d0fb47a9460bb8ec9ebb6adc1f2/scripts/arbitrum/createBasicSetToken.ts#L20-L25).
 - Deployment details can be found [here](https://github.com/cryptexfinance/crypdex/blob/main/deployments/arbitrum/ArFIIndexToken.json).
 - To rebalance the basket use the `AuctionRebalanceModuleV1` module. Deployment details can be found [here](https://github.com/cryptexfinance/crypdex/blob/main/deployments/arbitrum/AuctionRebalanceModuleV1.json). Use this [test](https://github.com/cryptexfinance/crypdex/blob/9011390d80cd3d0fb47a9460bb8ec9ebb6adc1f2/test/unit/TestAuctionRebalance.t.sol#L1241-L1319) as inspiration to understand the rebalancing process.

### 5. Governance staking
  - [Github Link](https://github.com/cryptexfinance/governance-staking).
  - This is an incentive program to incentivize ctx holders to delegate their ctx to crypt keeprs.
  - [DelegatorFactory](https://github.com/cryptexfinance/governance-staking/blob/main/src/DelegatorFactory.sol) is the main contract that allows users to stake their CTX and collect their rewards. it's also use to create delegates or crypt-keepers.
  - Each crypt keeprs has their instance of `Delegator` contract that stores ctx delegated to them.
  
  **Note for adding rewards to DelegatorFactory**
 - make sure that the `rewardsDuration` is set to the correct number of days before starting a new epoch.
 - if the `rewardsDuration` needs to be changed then call the [setDuration](https://github.com/cryptexfinance/governance-staking/blob/839cb0db84e078c240c9badc4bc33c9d8badbd2f/src/DelegatorFactory.sol#L181-L188) function. Its stored in unix epoch format. The function is owned by the [core teams multisig](https://etherscan.io/address/0xa70b638b70154edfcbb8dbbbd04900f328f32c35). Note: This function can only be called once the porgram for the current epoch has ended.
 - if `rewardsDuration` is set correctly, the transfer the ctx to the [DelegatorFactory](https://github.com/cryptexfinance/governance-staking/blob/main/deployments/mainnet/DelegatorFactory.json).
 - Once the ctx is transferred call [notifyRewardAmount](https://github.com/cryptexfinance/governance-staking/blob/839cb0db84e078c240c9badc4bc33c9d8badbd2f/src/DelegatorFactory.sol#L150) with teh CTX amount transferred earlier as the parameter. This funciton is owned by the core team multisig.


