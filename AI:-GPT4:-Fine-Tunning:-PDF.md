To create a high-quality dataset for fine-tuning a language model like GPT-3, it's important to correctly preprocess and format your data. Rather than simply splitting your text into sentences, you might want to consider segmenting your text into meaningful chunks that align with your specific use case.

For instance, if you're creating a question-answering model, you could format your text into question-answer pairs. If you're creating a summarization model, you could format your text into long-text-summary pairs, and so forth.

Here's a more advanced approach using the Natural Language Toolkit (NLTK) for sentence segmentation and the Python libraries pdfminer for PDF text extraction:

```python
import json
import nltk
from pdfminer.high_level import extract_text

def extract_text_from_pdf(file_path):
    text = extract_text(file_path)
    return text

# Extract the text from the PDF
text = extract_text_from_pdf('path_to_your_file.pdf')

# Use NLTK's Punkt tokenizer for sentence splitting
nltk.download('punkt')
tokenizer = nltk.data.load('tokenizers/punkt/english.pickle')

# Split the text into sentences
sentences = tokenizer.tokenize(text)

# Generate prompt-response pairs
data = []
for i in range(len(sentences) - 1):
    data.append({
        'prompt': sentences[i],
        'response': sentences[i + 1]
    })

# Write the data to a JSON file
with open('data.json', 'w') as f:
    json.dump(data, f)
```

Remember, the quality of your fine-tuning will largely depend on the quality of your dataset. It's worth spending time to ensure that your text is correctly preprocessed and that your prompt-response pairs are meaningful and align with your specific use case.

Also, please note that fine-tuning a model like GPT-3 requires a significant amount of computational resources and is usually done on powerful servers, not on personal computers. The code above does not fine-tune the model, it merely prepares the data that could be used for fine-tuning.