# Encryption Tool Lab

This project implements a cryptographic tool for encrypting and decrypting data using AES and DES algorithms with various cipher block modes. It includes support for image encryption and visualization to demonstrate the effects of different encryption modes.

## Features

- **Encryption Algorithms**: AES and DES
- **Cipher Block Modes**: CBC, CTR, ECB, OFB, CFB
- **Authentication**: HMAC-SHA256 for data integrity verification
- **Image Support**: Encrypt and visualize encrypted images
- **Automatic Padding**: Handles padding for block cipher modes that require it

## Class: EncryptTool

The main class provides encryption and decryption functionality with the following methods:

### `encrypt(data, mode, cipher_block, output, key=None, iv=None)`

Encrypts a file or image.

- `data`: Path to input file (supports images: .png, .jpg, .jpeg)
- `mode`: "AES" or "DES"
- `cipher_block`: "CBC", "CTR", "ECB", "OFB", or "CFB"
- `output`: Path for encrypted output file
- `key`: Encryption key (optional, generated if not provided)
- `iv`: IV/nonce (optional, generated if not provided)

Returns: encryption_key, hmac_key, ciphertext, nonce_or_iv, shape

### `decrypt(encrypted_file, mode, cipher_block, output, key, hmac_key=None)`

Decrypts an encrypted file with HMAC verification.

- `encrypted_file`: Path to encrypted file
- `mode`: "AES" or "DES"
- `cipher_block`: Cipher block mode used during encryption
- `output`: Path for decrypted output file
- `key`: Encryption key used during encryption
- `hmac_key`: HMAC key (optional, uses instance hmac_key if not provided)

Returns: True if successful, False otherwise

### `visualize_image(ciphertext, shape, mode)`

Visualizes encrypted image data to show encryption patterns.

## Usage Example

```python
# Initialize the tool
cryptography = EncryptTool()

# Encrypt an image using CBC mode
key, hmac_key, ciphertext, iv, shape = cryptography.encrypt(
    'tux.png', 'AES', 'CBC', 'encrypted.bin'
)

# Visualize the encrypted image
cryptography.visualize_image(ciphertext, shape, 'CBC')

# Decrypt the file
cryptography.decrypt('encrypted.bin', 'AES', 'CBC', 'decrypted.png', key, hmac_key)
```

## File Structure

The encrypted file format:
1. HMAC tag (32 bytes)
2. IV/nonce (16 bytes for AES, 8 bytes for DES, if applicable)
3. Ciphertext (variable length)

## Dependencies

- PyCryptodome
- NumPy
- Pillow
- Matplotlib

## Notes

- ECB mode is demonstrated for educational purposes to show its weaknesses in image encryption
- CBC, CTR, OFB, and CFB modes provide better security for image encryption
- HMAC verification ensures data integrity and authenticity
