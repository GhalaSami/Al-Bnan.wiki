 **If you are interested in providing more details or if you have specific questions about how a feature works, this page takes you through all the hidden processes and conditions necessary to make the feature work, describing it step by step.**


***




###  **How does the program handle the videos for translation:**

###  **Steps:**

1. The user uploads a video or uses an online video.

2. The program listens to the video.

3. The program sends the streaming voice it hears directly for translation.

4. The translator then translates the voice directly into ArSL simultaneously the 3D avatar begins to translate the video into ArSL.

5. The program checks for more voices to translate. If more voice is found, it goes back to Step 2 (the program listens to the video).

6. If no additional voice is discovered, the translation process comes to an end.


***

### **Translate Voice to ArSL:**

###  **Steps:**

1. The translation process begins by taking the audio and converting it into text.

2. It takes the text and removes unnecessary elements.

3. It captures the words, analyzes them, and returns them to their original form to simplify the text.

4. It rephrases the sentence.

5. Then it goes for the search.



***


###   **Search**

This process involves taking the text to be translated and relies on several conditions to determine the type of text. This is done to convert it appropriately into sign language.

You have a dictionary file that supports the Arabic language to facilitate text searching.


###   **Steps**
**Steps for Searching:**



**1. Take the text to be translated:**

   - Check the content of the text.
   - Divide the text into these parts to facilitate searching in the dictionary

* **Word file**
* **Verb file**
* **Compound word**
* **Digit file**
* **Letter file**



**2. Word file**

 1- **Check if Text is a Valid Word:**

* Verify if the input text is a valid word.
* If it is a valid word, proceed to the next step. 

 2- **Search Text in Word File:**

* Look for the word in a specified word file

 3- **Check Dictionary for Existence:**

* If the word is found in the word file:
     * Verify if it exists in the dictionary.
     * If it does, proceed to the next step. 

 4- **Process Text Found in Dictionary:**

* Send Sign ID to Avatar:

     * Send the identified sign ID for each word to the Avatar.
* Avatar Represents the Sign ID:

     * The Avatar takes the received sign ID and represents it in a meaningful way. 

**If is not exists in the dictionary, follow the steps below**

 5- **Process Text Not Found in Dictionary:**

* Split Word to Letters:
     * Break the word into individual letters.

* Search in Letter File:
     * Look for each letter in a specified letter file.

* Send Sign ID to Avatar:
     * Send the identified sign ID for each letter to the Avatar.

* Avatar Represents the Sign ID:
     * The Avatar takes the received sign ID and represents it in a meaningful way.

* Continue Searching if Letters Remain:
    * If there are more letters to process, repeat the above steps (searching in letter file, sending sign ID, and Avatar representation).

 6- **Finish Process:**

* When all letters have been processed, exit the loop.

* **Else Condition** (if the text is not found in the word file):
    * Go search in the verb file.


**3. Verb file**

 1- **Check if Text is a Valid Verb:**

* Verify if the input text is a valid Verb .
* If it is a valid Verb , proceed to the next step.

 2- **Search Text in Verb File:**

* Look for the Verb in a specified Verb file

 3- **Check Dictionary for Existence:**

* If the Verb is found in the Verb file:

     * Verify if it exists in the dictionary.
     * If it does, proceed to the next step.

 4- **Process Text Found in Dictionary:**

* Send Sign ID to Avatar:

     * Send the identified sign ID for each Verb to the Avatar.

* Avatar Represents the Sign ID:

     * The Avatar takes the received sign ID and represents it in a meaningful way. 

**If is not exists in the dictionary, follow the steps below.**

 5- **Process Text Not Found in Dictionary:**

* Split Verb to Letters:
     * Break the word into individual letters.
* Search in Letter File:
     * Look for each letter in a specified letter file.
* Send Sign ID to Avatar:
     * Send the identified sign ID for each letter to the Avatar.
* Avatar Represents the Sign ID:
     * The Avatar takes the received sign ID and represents it in a meaningful way.
* Continue Searching if Letters Remain:
    * If there are more letters to process, repeat the above steps (searching in letter file, sending sign ID, and Avatar representation).

 6- **Finish Process:**

* When all letters have been processed, exit the loop.

* **Else Condition** (if the text is not found in the Verb file):
    * Go search in the compound word file.



**4. Compound Word file**

 1- **Check if Text is a Valid Compound Word:**

* Verify if the input text is a valid Compound Word.
* If it is a valid Compound Word, proceed to the next step.

 2- **Search Text in Compound Word File:**

* Look for the Compound Word in a specified Compound Word file.

* Send Sign ID to Avatar:
     * Send the identified sign ID for each Compound Word to the Avatar.

* Avatar Represents the Sign ID:
* The Avatar takes the received sign ID and represents it in a meaningful way.

* **Else Condition** (if the text is not found in the Compound word file):
    * Go search in the digit file.


**5. Digit file**

 1- **Check if Text is a Valid Digit :**

* Verify if the input text is a valid Digit .
* If it is a valid word, proceed to the next step.
 
 2- **Search Text in Digit File:**

* Look for the Digit in a specified word file

 3- **Check Dictionary for Existence:**

* If the Digit is found in the Digit file:

     * Verify if it exists in the dictionary.
     * If it does, proceed to the next step.

 4- **Process Text Found in Dictionary:**

* Send Sign ID to Avatar:

     * Send the identified sign ID for each digit to the Avatar.

* Avatar Represents the Sign ID:

     * The Avatar takes the received sign ID and represents it in a meaningful way. 

**If is not exists in the dictionary, follow the steps below**

 5- **Process Text Not Found in Dictionary:**

* Split Digit to Letters:

     * Break the digits into individual digit.
* Search in Digit File:

     * Look for each digits in a specified digit file.

* Send Sign ID to Avatar:

     * Send the identified sign ID for each digits to the Avatar.
* Avatar Represents the Sign ID:

     * The Avatar takes the received sign ID and represents it in a meaningful way.

* Continue Searching if Digit Remain:

    * If there are more digits to process, repeat the above steps (searching in letter file, sending sign ID, and Avatar representation).

 6- **Finish Process:**

* When all letters have been processed, exit the loop.


* **Else Condition **(if the text is not found in the Digit file):
    * Go search in the letter file.

**6. Letter file**

 1- **Check if Text is a Valid Letter:**

* Verify if the input text is a valid letter.
* If it is a valid letter, proceed to the next step.

 2- **Search Text in Letter File:**

* Look for the letter in a specified Letter file.

* Send Sign ID to Avatar:

     * Send the identified sign ID for the letter to the Avatar.

* Avatar Represents the Sign ID:

     * The Avatar takes the received sign ID and represents it in a meaningful way.

***

### **Save translate video list:**

###  **Steps:**

1. Click the start recording button.

2. When the video ends, recording will stop.

3. The video is automatically saved in the list of translated videos.

***

### **Show translate video list:**

###  **Steps:**

1. To request translated video list.

2. Select translated videos to play.

3. Click on the video screen to play.


***


### **Conclusion:**

* This process explains how the program translates videos. It starts with user-uploaded or online videos. The program listens, translates, and simultaneously, the 3D avatar in Arabic Sign Language (ArSL). It checks for more voices, re-listening if necessary, and concludes once all voices are processed. The translation process includes audio-to-text conversion, simplification, and a specific search method. This ensures accurate representation in ArSL, benefiting the deaf and hard of hearing people.


:rewind: **[Go Back](https://github.com/GhalaSami/PROJECT/wiki)**
