# HoS Alpha Unlocking Guide

This guide is for users who have locked their NEAR tokens in the Alpha versions of the HoS contract. It kicks off the process to unlock and transfer their remaining NEAR in the old lock up contracts that have been deployed by `v.voteagora.near`

There are two approachs:

1. Using this tool: https://unlock.houseofstake.dev/
2. Using the CLI and this guide.

Below you will find instructions to perform this action as well as the ability to verify locked and pending balances.

## Retrieving the lockup contract

First you will have to retrieve your lockup contract from the `v.voteagora.near` : 

```bash
near contract call-function as-read-only v.voteagora.near get_lockup_account_id json-args '{"account_id": "$YOUR_ACCOUNT_ID.near" }' network-config mainnet now
```

This will return the accountId of your lockup contract ex. `a2cdab6ddf1554ab0981cc9c394e8dc5fc9aaf81.v.voteagora.near`

Now we can query this contract and see how much NEAR you have locked:

```bash
near contract call-function as-read-only $YOUR_LOCKUP_CONTRACT.near get_venear_locked_balance json-args '{}' network-config mainnet now
```

This will return the amount of locked NEAR in yoctoNEAR ex. `4729646748314548980869390` 

## Unlocking & Withdrawal

There are two paths forward here but both have the same general flow. You may either unlock and withdraw your total balance of locked NEAR, which you saw in the last step. Or you may only unlock a partial amount which must obviously be less than the amount retrieved above. 

For this particular case let’s will just assume you want to unlock and withdraw all of your locked NEAR; there will be an example command provided for partial withdrawal (but in the case specifies the full amount).

**Note: you must sign these next transactions as the owner of the lockup contract i.e. from the account that deployed the lockup through the veNEAR contract. These instructions assume you have these keys in your keychain when using near-cli-rs**

First we must begin the unlock step and receive a timestamp: 

```bash
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near begin_unlock_near json-args '{"amount": "4729646748314548980869390" }' prepaid-gas '100.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

You can now call this function to see the timestamp which the block will need to exceed in order to conclude unlocking step:

```bash
near contract call-function as-read-only $YOUR_LOCKUP_CONTRACT.near get_venear_unlock_timestamp json-args '{}' network-config mainnet now
```

Timestamp in nanoseconds ex. `1760068156487095880`. This value is calculated from the point in which you triggered this `begin_unlock_near`  transaction you must wait the 91.25 days after this point to trigger the next step. 

You can also verify your pending balance:

```bash
near contract call-function as-read-only $YOUR_LOCKUP_CONTRACT.near get_venear_pending_balance json-args '{}' network-config mainnet now
```

It should return the same value in which you passed into the `begin_unlock_near` function.

### Unstaking

You may have to unstake closer to the unlock period, e.g. 1 or 2 days before the unlock period ends. This allows you to transfer your total balance out of the lockup contract. Only perform this step before you call `end_unlock_near` if you have staked your tokens in addition to locking.

```bash
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near unstake_all json-args '{}' prepaid-gas '125.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

After this is successful you can withdraw from the underlying staking pool contract:

```bash
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near withdraw_all_from_staking_pool json-args '{}' prepaid-gas '175.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

Once this timestamp has elapsed on the network you can finally unlock: 

```bash
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near end_unlock_near json-args '{"amount": "4729646748314548980869390" }' prepaid-gas '100.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```

And lastly, once this transaction succeeds you may transfer your NEAR out of the contract:

```bash
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near transfer json-args '{"amount": "4729646748314548980869390", "receiver_id": "$YOUR_ACCOUNT.near" }' prepaid-gas '100.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet sign-with-keychain send
```


## Helpers

For a script implementation that allows users to select their method of signing, see [here](https://github.com/voteagora/agora-near/wiki/How-to:-Unlock-NEAR-in-veNEAR-Alpha-Contracts)