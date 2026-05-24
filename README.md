# Language Translation UiPath Project

## Overview
This UiPath automation project translates English text into multiple languages using Google Translate API.

## Features
- User-friendly input dialogs
- Support for 7 languages: Tamil, Hindi, Kannada, Telugu, French, German, Spanish
- Automatic translation using free Google Translate API
- Results displayed in message box
- Output saved to Excel file (TranslationOutput.xlsx)

## How to Use

### Step 1: Open in UiPath Studio
1. Open UiPath Studio
2. Click "Open" and select this folder
3. The Main.xaml file will be loaded

### Step 2: Run the Workflow
1. Click the "Run" button in UiPath Studio
2. Enter your English text when prompted
3. Select the target language from dropdown
4. View the translation result
5. Check TranslationOutput.xlsx for saved results

## Workflow Steps
1. **Input Dialog**: Enter English text
2. **Language Selection**: Choose target language
3. **API Call**: Translates using Google Translate
4. **Display Result**: Shows translation in message box
5. **Save to Excel**: Appends result to TranslationOutput.xlsx

## Output Format
The Excel file contains:
- English_Text
- Target_Language
- Translated_Text
- Timestamp

## Requirements
- UiPath Studio (version 23.10 or higher)
- Internet connection (for API calls)
- No API key required (uses free Google Translate endpoint)

## Languages Supported
| Language | Code |
|----------|------|
| Tamil    | ta   |
| Hindi    | hi   |
| Kannada  | kn   |
| Telugu   | te   |
| French   | fr   |
| German   | de   |
| Spanish  | es   |

## Project Structure
```
uitranslate/
├── Main.xaml                  # Main workflow
├── project.json              # Project configuration
├── TranslationOutput.xlsx    # Output file (auto-generated)
├── README.md                 # This file
└── .uipath/                  # UiPath metadata
```

## Notes
- The project uses the free Google Translate API endpoint
- No authentication required
- Translation quality is suitable for general use
- First run will create TranslationOutput.xlsx
- Subsequent runs will append to the existing file

## Troubleshooting
- **API Error**: Check internet connection
- **Excel Error**: Close TranslationOutput.xlsx if it's open
- **Missing Activities**: Install required packages from UiPath Studio

## Future Enhancements
- Batch translation from Excel input
- Multiple language translation at once
- PDF output support
- Custom translation service integration
