# 📚 Semantic Book Recommender

An interactive book recommender system powered by **LangChain**, **HuggingFace embeddings**, **FAISS**, and **Gradio**.  
Users can input a description of a book, select a category, and choose an emotional tone to get personalized book recommendations.

---

## 🚀 Features

- Semantic search with **sentence-transformers/all-MiniLM-L6-v2** embeddings.
- Fast vector similarity search using **FAISS**.
- Interactive web dashboard built with **Gradio**.
- Filter recommendations by:
  - **Category** (e.g., Fiction, Nonfiction, etc.)
  - **Emotional tone** (Happy, Sad, Suspenseful, Angry, Surprising).
- Displays book cover thumbnails with titles, authors, and short descriptions.

---

## 📂 Project Structure

```
├── books_with_emotions.csv     # Dataset of books with metadata + emotion scores
├── tagged_description.txt      # Book ISBNs with tagged descriptions
├── gradio-dashboard.py         # Main dashboard code
├── cover-not-found.jpg         # Fallback image for missing covers
├── requirements.txt            # Python dependencies
└── README.md                   # Documentation
```

---

## 🛠 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/semantic-book-recommender.git
cd semantic-book-recommender
```

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate   # On Linux/Mac
.venv\Scripts\activate      # On Windows

pip install -r requirements.txt
```

---

## ▶️ Usage

Run the Gradio dashboard:

```bash
python gradio-dashboard.py
```

You will see an output like:

```
Running on local URL:  http://127.0.0.1:7860
```

Open the link in your browser to access the app.

---

## 📊 Example

1. Enter: *"A story about forgiveness"*
2. Select category: *Fiction*
3. Select tone: *Happy*

➡️ The dashboard will return up to 16 recommended books with covers and short descriptions.

---

## 📦 Dependencies

- Python 3.9+
- LangChain
- HuggingFace Transformers
- FAISS
- Gradio
- Pandas, NumPy, python-dotenv

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

Your Name - [@yourusername](https://twitter.com/yourusername) - email@example.com

Project Link: [https://github.com/yourusername/semantic-book-recommender](https://github.com/yourusername/semantic-book-recommender)