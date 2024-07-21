### MT Data pipeline 
## Overview 

![MT data pipeline ](https://github.com/user-attachments/assets/094ad2d4-a7ee-4cff-9fb9-dd70e4584e14)

The Machine Translation Data generation process involves several stages to ensure high-quality, aligned data for training models. Here’s an outline of the process:

1. **Selection of Translated Books:**
   - The process begins with selecting books that have already been translated between English and Tibetan.

2. **Pre-Processing:**
   - A group of annotators pre-processes the selected books. This involves cleaning the text and preparing it for alignment.

3. **Review of Alignment:**
   - The pre-processed books are then reviewed to determine if they are properly aligned. This step ensures that the content in both languages matches accurately.

4. **Machine Alignment:**
   - The books are aligned using an alignment tool. This machine alignment step is crucial for creating parallel texts in both languages.

5. **Post-Correction by Annotators:**
   - After machine alignment, a group of annotators post-corrects the aligned English and Tibetan files. This step involves fine-tuning the alignment and correcting any discrepancies.

6. **Final Review:**
   - The post-corrected files undergo a final review by an expert to ensure the highest quality and accuracy. This data is then designated as gold standard data.

7. **Training the Model:**
   - All data, including gold standard and machine-aligned data, is used for training the translation model. This comprehensive dataset helps improve the model’s performance and accuracy.

This structured approach ensures that the translation model is trained on the most accurate and high-quality data, leading to better translation results.


# Book Selection and Preparation for Translation Catalog

## Book Selection Process

1. **Direct Translations:** Focus on books directly translated from English to Tibetan.

2. **Translated from Chinese:** Include books translated from Chinese to Tibetan, which also have English versions. Examples include:
   - *Sleeping Beauty*
   - Novels and fairy tales
   - *100k Nights*

3. **Existing Collections:** Utilize existing collections from various publishers and organizations such as:
   - Shampala
   - Snow Lion
   - LTWA (Library of Tibetan Works and Archives)

4. **Domain Expertise:** Leverage knowledge from domain experts who have insights into translated books and their availability.

5. **Cataloging and Filtering:** Books are filtered from publishers' catalogs and manually checked to ensure they are translated from English to Tibetan or vice versa.

6. **Catalog Creation:** Create two separate catalogs for English-to-Tibetan (853 books) and Tibetan-to-English (1609 books) translations.


### Finding Books

1. **Catalogs:** Utilize existing catalogs of translated books.
2. **Digital Copies:** Locate relevant soft copies. If not available:
   - Purchase eBooks
   - Scan hard copies and use OCR (Optical Character Recognition)
3. **Source Identification:** Identify source books for accurate translation tracking.

## Data Preparation (EN and BO)

1. **Content Cleaning:**
   - Remove non-essential sections such as:
     - Index
     - Acknowledgments
     - Publisher’s notes
     - Translator’s notes
     - Appendices
   - Retain only the main content of the book.
   - Output: Cleaned text files of the book.

2. **Quality Control:**
   - Manual verification to compare and remove extra content, such as author’s notes in brackets.
   - Reintegrate any translation that might have been inadvertently deleted during data preparation.
   - Perform post-OCR correction on both English and Tibetan data.

### Verification Statistics

- **English-to-Tibetan:** 452 books manually verified and quality controlled
- **Tibetan-to-English:** 607 books manually verified and quality controlled

## Additional Information

1. **Sources of Books:**
   - Provided by translators


   - Collaborators such as 84000, Tibetan Translation & Research Institute
   - Shereg DoE (Department of Education)
   - Scraped from web sources
## Aligner 
An aligner is a tool or system used in natural language processing (NLP) to match or align corresponding segments of text in different languages. Its primary purpose is to create parallel texts, where each segment in one language corresponds accurately to a segment in another language
![Untitled-2023-12-28-1406](https://github.com/user-attachments/assets/013d1fae-c78f-418c-a325-43edb62e6129)
![Server](https://github.com/OpenPecha/Requests/assets/72848416/6232ffc5-1a1e-48cf-91c4-20ea16a0e90b)
