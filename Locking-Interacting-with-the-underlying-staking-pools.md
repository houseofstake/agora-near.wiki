# What is staking with? 

# Why would you stake? 

# Prerequisites

1. NEAR AccountID with keys you own
2. Native NEAR account balance to cover gas costs / deposits. 
3. Installed [near-cli-rs](https://docs.near.org/tools/near-cli)
4. Find the accountID of the pool contract you'd like to use ex. `pool-name.poolv1.near`

## Getting started w/ near-cli-rs

Please follow the instructions [here](https://docs.near.org/tools/near-cli#installation) to find installation path that is suitable for your environment.

Then, ensure you have an account imported: 

```
near account import-account using-web-wallet network-config mainnet
```

Or create a new account that you can fund:

```
near account create-account sponsor-by-faucet-service $ACCOUNT_ID autogenerate-new-keypair save-to-keychain network-config mainnet create
```

## Registering your account with VeNEAR

Determine the storage deposit cost to register your AccountID with VeNEAR:

```near contract call-function as-read-only venear.dao storage_balance_bounds json-args {} network-config mainnet now```

This is denominated in yoctoNEAR. 
```
{
  "max": "100000000000000000000000",
  "min": "100000000000000000000000"
}
```

The value above will be used in the next step to determine the deposit amount.

Create the storage deposit to register:

```
near contract call-function as-transaction venear.dao storage_deposit json-args '{}' prepaid-gas '10.0 Tgas' attached-deposit '100000000000000000000000 yoctoNEAR' sign-as $YOUR_ACCOUNT_ID network-config mainnet sign-with-keychain send
```

Once this succeeds you are ready to move onto the next step to create a lockup. 


## Creating a lockup

Now you should be ready to deploy a lockup contract that determines your voting power through veNEAR. First, check how much is NEAR is needed to deposit into the lockup contract:

```
near contract call-function as-read-only venear.dao get_lockup_deployment_cost json-args {} network-config mainnet now
```

```
2000000000000000000000000
```

This amount is denominated in yoctonear. This value represents how much NEAR to deposit:

```
near contract call-function as-transaction venear.dao deploy_lockup json-args '{}' prepaid-gas '100.0 Tgas' attached-deposit '2000000000000000000000000 yoctoNEAR' sign-as $YOUR_ACCOUNT_ID network-config mainnet sign-with-keychain send
```

It will return your Lockup account ID but in case you missed it, you can run: 

```
near contract call-function as-read-only venear.dao get_lockup_account_id json-args '{"account_id": "YOUR_ACCOUNT.near"}' network-config mainnet now
```

With this step completed you now should have your lockup contract account ID and be registered with the veNEAR token contract. This lockup contract you will be interacting with directly to setup the underlying staking pool and lock your native NEAR tokens.

## Selecting / using your staking pool

Things you will need:
1. Staking pool account ID
2. Your lockup contract that was set up above
3. Your NEAR account that created the deposit and registered for storage.

Before you deposit and stake funds into the lockup contract first run:

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near select_staking_pool json-args '{"select_staking_pool_account_id": "staking_pool-example.near"}' prepaid-gas '75.0 Tgas' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

Now when you call `deposit_and_stake` on the following step, your lockup contract will stake those funds on your behalf. 

```
near contract call-function as-transaction lockup-example.near deposit_and_stake json-args '{"amount": "1000000000000000000000000000" }' prepaid-gas '125.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```
