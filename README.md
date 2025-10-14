# PixelVault
A Decentralized Photo Storage dApp using IPFS and Ethereum

Pixel Vault is a decentralized photo storage platform that allows users to securely upload, store, and access their images on the blockchain. By leveraging IPFS (InterPlanetary File System) for distributed file storage and Ethereum Smart Contracts for ownership verification, Pixel Vault ensures privacy, transparency, and true digital ownership of images.


---

🚀 Features

Decentralized Storage: Photos are stored on IPFS, removing dependency on centralized servers.

Blockchain Ownership: Each uploaded photo is linked to the uploader’s Ethereum wallet address.

MetaMask Integration: Secure wallet connection for authentication and transaction signing.

Smart Contract Powered: Stores file hashes and ownership records immutably on the Ethereum blockchain.

Transparent & Tamper-proof: Once uploaded, photos and ownership data cannot be altered.



---

🧠 Tech Stack

Layer	Technology

Frontend	React.js, HTML, CSS, JavaScript
Blockchain	Ethereum
Smart Contracts	Solidity
Libraries / SDKs	Ethers.js, Web3.js
Storage	IPFS
Wallet Integration	MetaMask



---

⚙ How It Works

1. User Authentication:
The user connects their MetaMask wallet to the Pixel Vault dApp.


2. Photo Upload:
When an image is uploaded, it is first stored on IPFS, which returns a unique hash (CID) for the file.


3. Blockchain Record Creation:
This CID is then sent to an Ethereum smart contract using Ethers.js or Web3.js.
The smart contract records:

The photo’s IPFS hash

The uploader’s wallet address

Timestamp of upload



4. Retrieval:
Users can view their uploaded photos by fetching data from the blockchain and retrieving the corresponding file from IPFS.




---

🧩 Smart Contract (Solidity Snippet)

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract PixelVault {
    struct Image {
        string ipfsHash;
        address owner;
        uint256 timestamp;
    }

    Image[] public images;

    function uploadImage(string memory _ipfsHash) public {
        images.push(Image(_ipfsHash, msg.sender, block.timestamp));
    }

    function getAllImages() public view returns (Image[] memory) {
        return images;
    }
}


---

💡 Why Ethereum and IPFS?

Ethereum: Provides a decentralized and immutable ledger to store ownership records securely.

IPFS: Offers distributed and efficient storage for image files without relying on any single server.

Together, they create a trustless, censorship-resistant photo management platform.



---

🔐 Security

Wallet authentication via MetaMask ensures user identity.

Data integrity is preserved using IPFS hashes.

Smart contract guarantees ownership cannot be forged or deleted.



---

🧭 Future Enhancements

✅ Add NFT minting for uploaded photos

✅ Enable image categorization & search

✅ Implement pinning services for permanent IPFS storage

✅ Add multi-chain support (Polygon, Arbitrum, etc.)
