# AI Clinical History Intake Assistant

An end-to-end prototype that conducts a patient history interview (by text or voice), reads prior prescriptions from scanned images, flags dangerous symptoms, and produces a structured clinical summary a doctor can read in seconds. It also includes an **AYUSH mode** that adds an Ayurvedic Dashavidha Pariksha (ten-point) assessment.

> **Disclaimer:** this is a student prototype for learning and demonstration. It is not a medical device, has not been clinically validated, and must not be used for real diagnosis or treatment decisions. All sample patient data in this repository is fictional.

## Problem
Doctors spend a large part of every consultation collecting history: what hurts, since when, past illnesses, medicines, allergies, family history. Prior records often exist only as paper prescriptions. This project automates the intake so the doctor receives an organised summary, with urgent symptoms highlighted.

## Features
- **Guided history interview:** detects the chief complaint from free text and asks complaint-specific follow-up questions, followed by standard history sections
- **Red-flag detection:** during the chief-complaint questions, checks each answer against a list of warning signs for that complaint and raises an alert
- **Prescription digitization:** reads a scanned prescription with OCR, then extracts diagnosis, medications (name, dose, frequency), investigations, and date as structured JSON
- **Clinical summary generator:** merges the interview and prior records into a fixed doctor-style format and instructs the model not to add anything that is not in the sources
- **Voice layer:** speech-to-text so patients can answer by speaking
- **AYUSH mode:** an extra Ayurvedic assessment section after the standard history

## How it works
```
Patient (text or voice)
        |
        v
Chief complaint detection (LLM)  -->  Complaint-specific questions + red-flag check
        |
        v
Standard history sections  (past medical/surgical, drugs & allergies, family,
                            personal, review of systems)  [+ AYUSH assessment]
        |
Prescription image --> OCR --> LLM extraction --> structured JSON
        |                                              |
        +------------------> Clinical summary generator <---+
                                       |
                                       v
                          Structured summary for the doctor
```

### Modules
1. **Conversational engine:** a state machine tracks the current section and question index. The chief complaint is classified by an LLM against the categories in the clinical ontology. The ontology (`Clinical_Ontology.py`) holds each complaint's follow-up questions and red flags, the standard history sections, and the AYUSH question set.
2. **Red-flag check:** an LLM answers yes/no on whether the patient's reply suggests any of the listed warning signs for that complaint. Example: for chest pain, the reply "yes I'm sweating a lot and feel dizzy" is flagged.
3. **Document digitization:** EasyOCR extracts text from the image, the lines are combined, and an LLM returns JSON with diagnosis, medications, investigations, date, and doctor name. A parser strips markdown fences and handles invalid JSON.
4. **Summary generator:** produces Chief Complaint, History of Present Illness (SOCRATES style), Past Medical/Surgical History, Drug & Allergy History, Family History, Personal History, Review of Systems, and Prior Investigations Summary.
5. **Voice layer:** recordings are transcribed with Whisper (`whisper-large-v3`) and fed into the same pipeline as typed answers.
6. **AYUSH mode:** when enabled, the interview ends with ten Dashavidha Pariksha questions covering constitution (Vata / Pitta / Kapha), current imbalance, tissue quality, body build, digestive and exercise capacity, mental strength, and age.

## Testing observations
- **Complaint detection** correctly mapped "I've had really bad chest pain since morning" to `chest_pain`, both from typed text and from a transcribed audio clip.
- **OCR to structured data:** on a generated test prescription, OCR introduced typos (for example "Hcepital", "Diagncsis"), yet the LLM still extracted all three medications with doses, the investigations (correcting "HbAlc" to HbA1c), and the date.
- **OCR limitation found:** OCR split some lines, so parts of the dosing schedule were lost (Metformin "1-0-1 after food" became "after food") and "Type 2" was dropped from the diabetes diagnosis. The LLM cannot recover text the OCR step never read.
- **Voice robustness test:** with silent or noisy recordings, Whisper produced unrelated text such as "Kansai International Airport" and "Thank you for watching!". The summary generator labelled these answers as non-informative instead of treating them as clinical facts, but the transcription step itself needs safeguards (see below).
- **Missing information:** sections the patient did not answer appear as "Not documented" rather than being invented.

## Known limitations
- Tested only on a synthetic prescription image and short test recordings, not on real handwritten prescriptions or real patients
- The red-flag check returns the complaint's whole red-flag list when triggered, not the specific sign that matched, and only runs in the chief-complaint section
- Depends on an LLM API (internet connection and API key); outputs can vary and are not clinically validated
- Questions follow a fixed order per complaint rather than adapting to each answer

## Tech stack
Python, Jupyter Notebook, Groq API (`openai/gpt-oss-120b` for classification, extraction, and summarization; `whisper-large-v3` for speech-to-text), EasyOCR, Pillow, sounddevice, SciPy, python-dotenv

## Project structure
```
Clinical_Ontology.py   # complaint ontology (follow-up questions, red flags), history sections, AYUSH questions
Logic.ipynb            # conversation engine, red flags, OCR + extraction, summary, voice layer, AYUSH mode
```

## Setup
```bash
git clone https://github.com/Shifa4532/patient_case_taking_software.git
cd patient_case_taking_software
pip install groq python-dotenv easyocr pillow sounddevice scipy jupyter
```
Create a `.env` file in the project folder with your own key (never commit this file):
```
GROQ_API_KEY=your_key_here
```
Then run `jupyter notebook Logic.ipynb`. The voice features need a microphone. EasyOCR downloads its models on first run and uses the CPU if no GPU is available.

## Future improvements
- Group OCR text by bounding box (or use paragraph mode) so dosing schedules stay attached to each medicine, and test on real prescriptions
- Add silence detection, set the transcription language explicitly, and ask the patient to confirm each transcript before accepting it
- Return the exact red flag that matched and run red-flag checks across all sections
- Let the LLM choose the next question adaptively instead of using a fixed list
- Add Hindi and other regional-language support
- Build a Streamlit or web interface with a clinician review-and-edit step before the summary is saved
- Create a labelled test set to measure complaint-classification and red-flag accuracy

## Author
Shifa · [GitHub](https://github.com/Shifa4532)
