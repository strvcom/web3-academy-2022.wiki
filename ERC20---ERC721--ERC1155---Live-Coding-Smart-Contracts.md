> Speaker: [Petr Hejda](https://www.linkedin.com/in/phejda/)

## Materials

* [Recording](https://drive.google.com/file/d/1Pbg9_r0nj9HqSonAxInXqb5y2zKtjfOE/view?usp=sharing)
* [Slides](https://docs.google.com/presentation/d/1U6E-8NXibouvPXljESFYwvZvSxQZJ2c24zg8d8Qwk80/edit?usp=sharing)
* [Source codes](https://drive.google.com/file/d/1POobFjeaG1KbIRmuek7HAzAugS1ycMbt/view?usp=sharing)

## Resources

* OpenZeppelin docs pages with sample implementations
    * [ERC20 (fungible)](https://docs.openzeppelin.com/contracts/4.x/erc20)
    * [ERC-721 (NFT)](https://docs.openzeppelin.com/contracts/4.x/erc721)
    * [ERC-1155](https://docs.openzeppelin.com/contracts/4.x/erc1155)
* Standards
    * [ERC-20 (fungible)](https://eips.ethereum.org/EIPS/eip-20)
    * [ERC-721 (NFT)](https://eips.ethereum.org/EIPS/eip-721)
    * [ERC-1155](https://eips.ethereum.org/EIPS/eip-1155)
* [Video describing integer underflow in older Solidity versions](https://www.youtube.com/watch?v=zqHb-ipbmIo)
* [Real-life token source code - DAI Stablecoin (ERC-20)](https://etherscan.io/token/0x6b175474e89094c44da98b954eedeac495271d0f#code)

## Homework

Extend the Open Zeppelin __ERC-20__ implementation. Their docs page with sample code - https://docs.openzeppelin.com/contracts/4.x/erc20

__Level 1__

Create a custom function that allows the owner (authorized address) to freely mint new tokens. Others cannot execute this function.

__Level 2__

Create another custom function that is open to anyone and allows the user to mint new tokens in exchange for ETH payment.

No need to bother with pricing calculations. Use a fixed price of 1 token == 1 ETH _(0.000000000000000001 token == 1 wei if your token uses 18 decimals)_.

Hints:

* `payable` modifier
* `msg.value` global variable