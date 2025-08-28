# PII Detection and Masking Script

This script processes CSV files containing potential Personally Identifiable Information (PII) and masks sensitive data to ensure privacy protection.

## Project Structure

```
├── detector_siman.py         # Main PII detection and masking script
├── iscp_pii_dataset_-_Sheet1.csv    # Input dataset
└── detector_output_sriman.csv   # Generated output file with masked data
```

## Features

- Detects and masks various types of PII:
  - Phone numbers
  - Aadhar numbers
  - Passport numbers
  - UPI IDs
  - Email addresses
  - Full names
  - Physical addresses
  - IP addresses
  - Device IDs

- Implements both standalone and combinatorial PII detection
- Preserves data structure while masking sensitive information
- Handles JSON-formatted data within CSV files

## Usage

### Command Line Execution

```bash
python detector_siman.py iscp_pii_dataset_-_Sheet1.csv
```

### Input File Format
The input CSV file should contain at least two columns:
- `record_id`: Unique identifier for each record
- `data_json`: JSON-formatted string containing the data to be processed

### Output
The script generates a CSV file containing:
- `record_id`: Original record identifier
- `redacted_data_json`: JSON string with masked PII data
- `is_pii`: Boolean flag indicating if PII was detected

## Example Output
```
Starting PII detection for 'iscp_pii_dataset_-_Sheet1.csv'...
Processing complete. Output saved to 'detector_output_sriman.csv'.
```

## File Naming Convention

- **Python Script**: `detector_siman.py`
- **Output File**: `detector_output_sriman.csv`

## Requirements

- Python 3.x
- No external dependencies required (uses only standard library)

## Notes

- The script uses regular expressions for PII detection
- Implements both single-field and multi-field (combinatorial) PII detection
- Handles malformed JSON gracefully
- Preserves partial information while masking (e.g., first and last characters of phone numbers)

## Error Handling

- Gracefully handles file not found errors
- Manages malformed JSON input
- Reports processing errors without crashing

## License

This project is part of a coding assessment and should be used accordingly.
