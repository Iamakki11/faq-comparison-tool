# FAQ Comparison Tool

A comprehensive tool for comparing Green Dot FAQ data across multiple sources (CSV, REST API, and web scraping).

## Overview

This tool compares FAQ content from:
1. **CSV File** (`CoP.csv`) - FAQ questions and answers
2. **REST API Response** (`api_response.json`) - Structured FAQ data with metadata
3. **Web Scraping** - Live data from greendot.com

## Features

- 📊 **Data Comparison**: Identify discrepancies between sources
- 🔍 **Content Analysis**: Compare questions, answers, categories
- 📈 **HTML Normalization**: Clean and compare HTML content
- 🌐 **Web Scraping**: Extract live FAQ data from website
- 📋 **Reporting**: Generate detailed CSV, HTML, and text reports
- 📝 **Logging**: Track all operations with detailed logs

## Project Structure

```
faq-comparison-tool/
├── README.md
├── requirements.txt
├── config.py              # Configuration settings
├── data/
│   ├── CoP.csv           # Input CSV file
│   └── api_response.json # API response data
├── src/
│   ├── __init__.py
│   ├── csv_handler.py    # CSV parsing and validation
│   ├── api_handler.py    # API response processing
│   ├── scraper.py        # Web scraping logic
│   ├── comparator.py     # Comparison engine
│   └── reporter.py       # Report generation
├── tests/
│   └── test_comparison.py
└── reports/
    ├── comparison_results.csv
    ├── dashboard.html
    └── summary.txt
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Iamakki11/faq-comparison-tool.git
cd faq-comparison-tool
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Place input files in the `data/` directory:
   - `CoP.csv`
   - `api_response.json`

## Usage

### Basic Comparison

```bash
python main.py
```

### Generate Reports

```bash
python main.py --reports all
```

### Specific Comparisons

```bash
# Compare CSV vs API
python main.py --compare csv-api

# Compare CSV vs Web
python main.py --compare csv-web

# Compare all sources
python main.py --compare all
```

## Data Sources

### CSV Format (CoP.csv)
- FAQ Question
- FAQ Answer
- Category
- Sub Category
- Topic
- FAQ Links
- Meta Title
- Meta Description

### API Response (api_response.json)
- JSON array of FAQ objects
- Fields: path, question, answer, URL, category, subcategory, etc.
- Includes metadata and structural information

### Web Source
- Live data from greendot.com
- Extracted via BeautifulSoup
- Includes HTML structure and metadata

## Comparison Reports

### CSV Report (`comparison_results.csv`)
- Source 1 vs Source 2 comparison
- Difference type (question, answer, category, etc.)
- Severity level (critical, warning, info)
- Suggested resolution

### HTML Dashboard (`dashboard.html`)
- Visual comparison summary
- Statistics and charts
- Detailed discrepancy list
- Interactive filtering

### Text Summary (`summary.txt`)
- Overview of findings
- Statistics
- Recommendations
- Detailed issue list

## Configuration

Edit `config.py` to customize:
- File paths
- Comparison mode (strict/lenient)
- HTML normalization settings
- Logging level
- Web scraping settings

## FAQ Discrepancy Types

1. **Missing FAQs**: Present in one source but not another
2. **Content Mismatch**: Same question with different answers
3. **Category Mismatch**: FAQ in different categories
4. **Metadata Mismatch**: Different titles/descriptions
5. **Link Mismatch**: Different URLs or missing links
6. **HTML Formatting**: Differences in HTML structure

## Key Findings from CSV vs API

The API response contains **significantly more structured data** than the CSV:

| Aspect | CSV | API |
|--------|-----|-----|
| Total FAQs | Base set | Extended set with metadata |
| Fields | 8 columns | 10+ fields per FAQ |
| Category Info | Limited | Full hierarchical structure |
| Tags | None | Pre/post-login tags |
| Metadata | Basic | Complete (title, description, etc.) |
| HTML Content | Text | Parsed and formatted |

## Technology Stack

- **Python 3.8+**
- **pandas**: Data manipulation and CSV handling
- **requests**: HTTP requests
- **BeautifulSoup4**: Web scraping
- **lxml**: HTML/XML parsing

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - see LICENSE file for details

## Contact

For questions or issues, please open a GitHub issue.
