# Playwright Test Automation - Singlish Translator

## Setup Instructions

1. Install Python 3.11
2. Install dependencies:
   python3.11 -m pip install playwright openpyxl
3. Install browsers:
   python3.11 -m playwright install

## How to Run

python3.11 test_automation.py --excel "IT23179844_Test_cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open

## Description

Automates testing of Singlish-to-Sinhala translator using Playwright and records results in Excel.
