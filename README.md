# Trinity Biometrics: Secure Feature Extraction Pipeline

Trinity Biometrics is a robust, end-to-end pipeline for extracting, securing, and analyzing biometric features from faces, fingerprints, and voices. Designed with a "security-first" philosophy, this project ensures all sensitive data is anonymized, hashed for integrity, and encrypted using AES-256.

Implemented as a Jupyter Notebook, Trinity Biometrics provides a transparent, step-by-step workflow for both feature extraction and secure storage, suitable for research, testing, and production scenarios.

## Key Features

### Multi-Modal Feature Extraction

* **Faces:** Extracts 68 facial landmarks using the `dlib` library.
* **Fingerprints:** Extracts minutiae points using `scikit-image`.
* **Voices:** Extracts MFCC (Mel-Frequency Cepstral Coefficients) features using `librosa`.
* **Unified Data Storage:** Combines all extracted features into a single CSV file for analysis.

### Security and Encryption

* **AES-256 (GCM Mode):** Ensures authenticated encryption for all feature files.
* **Password-Based Key Derivation:** Uses PBKDF2 with a secure salt to derive encryption keys from user-provided passwords.
* **Integrity Verification:** SHA-256 hashes of original files are stored in an encrypted `file_hashes.json.enc` manifest. Hash verification occurs during decryption to prevent tampering.
* **Anonymization:** Subject IDs are hashed (SHA-256) to prevent storing any personally identifiable information (PII) in plain text.

### Logging and Auditing

* **Diagnostic Log (`processing_audit.log`):** Detailed log of script operations, warnings, and errors.
* **Audit Log (`high_level_audit.json`):** Tracks critical security events like encryption and decryption.

## Security Workflow

### Extraction

Raw biometric data placed in `/data` is processed, and feature CSV files are temporarily saved to `/outputs`.

### Encryption (Locking the Vault)

1. User provides a password.
2. Each file in `/outputs` is hashed (SHA-256) and encrypted (AES-256 GCM).
3. Encrypted files are saved to `/secure_storage`.
4. Original CSV files in `/outputs` are securely deleted.
5. File hashes are saved in `file_hashes.json` and encrypted to `/secure_storage`.

### Decryption (Unlocking the Vault)

1. User provides the same password.
2. `file_hashes.json.enc` is decrypted to load expected file hashes.
3. Each encrypted file in `/secure_storage` is decrypted.
4. The hash of each decrypted file is verified against the expected hash.
5. Valid files are restored to `/outputs` and the corresponding `.enc` files are deleted.
6. If verification fails, the file remains protected in `/secure_storage`, and an error is logged.

## Getting Started

### Prerequisites

* Python :)

### Installation

Clone the repository:

```bash
git clone https://github.com/SieGer05/biometric-data-hub.git
cd biometric-data-hub
```

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Example `requirements.txt`:

```
jupyter
pandas
dlib
opencv-python-headless
scikit-image
librosa
cryptography
matplotlib
```

### Usage

1. Launch Jupyter Notebook:

```bash
jupyter notebook
```

2. Open `trinity_biometrics.ipynb`.

3. Place raw data in the following directories:

* `/data/faces/` (e.g., `subject1.jpg`)
* `/data/fingerprints/` (e.g., `subject1.png`)
* `/data/voices/` (e.g., `subject1.wav`)

4. Run the notebook cells in sequence:

* **Cells 1-7:** Import libraries, define `SecurityManager`.
* **Cell 8:** Configure diagnostic logger.
* **Cell 9:** Set up folder structure.
* **Cells 10-13:** Extract features for all modalities; CSVs are saved to `/outputs`.
* **Cell 14:** Encrypt feature files; prompts for password; saves encrypted files to `/secure_storage`.
* **Cell 15:** Decrypt and verify files; prompts for password; restores verified files to `/outputs`.

## Project Structure

```
.
├── trinity_biometrics.ipynb         # Main Jupyter Notebook
├── requirements.txt                 # Python dependencies
├── README.md                         # Project documentation
│
├── data/                             # Raw biometric input
│   ├── faces/
│   ├── fingerprints/
│   └── voices/
│
├── outputs/                          # Temporary CSVs (unencrypted)
│
├── secure_storage/                   # Encrypted feature files (.enc)
│
└── logs/                             # Audit and diagnostic logs
    ├── processing_audit.log          # Detailed log
    └── high_level_audit.json        # Security event audit trail
```

## Notes

* Ensure strong, unique passwords to maintain data security.
* The system is designed for research and testing but can be adapted for production with additional deployment safeguards.
* All data is never left unencrypted outside of `/outputs` during processing.

This structured, detailed workflow ensures maximum security and traceability for sensitive biometric data while maintaining clarity and reproducibility for research and analysis purposes.