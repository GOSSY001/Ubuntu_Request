# Ubuntu Image Fetcher

A Python tool for mindfully collecting images from the web, inspired by the Ubuntu philosophy of community and sharing.

## Features

- Fetches one or more images from user-provided URLs
- Saves images in a `Fetched_Images` directory
- Prevents duplicate downloads
- Checks that the URL points to an image before saving
- Handles errors gracefully and provides clear feedback

## How to Use

1. **Install requirements:**  
   Make sure you have the `requests` library installed:
   ```
   pip install requests
   ```

2. **Run the script:**  
   ```
   python Image_Fetcher.py
   ```

3. **Enter image URLs:**  
   When prompted, paste one or more image URLs (comma-separated).

4. **Check your images:**  
   Downloaded images will be saved in the `Fetched_Images` folder.

## Example

```
Welcome to the Ubuntu Image Fetcher
A tool for mindfully collecting images from the web

Please enter one or more image URLs (comma-separated): https://example.com/image1.jpg, https://example.com/image2.jpg
✓ Successfully fetched: image1.jpg
✓ Image saved to Fetched_Images/image1.jpg
✓ Successfully fetched: image2.jpg
✓ Image saved to Fetched_Images/image2.jpg

Connection strengthened. Community enriched.
```

## Ubuntu Principles

- **Community:** Connects to the wider web to fetch shared resources.
- **Respect:** Handles errors gracefully and avoids duplicates.
- **Sharing:** Organizes fetched images for later appreciation.

---

_A person is a person through other persons. — Ubuntu philosophy_