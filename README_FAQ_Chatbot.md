# CodeAlpha FAQ Chatbot

## Project Overview

A retrieval-based FAQ chatbot built with Python and scikit-learn. It
compares a user's question with a prepared FAQ collection using TF-IDF
features and cosine similarity, then returns the answer associated with
the closest match.

## Features

-   FAQ matching with TF-IDF vectorization and cosine similarity.
-   Text preprocessing and keyword-aware question matching.
-   Similarity threshold with a fallback response when no suitable FAQ
    is found.
-   Interactive Gradio chat interface.
-   Sample question tests.
-   Export FAQ data and test results to CSV.
-   Save project outputs to Google Drive and package supporting files
    into a ZIP archive.

## Technologies

-   Python
-   scikit-learn
-   TF-IDF
-   Cosine similarity
-   Pandas
-   Gradio
-   Google Colab

## Run in Google Colab

1.  Download and open `CodeAlpha_FAQ_Chatbot.ipynb` in Google Colab.
2.  Run the notebook cells from top to bottom.
3.  Review the FAQ dataset and test questions.
4.  Run the chatbot test cell and inspect the matched answers and
    fallback behavior.
5.  Launch the Gradio interface cell.
6.  Ask questions through the chat interface.

## FAQ Data

The notebook includes example university-admissions and student-support
questions to demonstrate the chatbot. These entries are illustrative
starter content, not verified institutional policies. Before deploying
or presenting the chatbot as an official university service, replace or
validate every question and answer against current, authorized
institutional information.

## How Matching Works

1.  The user's question and FAQ questions are normalized.
2.  TF-IDF converts the text into numerical feature vectors.
3.  Cosine similarity scores the user's question against the FAQ
    questions.
4.  The chatbot returns the answer for the best match when the score
    meets the configured threshold.
5.  Otherwise, it returns a fallback message rather than presenting a
    weak match as a reliable answer.

## Project Structure

``` text
CodeAlpha_FAQ_Chatbot/
├── CodeAlpha_FAQ_Chatbot.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The notebook can generate CSV exports and a ZIP package when the
relevant cells are executed.

## Limitations

-   The chatbot can only answer questions covered by its FAQ dataset.
-   Similar wording does not guarantee that two questions have the same
    meaning.
-   The similarity threshold may need adjustment after testing with
    representative questions.
-   It does not learn new answers automatically and does not use a
    generative AI model.

## Future Improvements

-   Add a larger, verified FAQ knowledge base.
-   Include multilingual question support.
-   Add an administrator workflow for updating FAQs.
-   Evaluate matching accuracy with a labeled test set and tune the
    threshold.
