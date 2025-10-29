> All of the functions described above can be preformed via the CLI. Note that as [gov.houseofstake.org](https://gov.houseofstake.org/) evolves more and more of this will be done via the UI, but if you want full control, want to stake with a pool that is not yet supported in the UI and are comfortable with the CLI, use the guide below.

# What is staking with a lockup contract?

In order to participate in governance you must lock your native NEAR with a lockup contract associated with veNEAR. The veNEAR token manages your voting power based on the amount you have locked. Because of this, you should not stake to pool's directly but through the process outlined below which will manage your funds on your behalf.

During deployment of the production House of Stake (HoS) contracts, the HoS Security Council whitelisted _**all**_ staking pools deployed with `poolv1.near` and are supported in the current `venear.dao` contract. Funds are locked in order to receive these rewards, as well as veNEAR. 

You should also go look at the official Production config for HoS stake here: [HoS Production Config](https://github.com/houseofstake/hos-ops/blob/main/PRODUCTION.md)

# Prerequisites

1. NEAR AccountID with keys you own
2. Native NEAR account balance to cover gas costs / deposits. 
3. Installed [near-cli-rs](https://docs.near.org/tools/near-cli)
4. Find the accountID of the pool contract you'd like to use ex. `pool-name.poolv1.near`

## Getting started with the `near-cli-rs`

Please follow the instructions [here](https://docs.near.org/tools/near-cli#installation) to find installation path that is suitable for your environment.

Then, ensure you have an account imported: 

```
near account import-account using-web-wallet network-config mainnet
```

Or create a new account that you can fund:

```
near account create-account sponsor-by-faucet-service $ACCOUNT_ID autogenerate-new-keypair save-to-keychain network-config mainnet create
```

## Registering your account with veNEAR

Determine the storage deposit cost to register your AccountID with the veNEAR contract:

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

You might be wondering why the architecture was designed with a non-upgradeable lockup. Security and sovereignty is very important to House of Stake and given that, the idea was to give you a lockup contract you own and control. No matter what happens to the core contracts, or to the security council, you will own the funds in the lockup.

Now you should be ready to deploy a lockup contract that determines your voting power through veNEAR. First, check how much is NEAR is needed to deposit into the lockup contract:

```
near contract call-function as-read-only venear.dao get_lockup_deployment_cost json-args {} network-config mainnet now
```

```
2000000000000000000000000
```

This amount is denominated in yoctonear. It represents how much NEAR to deposit:

```
near contract call-function as-transaction venear.dao deploy_lockup json-args '{}' prepaid-gas '100.0 Tgas' attached-deposit '2000000000000000000000000 yoctoNEAR' sign-as $YOUR_ACCOUNT_ID network-config mainnet sign-with-keychain send
```

It will return your Lockup account ID but in case you missed it, you can run: 

```
near contract call-function as-read-only venear.dao get_lockup_account_id json-args '{"account_id": "YOUR_ACCOUNT.near"}' network-config mainnet now
```

With this step completed you now should have your lockup contract Account ID and be registered with the veNEAR contract. This is the lockup contract you will be interacting with directly to setup the underlying staking pool and lock your native NEAR tokens.

## Selecting / using your staking pool

Things you will need:
1. Staking pool account ID
2. Your lockup contract that was set up above
3. Your NEAR account that created the deposit and registered for storage.
4. Additional balance in the lockup contract not counting the storage deposit.

*Note*: You must transfer NEAR that counts as an additional balance into the contract, this amount can be deposited and staked:
```
near tokens $YOUR_ACCOUNT_ID.near send-near $YOUR_LOCKUP_CONTRACT.near '1 NEAR' network-config mainnet sign-with-keychain send
```

Before you deposit and stake funds into the lockup contract first run:

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near select_staking_pool json-args '{"staking_pool_account_id": "pool-name.poolv1.near"}' prepaid-gas '75.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

Now when you call `deposit_and_stake` on the following step, your lockup contract will stake those funds on your behalf to the selected pool. 

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near deposit_and_stake json-args '{"amount": "1000000000000000000000000000" }' prepaid-gas '125.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

## Unstaking

After you've staked your funds through the lockup contract you will need to unstake through the lockup as well. To perform this action you must unstake all of your tokens. 

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near unstake_all json-args '{}' prepaid-gas '125.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

## Conclusion 

So now, you will have your:
* Lockup contract deployed and vesting veNEAR based on the amount of NEAR you locked
* Staked funds through that NEAR controlled by your lockup contract. 

Please visit [House of Stake Support TG](https://t.me/near_hos_support) if you have any questions or concerns.