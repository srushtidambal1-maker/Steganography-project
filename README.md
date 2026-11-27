# LSB Image Steganography

A command-line **LSB (Least Significant Bit) Image Steganography** tool written in **C** that conceals and extracts secret text files inside 24-bit uncompressed BMP images without visible distortion.

## Features
- **Encode Mode (`-e`):** Embeds a magic string signature, secret file extension, secret file size, and secret file payload into the least significant bits of the source BMP image's RGB pixel bytes.
- **Decode Mode (`-d`):** Reads the stego BMP image, verifies the magic string signature, reconstructs the file extension and payload size, and extracts the hidden secret file intact.
- **Capacity & Format Validation:** Verifies that the input image is a valid `.bmp` file and checks image capacity (`width * height * 3`) before encoding to ensure the payload fits cleanly.
- **Header Preservation:** Copies the 54-byte BMP header directly so the output stego image remains a valid, viewable image file.

## Technical Implementation
- **Bitwise Manipulation:** Uses bit masking (`& 0xFE`, `& 0x01`) and bit shifting (`<<`, `>>`) to encode 1 byte of secret data across 8 bytes of image pixel data.
- **Binary File I/O:** Uses `fread`, `fwrite`, `fseek`, and `ftell` in binary mode (`"rb"`, `"wb"`) to handle raw pixel buffers and header offsets accurately.
- **Modular Structure:** Separates encoding logic (`encode.c`, `encode.h`), decoding logic (`decode.c`, `decode.h`), shared types/constants (`types.h`, `common.h`), and CLI parsing (`test_encode.c` / `main.c`).

## Build & Run
Compile using `gcc` on Linux/WSL:

```bash
gcc *.c -o stego

# Encode a secret text file into a BMP image
./stego -e beautiful.bmp secret.txt stego.bmp

# Decode the hidden secret file from the stego BMP image
./stego -d stego.bmp decoded_secret
