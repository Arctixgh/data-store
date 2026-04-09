<div align="center">

# 🛡️ Trustless Identity Verification using Homomorphic Encryption (TIV-HE)

### *Privacy-First Digital Identity | Selective Disclosure | Blockchain Trust*
</div>

---

## 📖 Overview

**TIV-HE** is a cutting-edge, privacy-preserving digital identity system that enables secure verification of user attributes without exposing sensitive personal information. By combining **homomorphic encryption principles**, **selective disclosure**, **time-bound tokens**, and **blockchain-based trust validation**, it creates a modern, secure, and scalable identity framework for the digital age.

---

## 🎯 Problem Statement & Solution

| Problem | Solution |
|---------|----------|
| ❌ Complete identity data exposure | ✅ Selective attribute disclosure |
| ❌ Data breaches & central storage risks | ✅ Encrypted storage with consent control |
| ❌ Replay attacks & token misuse | ✅ Time-bound, one-time usable tokens |
| ❌ Untrusted verifiers & issuers | ✅ Blockchain-based trust registry |

---

## 👥 System Roles

<table>
  <tr>
    <th>Role</th>
    <th>Description</th>
    <th>Key Responsibilities</th>
  </tr>
  <tr>
    <td align="center">👑 <b>Admin</b></td>
    <td>System Administrator</td>
    <td>Approves registrations, manages roles, oversees system health</td>
  </tr>
  <tr>
    <td align="center">🏛️ <b>Issuer</b></td>
    <td>Government Authority</td>
    <td>Issues verified credentials with structured fields</td>
  </tr>
  <tr>
    <td align="center">👤 <b>Holder</b></td>
    <td>End User</td>
    <td>Owns identity data, controls sharing via consent</td>
  </tr>
  <tr>
    <td align="center">🔍 <b>Verifier</b></td>
    <td>Service Provider</td>
    <td>Requests & verifies specific attributes</td>
  </tr>
</table>

> Each role has a dedicated dashboard and maintains its own activity logs with timestamps.

---

## 🧩 Modular Credential Architecture

Instead of a monolithic identity record, the system uses **modular credentials** for fine-grained control:

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   📇 Aadhaar    │  │   💳 PAN Card   │  │   🚗 Driving     │  │   🎓 Education  │
│   Credential    │  │   Credential    │  │   License        │  │   Credential    │
└─────────────────┘  └─────────────────┘  └─────────────────┘  └─────────────────┘
```

**Benefits:**
- ✅ Share only what's necessary
- ✅ Revoke individual credentials
- ✅ Independent expiry & validation

---

## 🔒 Security Architecture

### Encryption Layer
All sensitive data is encrypted using symmetric encryption:

| Field | Encryption Status |
|-------|-------------------|
| Aadhaar Number | 🔒 Encrypted |
| PAN Number | 🔒 Encrypted |
| Voter ID | 🔒 Encrypted |
| Driving License | 🔒 Encrypted |

> **Critical:** Raw data is **never** exposed to frontend or verifier.

### Consent-Based Sharing

```mermaid
graph LR
    A[Holder] --> B{Consent Settings}
    B --> C[Default Shareable Attributes]
    B --> D[Override for Verification]
    C & D --> E[QR/Manual ID Generation]
    E --> F[Verifier]
```

---

## 📷 Secure QR & Manual ID System

### Features

| Component | Specification |
|-----------|---------------|
| **QR Code** | Encoded token, not human-readable |
| **Manual ID** | 6-character unique code |
| **Validity** | ⏱️ 3 minutes |
| **Usage** | Optional one-time use |
| **Expiry Action** | Requires regeneration |

### Prevention Mechanisms
- ❌ Replay attacks
- ❌ Unauthorized access
- ❌ Token interception

---

## ⚡ Verification Flow

```mermaid
sequenceDiagram
    participant V as Verifier
    participant S as Backend
    participant B as Blockchain
    participant DB as Database

    V->>S: 1. Select condition (e.g., Age ≥ 18)
    V->>S: 2. Submit QR/Manual ID
    S->>S: 3. Validate token & expiry
    S->>DB: 4. Decrypt required fields
    S->>B: 5. Verify issuer trust
    S->>B: 6. Check credential revocation
    S->>S: 7. Evaluate condition
    S-->>V: 8. Return TRUE/FALSE
```

### Response Format
```json
{
  "result": true,
  "message": "Verification successful"
}
```

> ⚠️ **No sensitive data is revealed at any stage of this process.**

---

## ⛓️ Blockchain Integration

### Hybrid Model

```
┌─────────────────────────────────────────────────────────────┐
│                      HYBRID ARCHITECTURE                     │
├─────────────────────────────┬───────────────────────────────┤
│      OFF-CHAIN (Encrypted)   │       ON-CHAIN (Public)        │
├─────────────────────────────┼───────────────────────────────┤
│ • Aadhaar Number            │ • Trusted Issuers List         │
│ • PAN Number                │ • Revoked Credentials          │
│ • Driving License           │ • Issuer Verification          │
│ • Voter ID                  │ • Timestamp Records            │
└─────────────────────────────┴───────────────────────────────┘
```

### Smart Contract: `IssuerRegistry`

```solidity
// Core functionality
contract IssuerRegistry {
    mapping(address => bool) public trustedIssuers;
    mapping(bytes32 => bool) public revokedCredentials;
    
    function addTrustedIssuer(address _issuer) external;
    function revokeCredential(bytes32 _credentialHash) external;
    function isTrustedIssuer(address _issuer) external view returns (bool);
}
```

### Validation Checks
1. ✅ Is the issuer trusted?
2. ✅ Is the credential revoked?
3. ✅ Proceed only if both conditions pass

---

## 📊 Audit & Logging System

### Complete Traceability

| Role | Logged Events |
|------|---------------|
| 👤 **Holder** | Who accessed data, condition checked, result |
| 🔍 **Verifier** | Credential used, condition, result, timestamp |
| 🏛️ **Issuer** | Credentials issued, issuance timestamp |

> All logs include precise timestamps for forensic analysis.

---

## 🖥️ Frontend Features

| Feature | Description |
|---------|-------------|
| 📱 **Responsive Dashboards** | Role-specific interfaces |
| 📷 **QR Scanner** | Camera-based scanning |
| ⌨️ **Manual ID Entry** | Fallback verification method |
| 🎛️ **Consent Control** | Granular sharing preferences |
| ⏲️ **Countdown Timer** | Token expiry visual indicator |
| ⚠️ **Error Handling** | Clear validation states & messages |

---

## 🚀 Getting Started

### Prerequisites

```bash
Node.js >= 16.x
npm >= 8.x
MetaMask (for blockchain interaction)
```

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/tiv-he.git

# Navigate to project directory
cd tiv-he

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Run the development server
npm run dev
```

### Environment Variables

```env
DATABASE_URL="your_database_url"
ENCRYPTION_KEY="your_32_byte_key"
BLOCKCHAIN_RPC_URL="your_rpc_url"
CONTRACT_ADDRESS="deployed_contract_address"
```

---

## 📁 Project Structure

```
tiv-he/
├── contracts/           # Smart contracts
│   └── IssuerRegistry.sol
├── src/
│   ├── backend/        # Node.js/Express server
│   │   ├── encryption/ # AES encryption utilities
│   │   ├── blockchain/ # Web3 integration
│   │   └── routes/     # API endpoints
│   └── frontend/       # React dashboard
│       ├── components/ # UI components
│       └── pages/      # Role-specific pages
├── docs/               # Documentation
└── tests/              # Unit & integration tests
```

---

## 🔐 Security Best Practices

- [x] No raw data exposure to frontend
- [x] Time-bound tokens prevent replay attacks
- [x] Blockchain ensures issuer authenticity
- [x] Consent-based sharing gives user control
- [x] Complete audit trail for accountability

---

## 🏁 Conclusion

**TIV-HE** successfully demonstrates how identity verification can be performed securely without exposing personal data. By combining:

- 🔹 Modular credentials
- 🔹 Strong encryption
- 🔹 Consent-based sharing
- 🔹 Time-bound secure tokens
- 🔹 Blockchain trust validation

The system ensures **confidentiality, integrity, and controlled access** to identity data while remaining scalable, efficient, and aligned with real-world digital identity solutions.

---

## 🎓 Key Takeaway

> *"This system demonstrates how identity verification can be performed securely without exposing personal data, using selective disclosure and trust-based validation mechanisms."*

---
