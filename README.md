# Text Summarization Tool

A comprehensive Python-based text summarization tool that uses multiple natural language processing techniques to generate concise summaries from lengthy articles and documents.

## Features

- **Multiple Summarization Methods**:
  - Frequency-based summarization
  - TF-IDF based summarization
  - Position-based summarization
  - Sentiment-aware summarization

- **Advanced Analysis**:
  - Key phrase extraction
  - Text statistics and readability scores
  - Sentiment analysis
  - Comprehensive reporting

- **Batch Processing**:
  - Process multiple text files simultaneously
  - Generate comparative summaries
  - Export results in multiple formats

## Installation

1. Install required dependencies:
\`\`\`bash
pip install -r requirements.txt
\`\`\`

2. Download NLTK data (will be done automatically on first run):
```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
