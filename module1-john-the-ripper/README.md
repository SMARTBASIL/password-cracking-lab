# Module 1 — Password Cracking with John the Ripper (JTR)

**Task:** Crack the password of `My Locked PDF1.pdf` using JTR (John) and Johnny (GUI) on Windows.

## Steps Performed

1. **Downloaded John the Ripper (jumbo build)** and **Johnny GUI** for Windows, and pointed
   Johnny's settings to `john.exe` inside the jumbo build's `run` folder.

2. **Extracted the PDF's hash** using an online `pdf2john` tool
   ([onlinehashcrack.com](https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php)),
   which converts the PDF's encryption metadata into a crackable hash in the format:
   ```
   $pdf$4*4*128*-1060*1*16*...
   ```

3. **Saved the hash** into a text file named `hash1.txt` (cleaning up any stray characters
   like a leading `b'` that sometimes gets added by the extractor).

   ![Hash saved in Notepad](./screenshots/02-hash-saved-in-notepad.png)

4. **Loaded the hash file into Johnny** via *Open password file*, then clicked
   **Start new attack**.

5. **John the Ripper cracked the hash**, recovering the password:

   ```
   password1
   ```

   ![Johnny — password cracked](./screenshots/03-johnny-password-cracked.png)

   *(Note: the screenshot shows 2 entries / "2 cracked" because the hash file was run
   more than once during testing — both attempts converged on the same password.)*

6. **Opened the PDF** and entered `password1` at the password prompt to unlock it,
   revealing the lab's completion flag (see root [README](../README.md)).

## Tools & Links

- [John the Ripper (Openwall)](https://www.openwall.com/john/)
- [Johnny GUI](https://openwall.info/wiki/john/johnny)
- [PDF Hash Extractor (pdf2john)](https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php)
