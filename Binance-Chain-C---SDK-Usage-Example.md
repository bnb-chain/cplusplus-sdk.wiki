# Binance Chain C++ SDK Usage Example
[Build Transaction](#Build-Transaction)

## Build Transaction
* Build a trade
```c++
auto output = order.add_outputs();
output->set_address(toKeyhash.data(), toKeyhash.size());
auto outputCoin = output->add_coins();
outputCoin->set_denom("BNB");
outputCoin->set_amount(1'001'000'000);
```
* Build a Signed Transaction
```c++
auto signer = Binance::Signer(order);
signer.chainId = "chain-bnb";
signer.accountNumber = 19;
signer.sequence = 23;
signer.memo = "test";
signer.source = 1;
signer.privateKey = parse_hex("95949f757db1f57ca94a5dff23314accbe7abee89597bf6a3c7382c84d7eb832");
auto result = signer.build();
```
* Sign a Transaction
```c++
auto signer = Signer(order);
    signer.chainId = "chain-bnb";
    signer.accountNumber = 12;
    signer.sequence = 35;
    signer.source = 1;

    signer.privateKey = parse_hex("90335b9d2153ad1a9799a3ccc070bd64b4164e9642ee1dd48053c33f9a3a05e9");

    auto signature = signer.sign();
```