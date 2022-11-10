> Speakers: [Pavel Polacek](https://www.linkedin.com/in/polacekpavel/) & [Kaja Nguyen](https://www.linkedin.com/in/viet-cuong-nguyen/)


## Materials

* [Recording](https://drive.google.com/file/d/11AvDovJOV9B7lEXDfX93BvSrYkrq-_vp/view?usp=share_link)
* [Slides](https://drive.google.com/file/d/1Lz1eE_KZU0uFekHnIa0xP84DMI78FX1T/view?usp=share_link)

## Resources

* [Great intro into Solidity if you have 5 minutes of your time](https://www.youtube.com/watch?v=M576WGiDBdQ)
* [Ethereum foundation](https://www.youtube.com/c/EthereumFoundation)
* [Ethereum Engineering Group](https://www.youtube.com/c/EthereumEngineeringGroup)
* [Buildspace - learn by doing projects](https://buildspace.so/)
* [Pointer - learn by doing projects](https://www.pointer.gg/)

## Homework

Contract address - `0x54F45F0AB683AEb617e4803f3365fC998beA0D91`

Command line - [Foundry toolkit](https://github.com/foundry-rs/foundry)

Code - [Send transaction from TS/Javascript](https://www.npmjs.com/package/@ethereumjs/tx) and [Ether.js](https://github.com/ethers-io/ethers.js/)


1. Generate address with some funny prefix / suffix
2. Fund it on goerli testnet with goerli faucet
3. From that address send read only call to contract function `getSecretValue()` (you will need [Alchemy](https://www.alchemy.com/) account for that, or some other node)
4. From that address send successful transaction to address with parameter from previous function with interface
`checkIn(address inputValue)`
5. From that address try to send and fail / not process transaction (try to find multiple ways how transaction can
fail and make it fail)
6. Post your transaction to Slack channel with link to your favourite blockchain explorer

If you run into any issues DM me on Slack 24/7 @polacekpavel! 🚀 