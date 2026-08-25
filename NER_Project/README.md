# Named Entity Recognition (NER) using spaCy

## 1. Objective

The objective of this task is to process sample documents such as contracts, invoices, employment letters and business agreements and identify important entities such as person names, companies, dates and monetary amounts using Named Entity Recognition (NER).

## 2. Documents Used

Six synthetic sample documents were created for testing:

1. Contract
2. Invoice
3. Employment Letter
4. Purchase Agreement
5. Business Agreement
6. Invoice

The documents contain person names, company names, dates and monetary amounts.

## 3. Technologies Used

- Python
- spaCy
- Google Colab
- spaCy English model: en_core_web_sm

## 4. Workflow

The workflow followed in this task is:

Sample Documents
        ↓
Document Text
        ↓
spaCy NLP Pipeline
        ↓
Named Entity Recognition
        ↓
Entity Extraction
        ↓
Entity Mapping
        ↓
Structured Output

## 5. System Design

The system takes sample documents as input. The text from each document is read using Python and passed to the spaCy NLP pipeline. The spaCy Named Entity Recognition model identifies entities from the text. The extracted entities are then mapped into categories such as PERSON, ORG, DATE and MONEY.

## 6. Data Mapping

| Information in Document | NER Label | Meaning | Example |
|---|---|---|---|
| Person name | PERSON | Person/individual | Rahul Sharma |
| Company name | ORG | Organization/company | ABC Technologies Pvt. Ltd. |
| Date | DATE | Date or time-related information | 12 August 2026 |
| Amount | MONEY | Monetary value | INR 150,000 |

## 7. Processing Steps

1. Collect sample documents.
2. Store the documents as text files.
3. Upload the documents to Google Colab.
4. Install spaCy.
5. Download the English spaCy model.
6. Load the spaCy model.
7. Read the text from each document.
8. Pass the text through the spaCy NLP pipeline.
9. Apply Named Entity Recognition.
10. Extract entities from the documents.
11. Map the entities to their respective categories.
12. Display the extracted entities.

## 8. Expected Output

The system identifies entities such as:

- PERSON → Person names
- ORG → Companies or organizations
- DATE → Dates
- MONEY → Monetary amounts

Example:

Rahul Sharma → PERSON

ABC Technologies Pvt. Ltd. → ORG

12 August 2026 → DATE

INR 150,000 → MONEY

## 9. Current Scope

This task demonstrates a basic NER workflow using a pretrained spaCy English model. The current implementation is a baseline for extracting common entities from sample documents.

## 10. Future Scope

The workflow can later be extended to:

- PDF document processing
- OCR for scanned documents
- Custom entity extraction
- Domain-specific NER
- Structured JSON or database output
- Improved recognition of Indian companies and monetary amounts