Image Encryption Tool
A Python-based GUI application for encrypting and decrypting images using XOR and pixel swapping techniques. This tool provides a simple interface to secure image data with minimal effort.
Features
- Supports .jpg, .png, and .bmp image formats
- Two encryption methods:
- XOR encryption with a numeric key
- Pixel swapping in 2x2 blocks
- Easy-to-use graphical interface built with Tkinter
- Automatically saves processed images with descriptive filenames
Requirements
- Python 3.x
- Required libraries:
pip install pillow numpy


Usage
- Run the script:
python image_encryption_tool.py
- In the GUI:
- Browse and select an image
- Choose an encryption method (xor or swap)
- Enter a key (only for XOR)
- Click Encrypt or Decrypt
- The processed image will be saved in the same directory with _encrypt.png or _decrypt.png suffix.



