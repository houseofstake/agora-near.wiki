# Background

As reflected in the FAQ, liquid staking tokens can be transferred to the lockup contract in order to obtain voting power in House of Stake governance. While this is not recommended due to the fact you *cannot* transfer these tokens out, in the event you do proceed it is important to understand that you will only be able to receive NEAR after unstaking the tokens you've submitted. The following guide will show you how to withdraw your NEAR through the lockup contract. 

## Unstaking your LST in Lockup Contract

First retrieve your lockup contract: 

```
near contract call-function as-read-only venear.dao get_lockup_account_id json-args '{"account_id": "YOUR_ACCOUNT.near"}' network-config mainnet now
```

With this accountID you can now interact directly with the lockup contract and run the following commands to unstake:
```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near unstake_all json-args '{}' prepaid-gas '125.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet
```

This will burn the LST tokens in the lockup contract namely the one you have already selected (i.e. meta-pool.near). Depending on the pool selected you will have to wait a cooldown period that is set by the underlying staking pool and a pending balance will be set on the lockup contract. Once this period has expired you may withdraw your NEAR which is now associated with the lockup contract. 


For good measure, you can call this to refresh your balance prior to withdraw:

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near refresh_staking_pool_balance json-args '{}' prepaid-gas '75.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet
```

And finally withdraw your NEAR:

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near withdraw_all_from_staking_pool json-args '{}' prepaid-gas '175.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet
```

## I've sent multiple LSTs to the lockup contract how do I unstake all of them?

This functionality is supported but cumbersome. First if you called `select_staking_pool` you must withdraw all of your tokens associated with that pool prior to being able to burn and access the NEAR from other LSTs. Complete the steps above for one of your pools. Ensure that `withdraw_all_from_staking_pool` succeeds and then repeat the steps above but first unselect your current staking pool:

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near unselect_staking_pool json-args '{}' prepaid-gas '25.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet
```

Then select the other staking pool associated with one of the LST tokens deposited into the lockup contract: 

```
near contract call-function as-transaction $YOUR_LOCKUP_CONTRACT.near select_staking_pool json-args '{"staking_pool_account_id": "linear-protocol.near"}' prepaid-gas '75.0 Tgas' attached-deposit '1 yoctoNEAR' sign-as $YOUR_ACCOUNT.near network-config mainnet
```

And repeat the steps to unstake and withdraw steps above, minding that the cooldown period will be in effect for whatever the new underlying pool you have selected. 

