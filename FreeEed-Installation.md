# Install FreeEed

> Running on a remote Ubuntu machine (e.g. AWS)? First set up the desktop with
> [Run FreeEed over RDP on Ubuntu](https://github.com/shmsoft/FreeEed/wiki/Run-FreeEed-over-RDP-on-Ubuntu),
> then come back here.

## Required

1. **Java 11 or later** — any distribution works (OpenJDK, Temurin,
   [Amazon Corretto](https://aws.amazon.com/corretto/)); the pack does **not**
   bundle a Java runtime. To install Corretto on Ubuntu:

   ```bash
   wget -O - https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto-keyring.gpg
   echo "deb [signed-by=/usr/share/keyrings/corretto-keyring.gpg] https://apt.corretto.aws stable main" | sudo tee /etc/apt/sources.list.d/corretto.list
   sudo apt update
   sudo apt install -y java-17-amazon-corretto-jdk
   ```

   (Or just `sudo apt install -y default-jdk` for OpenJDK.)
2. **Download the complete pack** from the
   [Download](https://github.com/shmsoft/FreeEed/wiki/Download) page and unzip it.
3. `cd freeeed_complete_pack`
4. Run it:
   * Linux / Mac: `./start_all.sh`
   * Windows: `start_all.bat`

That's enough to launch FreeEed and process most file types — Apache Tika handles
1,400+ formats out of the box.

## Optional — install only the features you need

These are external tools FreeEed calls when a job needs them; install just the
ones you'll use.

**Ubuntu / Debian:**

* **PST email files** — `sudo apt install pst-utils`  *(provides `readpst`)*
* **Imaging (convert documents to PDF)** — `sudo apt install libreoffice wkhtmltopdf`
* **OCR (text from scans / images)** — `sudo apt install tesseract-ocr`

**macOS (Homebrew):**

* PST — `brew install libpst`
* Imaging — `brew install --cask libreoffice` and `brew install wkhtmltopdf`
* OCR — `brew install tesseract`

**Windows:** PST is handled by the bundled extractor. Install
[Python 3.12](https://www.python.org/downloads/release/python-3128/) only if you
will run the AI Advisor (below).

## AI Advisor (optional)

From inside `freeeed_complete_pack`:

1. `cd python`
2. `./how_to_run_first_time.sh`
3. Add your keys to `.env` in this folder
4. `cd ..`
5. `./start_all.sh`
