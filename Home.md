## Welcome to the Text-Classification wiki!

# **Overview**
This project utilizes Transformer-based models to achieve two main objectives: text watermarking and discerning between human and AI-generated text using pre-trained language models.

# **Part 1: Text Watermarking with GPT-Neo**
**Objective**: Embed a watermark into generated text for content attribution and identification.

Model and Tokenizer Setup:

Utilizes the EleutherAI/gpt-neo-1.3B model and AutoTokenizer for text processing.
Watermarking Process:

Defines a watermark and prompt, tokenizes them, and combines them using a separator token.
Generates watermarked text by passing combined tokens through the model.
Output:

Converts generated token IDs back to readable text, incorporating the watermark.
# **Part 2: Human vs AI Text Detection**
**Objective**: Develop a system to classify text as either human-generated or AI-generated.

Perplexity Calculation:

Computes perplexity using a GPT-2 model to assess the coherence and likelihood of the text.
Simulated ChatGPT Responses:

Generates simulated responses to train a surrogate model, mimicking typical AI-generated text patterns.
Surrogate Model Training:

Trains a linear regression model on response lengths to detect distinctive patterns in AI-generated responses.
Burstiness Measurement:

Calculates burstiness to quantify the variability in response lengths, aiding in distinguishing between human and AI-generated text.
Classification Method:

Utilizes thresholds for perplexity and burstiness to classify text as either human or AI-generated.
Summary
This project showcases the capabilities of Transformer models, specifically GPT-Neo and GPT-2, in enhancing text watermarking techniques and developing robust systems for identifying AI-generated content. By leveraging advanced language processing capabilities, it aims to improve the understanding and manipulation of textual data in both creative and analytical contexts.