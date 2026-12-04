# Image Steganography using C

A command-line based Image Steganography application developed using **C programming**. This application hides secret text data inside BMP images using the **Least Significant Bit (LSB)** technique and allows the hidden data to be extracted later.

The project focuses on understanding bitwise operations, binary file handling, structures, pointers, and low-level data manipulation in C.

## Features

- **LSB-based Encoding:** Hides secret data inside BMP image pixel bytes.
- **Decoding:** Extracts and recovers the hidden secret file.
- **Magic String Verification:** Validates the presence of hidden data before decoding.
- **Secret File Metadata:** Encodes and decodes the secret file extension and size.
- **Image Capacity Validation:** Checks whether the source image has sufficient capacity to store the secret data.
- **Command-Line Interface:** Supports encoding and decoding through command-line arguments.

## Technologies & Concepts Used

- C Programming
- Bitwise Operations
- File Handling (Binary File Operations)
- Structures and User-Defined Data Types
- Pointers and Dynamic Memory Allocation
- BMP File Handling and Pixel-Level Data Manipulation
- Command-Line Argument Validation

## Project Workflow

### Encoding

1. Validate the command-line arguments.
2. Open the source BMP image and secret file.
3. Check whether the BMP image has sufficient capacity.
4. Encode the magic string.
5. Encode the secret file extension and size.
6. Encode the secret file data using LSB manipulation.
7. Copy the remaining image data to generate the stego image.

### Decoding

1. Validate the command-line arguments.
2. Open the encoded BMP image.
3. Decode and verify the magic string.
4. Extract the secret file extension and size.
5. Decode the hidden secret data.
6. Reconstruct the original secret file.

## Execution

### Compile

Compile the project source files together to generate the executable.

### Encoding

```bash
./enc_dec -e beautiful.bmp secret.txt encoded.bmp
```

### Decoding

```bash
./enc_dec -d encoded.bmp
```

## Sample Output

### Encoding

```text
[SUCCESS] Encoding arguments validated.
[INFO] Image dimensions: 1024 x 768
[SUCCESS] Image capacity verified.
[SUCCESS] Encoding completed successfully.
[INFO] Stego image generated: encoded.bmp
```

### Decoding

```text
[SUCCESS] Decoding arguments validated.
[SUCCESS] Magic string verified.
[SUCCESS] Secret file metadata decoded.
[SUCCESS] Secret data extracted.
[SUCCESS] Decoding completed successfully.
[INFO] Recovered file: decoded.txt
```

## Learning Outcomes

- Gained practical experience with bitwise operations and LSB manipulation.
- Improved understanding of binary file handling in C.
- Learned how to encode and decode data at the byte level.
- Strengthened knowledge of pointers, structures, and dynamic memory allocation.
- Developed a better understanding of command-line application development.

## Author

**Aadith S**

