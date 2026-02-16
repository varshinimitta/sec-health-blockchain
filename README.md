# sec-health-blockchain
A decentralized blockchain-based system for secure and tamper-proof management of Electronic Health Records (EHR) using Django and IPFS.



🏥 SEC-HEALTH
A Blockchain-Based Protocol for Safeguarding Health Records
📌 Overview

With the rapid growth of digital technologies, manual data management systems are being replaced by centralized digital databases. These systems store highly sensitive information such as:

Bank account details

Patient registration data

Medical health records

However, centralized storage systems pose serious risks:

🔓 Database administrators can access or tamper with sensitive data

🛑 Single point of failure

💀 Vulnerable to cyber attacks

🔐 Heavy encryption systems reduce transparency and interoperability

To overcome these challenges, SEC-HEALTH leverages Blockchain Technology combined with IPFS to provide secure, tamper-proof, and decentralized storage of Electronic Health Records (EHR).

🚀 Technologies Used

Python

Django

Web3.py

Solidity

Ganache (Local Ethereum Blockchain)

IPFS (InterPlanetary File System)

🔐 Why Blockchain?
1️⃣ Decentralized Storage

Unlike centralized servers, blockchain replicates data across multiple nodes.

No single point of failure

If one node fails, data is accessible from other nodes

Increases availability and reliability

2️⃣ Tamper-Proof Architecture

Each record is stored as a block containing:

Transaction data

Unique cryptographic hash

If any data inside a block is modified:

The hash changes

The mismatch is detected immediately

The blockchain integrity is preserved

This ensures data immutability.

3️⃣ Secure Storage

Data stored inside blocks is encrypted

Secured using blockchain cryptographic mechanisms

Prevents unauthorized modification

🌐 IPFS Integration

Blockchain is efficient for small transaction data but not suitable for storing large medical files like:

EHR reports

Lab results

Medical images

So we use:

IPFS (InterPlanetary File System)

Process:

Patient medical reports are uploaded to IPFS

IPFS generates a unique hash address

That hash is stored inside the blockchain

When needed, the file is retrieved using that hash

This ensures:

Decentralized file storage

Efficient large file handling

Secure document access

📜 Smart Contracts

Smart contracts are written in Solidity and deployed on Ethereum blockchain.

They are responsible for:

Storing patient data

Retrieving patient records

Managing access permissions

Linking IPFS hashes with patient identity

These contracts ensure:

Automated execution

Transparent logic

Secure health record management

🏗 System Architecture
User → Django Application → Web3 → Smart Contract → Blockchain
                                          ↓
                                        IPFS

💡 Key Features

✔ Decentralized Health Record Storage
✔ Tamper Detection using Hash Verification
✔ Secure Patient Data Management
✔ IPFS-based Report Storage
✔ Smart Contract Controlled Access

🛠 How to Run the Project
Step 1: Start Ganache

Make sure Ganache is running on:

http://127.0.0.1:9545

Step 2: Start IPFS Daemon
ipfs daemon

Step 3: Run Django Server
python manage.py runserver

🎯 Conclusion

SEC-HEALTH demonstrates how Blockchain and IPFS can be combined to:

Eliminate centralized vulnerabilities

Ensure data integrity

Improve security of sensitive medical records

Provide decentralized, tamper-proof healthcare data management

