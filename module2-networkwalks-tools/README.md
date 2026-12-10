# Module 2 — Password Cracking with Networkwalks Tools

**Task:** Crack the password of `My Locked PDF1.pdf` using Networkwalks' free browser-based
Hash Calculator and Password Cracker tools — no installation required.

## Steps Performed

1. **Downloaded the locked PDF** (`My Locked PDF1.pdf`) from the Networkwalks lab page.

2. **Opened the Networkwalks Hash Calculator** ([networkwalks.com/hash-calculator](https://networkwalks.com/hash-calculator/))
   and uploaded the PDF under the **PDF** tab. The tool parsed it locally in-browser
   (nothing is uploaded to a server) and extracted a crackable hash:

   ```
   $pdf$4*4*128*-1060*1*16*55d1a5c14175da449753199e44971d32*32*777fd021a7f3c5ae598c0c6495c7f76e00000000000000000000000000000000*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
   ```

   ![Hash Calculator — extracted hash](./screenshots/01-hash-calculator-extracted-hash.png)

3. **Copied the full hash** and pasted it into the **Networkwalks Password Cracker**
   ([networkwalks.com/password-cracker](https://networkwalks.com/password-cracker/)).

4. **Ran the dictionary attack** using the built-in list (100 common passwords).
   The tool tried candidates one by one and found a match:

   ```
   [+] MATCH password1 ✓
   ```

   ![Password Cracker — result](./screenshots/02-password-cracker-result.png)

   The attack succeeded at **91/100** attempts (91% through the built-in wordlist).

5. **Opened the PDF** and entered `password1` to unlock it, revealing the lab's
   completion flag (see root [README](../README.md)).

## Tools & Links

- [Networkwalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [Networkwalks Password Cracker](https://networkwalks.com/password-cracker/)
