# Certificate-Verification-smart-contract-

A Solidity-based smart contract for issuing and verifying academic certificates on a local Ethereum blockchain using Ganache, Remix IDE, and MetaMask.

### Features
- **Authorized Issuer:** Only the contract deployer can issue certificates.
- **On-Chain Storage:** Stores student name, course name, issue date, and validity.
- **Duplicate Prevention:** Rejects empty or duplicate certificate IDs.
- **Event Logging:** Emits `CertificateIssued` events.
- **Certificate Verification:** Anyone can verify certificates using their unique ID without gas fees (`view` function).

### Tech Stack
- Solidity (^0.8.20)
- Remix IDE
- Ganache (127.0.0.1:7545, Chain ID: 1337)
- MetaMask

### Execution
1. Connect Remix to Ganache through MetaMask.
2. Compile and deploy `CertificateRegistry.sol`.
3. Issue a certificate using `issueCertificate()`.
4. Verify it using `verifyCertificate("cert101")`.

**Test Result:** Successfully issued and verified certificate `cert101` for Varsha (Blockchain), with `isValid: true`.

### Repository Contents
- `CertificateRegistry.sol` – Smart contract source code.
- Screenshots – Remix execution logs and Ganache transactions.
