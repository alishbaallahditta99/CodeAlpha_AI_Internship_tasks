# CodeAlpha Language Translation Tool

## Project Overview

A multilingual language translation application built with Python and a
pretrained Hugging Face sequence-to-sequence model. The notebook
provides a translation function, sample tests, and a Gradio interface
for interactive use.

## Features

-   Translate text between supported languages using the configured
    NLLB-200 distilled model.
-   Select source and target languages manually.
-   Interactive Gradio user interface.
-   Run sample translations and export test results to CSV.
-   Save project outputs to Google Drive and package supporting files
    into a ZIP archive.

## Technologies

-   Python
-   Hugging Face Transformers
-   NLLB-200 distilled 600M
-   SentencePiece
-   PyTorch
-   Gradio
-   Pandas
-   Google Colab

## Run in Google Colab

1.  Download and open the project notebook:
    `CodeAlpha_Language_Translation.ipynb`.
2.  In Google Colab, select **Runtime → Change runtime type** and choose
    a GPU if one is available.
3.  Run the notebook cells in order.
4.  Wait for the model and tokenizer to load.
5.  Select the source and target languages, enter text, and run a
    translation.
6.  Launch the Gradio interface cell to use the application
    interactively.

## Model and Usage Notes

The notebook uses `facebook/nllb-200-distilled-600M`. Review the model
card and its **CC-BY-NC-4.0** license before use. This model is intended
for non-commercial use under that license; check the current model terms
before any other use.

Translation quality can vary by language pair, text length, domain, and
writing style. Review important translations before relying on them.

## Project Structure

``` text
CodeAlpha_LanguageTranslationTool/
├── CodeAlpha_Language_Translation.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The notebook can also generate test-result files and a ZIP package when
the corresponding export cells are run.

## Limitations

-   Only language codes configured in the notebook are available in the
    interface.
-   The model is large and may require a GPU or substantial RAM; CPU
    inference can be slow.
-   The notebook requires an internet connection to download the model
    the first time.
-   This is an educational demonstration, not a certified translation
    service.

## Acknowledgements

The translation model is provided through the Hugging Face ecosystem.
See the model card for details, intended use, and license.
