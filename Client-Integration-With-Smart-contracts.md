> Speakers: [Michal Honc](https://www.linkedin.com/in/michalhonc/)

## Materials

- [Recording](https://drive.google.com/file/d/1OyYKB7BpglIwtbw_NlXm704L2aQ6BWKR/view)
- [Slides](https://docs.google.com/presentation/d/1tUE3KnKvcXt2ZL91CMVCaXpzDm47gM8E/edit?usp=share_link&ouid=104633818736867598482&rtpof=true&sd=true)
- [Codebase](https://drive.google.com/file/d/1-_uOYLWcan4LBHGYAQyM1Vu80jj7Zvdl/view?usp=share_link)
- [NFTs](https://drive.google.com/drive/folders/13h0HXM2GMsAtWsNwdrPHhbejQdpQoALs?usp=share_link)
- [NFTs metadata](https://drive.google.com/drive/folders/1NxLADuBUccL_3sd3MMTwV-ivG2mZbki2?usp=share_link)

## Resources
- [NextJS](https://nextjs.org/)
- [Ethers.js](https://docs.ethers.org/v5/)
- [window.ethereum API](https://eips.ethereum.org/EIPS/eip-1193)
- [ReactJS](https://reactjs.org/)

## Step by step guide
### 1. Setup

#### a. Install NextJS and clean up `pages/index.tsx`
```sh
yarn create next-app --typescript
```

#### b. Install dependencies
```sh
yarn add ethers
```

#### c. Clean up `pages/index.tsx`

### 2. Add "environment variables"

```jsx
const network = "";
const address = ""; // smart contract address
const providerUrl = "";
const metadataIpfs = "";
const imageIpfs = "";
const ABI = [];

function getEtherscanUrl(hash: string) {
  return `https://${network}.etherscan.io/tx/${hash}`;
}
```
### 3. Edit Home component

```jsx
export default function Home() {
  return (
    <div className={styles.container}>
      <main className={styles.main}>
        <h1 className={styles.title}>
          Welcome to <a href="https://strv.com/academy/web-3">Web3 Academy</a>
        </h1>
      </main>
    </div>
  );
}
```

#### 4. Add Web3Provider and instantiate a contract connection (on client only)

```jsx
import toast from "react-simple-toasts";
if (typeof document !== "undefined") {
  if (!window.ethereum) {
    toast('Please install Metamask extension')
  } else {
    getContract();
  }
}

async function getContract() {
  const provider = new ethers.providers.Web3Provider(window.ethereum);
  const contract = new ethers.Contract(address, ABI, provider);

  const name = await contract.name();
  const symbol = await contract.symbol();
  console.log({ name, symbol });
}
```

### 5. Create smart contract and link it
#### a. [https://wizard.openzeppelin.com/](https://wizard.openzeppelin.com/)
#### b. Open in Remix [https://remix.ethereum.org/](https://remix.ethereum.org/)
#### c. Add `uselessFunction`

```jsx
function uselessFunction(string memory uselessString) public returns (string memory) {
  return uselessString;
}
```

### 6. Compile the contract
#### a. Check the ABI as JSON
#### b. Create /smart-contract/abi.json file and import it to the code
 ```jsx
 import ABI from "../smart-contract/abi.json" assert { type: "json" };
```
####  c. Deploy the contract on different network on purpose and copy it to the web
#### d. Deploy the contract with Metamask to Goerli testnet
#### e. Now it should work

 
### 7. Reactify the code
#### a. import and setup
```jsx
import { useState, useEffect } from 'react';

export default function Home() {
  const [contract, setContract] = useState(null);
```

#### b. useEffect hook
```jsx
  useEffect(() => {
    async function getContract() {
      const provider = new ethers.providers.Web3Provider(window.ethereum);
      const contract = new ethers.Contract(address, ABI, provider);

      const name = await contract.name();
      const symbol = await contract.symbol();

      setContract({ name, symbol });
    }

    getContract();
  }, []);
```

#### c. UI
```jsx
      <main className={styles.main}>
        <h1 className={styles.title}>
          👋 <a href="https://strv.com/academy/web-3">Web3 Academy</a>
        </h1>
        {contract ? (
          <div>
            <p>Contract connected</p>
            <p>Name of the contract: {contract?.name}</p>
            <p>Symbol of the contract: {contract?.symbol}</p>
          </div>
        ) : (
          <div>
            <p>Loading contract...</p>
          </div>
        )}
      </main>
```

### 8. Works fine but it is only client side rendering
#### a. Move the getContract logic to getServerSideProps
```jsx
export async function getServerSideProps() {
  const provider = new ethers.providers.Web3Provider(window.ethereum);
  const contract = new ethers.Contract(address, ABI, provider);

  const name = await contract.name();
  const symbol = await contract.symbol();

  return {
    props: {
      name,
      symbol,
    },
  };
}
```
#### b. Make it parallel with Promise.all
```jsx
const [name, symbol] = await Promise.all([contract.name(), contract.symbol()])
```
#### c. It will fail because window.ethereum wont exists on the server side
#### d. Move to JsonRpcProvider with Infura
#### e. Create Infura Web3 API Key
```jsx
export async function getServerSideProps() {
  const provider = new ethers.providers.JsonRpcProvider(providerUrl);

```
#### f. We are connecting to it in each request
```jsx
let contract;
function getContract() {
  const provider = new ethers.providers.JsonRpcProvider(providerUrl);
  return new ethers.Contract(address, ABI, provider);
}

export async function getServerSideProps() {
  if (!contract) {
    contract = getContract();
  }
```

### 9. Working SSR smart contract integration. Now lets extend the contract for minting
#### a. Add baseTokenURI logic
```solidity
    string public baseTokenURI = "ipfs://temp";

    function _baseURI() internal view override returns (string memory) {
        return baseTokenURI;
    }

    function setBaseURI(string calldata newBaseURI) external onlyOwner {
        baseTokenURI = newBaseURI;
    }
```
#### b. Make Pavel Polacek and our future wallets happy and withdraw function
```solidity
    function withdraw() external {
        payable(owner()).transfer(address(this).balance);
    }
```
#### c. Add payToMint function and event TokenMinted
```solidity
event TokenMinted();

function payToMint(address to) public payable returns (uint256) {
    require (msg.value >= 0.0001 ether, "Not enough dinero");

    uint256 newItemId = _tokenIdCounter.current();
    string memory _tokenURI = string(abi.encodePacked(_baseURI(), "/", Strings.toString(newItemId), ".json"));

    _tokenIdCounter.increment();

    _mint(to, newItemId);
    _setTokenURI(newItemId, _tokenURI);

    emit TokenMinted();

    return newItemId;
}
```
#### d. Add count method to get the current mint counter
```solidity
function count() public view returns (uint256) {
    return _tokenIdCounter.current();
}
```

### 10. Deploy the contract via Metamask, copy address and ABI
### 11. Add count and to getServerSideProps
```jsx
  const [name, symbol, count] = await Promise.all([
    contract.name(),
    contract.symbol(),
    contract.count(),
  ]);

  return {
    props: {
      name,
      symbol,
      count: parseInt(count),
    },
  };
```

```jsx
export default function Home({ name, symbol, count }) {
```

```jsx
<p>Minted tokens: {count}</p>
```

### 12. Upload NFTs and Metadata to Pinata
#### a. Edit the metadata
#### b. Get the PFS CID (Content IDentifier)
#### c. Upload it to the smart contract setBaseURI method in Remix

### 13. Add minting function
#### a. Minting function
```jsx
  const [status, setStatus] = useState('Idle');
  const [transaction, setTransaction] = useState(null);

  async function handleMint() {
    const metamaskProvider = new ethers.providers.Web3Provider(window.ethereum);
    await metamaskProvider.send("eth_requestAccounts", []);
    const signer = metamaskProvider.getSigner();
    const addr = await signer.getAddress();
    const signerContract = new ethers.Contract(address, ABI, signer);
    setStatus('Connecting to the wallet..')

    let tx = await signerContract.payToMint(addr, {
      value: ethers.utils.parseEther("0.0001"),
    });

    setStatus("Minting is in process..");
    tx = await tx.wait();
    setTransaction(tx);

    setStatus("Token has been minted");

  }
```

#### b. Add ether scan URL

```jsx
{transaction && (
  <a target="_blank" rel="noopener noreferrer" href={getEtherscanUrl(transaction.transactionHash)}>
    Etherscan URL
  </a>
)}
```

#### c. Add UI button to ming
```jsx
<div>
  <img
    width="250"
    height="250"
    src="https://media.istockphoto.com/id/1327592506/vector/default-avatar-photo-placeholder-icon-grey-profile-picture-business-man.jpg?b=1&s=612x612&w=0&k=20&c=noxqxHst9e1gOWweAeIkHLj4QkyrrviLP0B5bL9n43Y="
  />
</div>
<button disabled={status === "Minting is in process.."} onClick={handleMint}>
  {status === "Minting is in process.." ? "Minting..." : "Mint with Metamask"}
</button>
```

### 14. Add UI to show minted tokens
```jsx
{Array.from({ length: count }, (_, i) => (
  <a
    target="_blank"
    rel="noopener noreferrer"
    href={`${metadataIpfs}/${i}.json`}
    key={i}
  >
    <img width="250" height="250" src={`${imageIpfs}/${i}.jpg`} />
  </a>
))}
```

### 15. Listen to TokenMinted event
```jsx
import { useRef } from "react";

const contractRef = useRef(null);

useEffect(() => {
  if (contractRef.current) return;
  contractRef.current = getContract();

  contractRef.current.on("TokenMinted", () => {
    toast("New token has been minted.");
    const newCount = await contractRef.current.count();
    setLiveCount(parseInt(newCount));
  });
}, []);
```