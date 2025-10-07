# Customer Support Seq2Seq Chatbot

This repository contains a Jupyter notebook (`pesto_seq2seq_assignment.ipynb`) implementing a sequence-to-sequence (seq2seq) chatbot for customer support use cases. The bot is trained on a set of customer queries and support responses, enabling it to generate automated replies to common customer service questions.

## Features

- **Data Preprocessing**: Reads a CSV dataset (`Customer-Support.csv`) with customer queries and responses, tokenizes and vectorizes the text for model consumption.
- **Vocabulary Building**: Extracts unique tokens for encoder (input) and decoder (output) vocabularies.
- **Seq2Seq Model**: Implements an LSTM-based encoder-decoder architecture using Keras, with optional dropout for regularization.
- **Training**: Trains the model with categorical crossentropy loss and tracks accuracy over 500 epochs.
- **Inference**: Includes functions and a `ChatBot` class for interactive prediction, converting user input into model-ready format and generating responses.
- **Persistence**: Saves and loads the trained model using Keras' model serialization.

## File Overview

- `pesto_seq2seq_assignment.ipynb`: Main notebook containing code for data preparation, model building, training, evaluation, and chatbot interaction.
- `Customer-Support.csv`: Dataset of customer queries and responses (required for running the notebook).
- `training_model.h5`: Saved trained model (generated after training).

## Usage

1. **Dependencies**  
   Ensure you have the following Python packages installed:
   - numpy
   - pandas
   - matplotlib
   - seaborn
   - tensorflow (Keras)
   - re

   Install with:
   ```bash
   pip install numpy pandas matplotlib seaborn tensorflow
   ```

2. **Data**  
   Place the `Customer-Support.csv` file in the same directory as the notebook.

3. **Run the Notebook**  
   Open `pesto_seq2seq_assignment.ipynb` in Jupyter Notebook or JupyterLab and execute the cells sequentially.

4. **Training**  
   The model will be trained on the provided data for 500 epochs (can be adjusted). Training and validation loss/accuracy will be displayed.

5. **Chatbot Interaction**  
   Use the provided `ChatBot` class to interact with the trained model. Start a conversation by running:
   ```python
   chatbot = ChatBot()
   chatbot.start_chat()
   ```

6. **Model Saving/Loading**  
   The trained model is saved as `training_model.h5` and can be loaded for inference without retraining.

## Example Interaction

```
Hi, I'm a chatbot trained on random dialogs. Would you like to chat with me?
> Yes
How do I update my shipping preferences?
We can help with that. Can you please provide your account email so we can guide you through updating your shipping preferences?
```

## Customization

- **Dataset**: Replace or extend `Customer-Support.csv` with your own data to adapt the bot to other domains.
- **Model Architecture**: The notebook can be modified to use Bidirectional LSTM, attention mechanisms, or more advanced architectures as outlined in the commented sections.

## Limitations

- The model is trained only on the provided dataset and may not generalize to unseen queries outside its training distribution.
- For production use, consider expanding the dataset, adding preprocessing (e.g., stemming, lemmatization), and using more advanced NLP models.

## License

This project is for educational purposes. Please check dataset licensing before commercial use.

---

**Author:**  
_Mansmit (2025)_