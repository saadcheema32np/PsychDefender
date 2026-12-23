# PsychDefender

A rule-based phishing detection tool written in C++17, built as a Data Structures and Algorithms (CS221) group project.

## Features
- Suspicious keyword detection using a trie
- Urgency scoring with weighted 1–3 word phrases
- File attachment risk classification by extension
- Link count and link-to-word ratio checks
- URL heuristics (IP addresses, `@` symbols, suspicious words)
- Trusted-domain lookup using a hash table
- Lookalike domain detection using Levenshtein distance and visual similarity

## Run
```bash
cd "Final Code"
g++ -std=c++17 main.cpp Aho_Corasick.cpp SentimentAndUrgency.cpp SuspiciousFileTypes.cpp url_heuristic.cpp spoof_analysis.cpp domain_similarity.cpp spoof_utils.cpp -o phishguard
./phishguard
```

## Usage
1. Enter the email content.
2. Select the email type (1–3).
3. Paste the text to scan.
4. Enter the domain or URL to check.

## Known Limitations
- The security explanation report is based on the selected email type, not on detection results.
- Foreign look-alike character detection needs proper UTF-8 decoding.

## Team
Muhammad Saad, Fatima Ali, Suleman Malik
