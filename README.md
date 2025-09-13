#  CTF Challenge Write-up

This repository contains my solution to a CTF-style challenge.  
It includes a detailed write-up and supporting images showing the decoding and pattern-mapping process.

---

##  Repository Contents
- **[CTF_Challenge_Write-up_Kshitiz.docx](doc/CTF_Challenge_Write-up_Kshitiz.docx)** → Full write-up in Word format  
- **[Mapping Image](images/note.jpg)** → Visual showing the letter mapping and repeating pattern  
- **[Google Drive Folder Link](https://drive.google.com/drive/folders/1j-OhdTJUY7VqEiavB7eH6mVh6_102n1g?usp=drive_link)** → Contains the Word file and the attached image  

---

##  Challenge
We were given a string hidden inside an image:

<img src="images/challenge.png" alt="Challenge Image" width="700px">


### Challenge  :-  TllCWHtueWJ4X3hhaXhzYV9qdHBsaXRoX3FleGRzaGg5OX0

At first glance, this looked like Base64 because of its length, characters, and structure.

---

##  Thought Process & Approach

### 1. Base64 Decoding
Using a [Base64 decoder](https://www.base64decode.org/) revealed:

### NYBX{nybx_xaixsa_jtplith_qexdshh99}

The flag format `{...}` was visible, but the contents were scrambled.

---

### 2. Spotting a Pattern
The first part `NYBX` looked very close to `BYTE`.  
Checking the character correspondence:

- `n → b`  
- `y → y`  
- `b → t`  
- `x → e`  

From this I derived a clue word: **“mait”**.  

This wasn’t provided in the challenge — it was deduced from the `NYBX → BYTE` mapping.  
I treated `"mait"` as a repeating clue to apply across the inner text.

---

### 3. Extending the Pattern
At first, I tried restarting `"mait"` for each word.  
But later I realized the pattern should flow **continuously**, not restart at underscores.

---

### 4. Results
Applying the continuous mapping gave:

- `nybx` → `byte`  
- `xaixsa` → `laaega` (**लाएगा**)  
- `jtplith` → `badlaav` (**बदलाव**)  
- `qexdshh99` → `qwerszo99`  

---

### 5. Reconstructed Flag


---

## 📖 Interpretation
- The first three tokens form a meaningful phrase:  
  **“byte laaega badlaav”** → *Byte will bring change*.  
- The last token `qwerszo99` does not form a proper word.  
  - It could be intentional or due to slight key misalignment.  
  - But with the logic applied consistently, the result is `qwerszo99`.

---

## Final Flag

## BYTE{byte_laaega_badlaav_qwerszo99}


---

##  Notes
- A picture showing the mapping and repeating pattern is attached at the end of the Word document and is also in the Drive folder . --> [Here](images/note.jpg)
- The last part might have been intended as something else, but the decryption logic leads to `qwerszo99`.  
- I’ve kept the flag exactly as it came out through the solving process.

---

<br>
<br>
<br>

## By - Kshitiz Jain