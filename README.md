#  QuizCraft AI - Intelligent Adaptive MCQ Test Generator

> **Transform any document into an intelligent, adaptive learning experience**

QuizCraft AI is a cutting-edge educational platform that uses artificial intelligence to create personalized multiple-choice question (MCQ) tests from your documents. It's not just another quiz app – it's an intelligent learning companion that adapts to your performance in real-time, making learning more effective and engaging.

##  What Makes QuizCraft AI Special?

###  **Adaptive Intelligence**
- **Smart Difficulty Adjustment**: The system automatically adjusts question difficulty based on your performance
- **Performance-Based Learning**: Start with medium difficulty, then progress to harder questions as you excel
- **Personalized Experience**: Every test session is unique and tailored to your learning pace

###  **AI-Powered Question Generation**
- **Context-Aware Questions**: AI understands your document content and generates relevant questions
- **No Repetition**: Intelligent algorithms ensure you never see the same question twice
- **Quality Assurance**: Built-in fallback systems ensure you always get meaningful questions

###  **Document Intelligence**
- **Multi-Format Support**: Upload PDFs, Word documents, or text files
- **Semantic Understanding**: Advanced vector embeddings help the AI understand document context
- **Smart Chunking**: Intelligent text processing for optimal question generation

##  How It Works

### 1. **Upload Your Document**
- Simply drag and drop or select your PDF, DOCX, or TXT file
- The system processes and analyzes your content using advanced AI

### 2. **Start Your Adaptive Test**
- Begin with 10 questions at medium difficulty
- Answer questions at your own pace with a 10-minute timer per batch

### 3. **Watch the Magic Happen**
- **Score 80%+**: Difficulty increases to challenge you further
- **Score 60-79%**: Difficulty stays at a comfortable level
- **Score below 40%**: Difficulty decreases to help you build confidence

### 4. **Continue Learning**
- Take additional question batches to deepen your understanding
- Track your progress and see how you're improving
- End when you're ready and review your complete performance

## 🛠️ Technology Stack

### **Backend (Python/FastAPI)**
- **FastAPI**: Modern, fast web framework for building APIs
- **LangGraph**: Advanced workflow orchestration for intelligent test generation
- **Google Gemini AI**: State-of-the-art language model for question generation
- **ChromaDB**: Vector database for semantic document storage and retrieval
- **SQLAlchemy**: Robust database management for test sessions and results

### **Frontend (React.js)**
- **Modern UI/UX**: Clean, intuitive interface designed for optimal learning
- **Real-time Updates**: Live progress tracking and performance feedback
- **Responsive Design**: Works seamlessly on desktop and mobile devices

### **AI & Machine Learning**
- **RAG (Retrieval-Augmented Generation)**: Combines document retrieval with AI generation
- **Vector Embeddings**: Semantic understanding of document content
- **Adaptive Algorithms**: Intelligent difficulty adjustment based on performance

##  Project Structure

```
QuizCraft-AI/
├── backend/                 # Python FastAPI backend
│   ├── app/
│   │   ├── api/            # REST API endpoints
│   │   ├── graph/          # LangGraph workflow orchestration
│   │   ├── models/         # Database models and schemas
│   │   ├── services/       # Core business logic
│   │   └── main.py         # FastAPI application entry point
│   ├── chroma_db/          # Vector database storage
│   └── requirements.txt    # Python dependencies
├── frontend/               # React.js frontend
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── services/       # API integration
│   │   └── App.jsx         # Main application component
│   └── package.json        # Node.js dependencies
└── README.md               # This file
```

##  Getting Started

### Prerequisites
- Python 3.8+ 
- Node.js 16+
- Google Gemini AI API key
- Modern web browser

### Backend Setup
1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the backend directory:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   CHROMA_PERSIST_DIRECTORY=./chroma_db
   DATABASE_URL=sqlite:///./mcq_app.db
   ```

4. **Run the backend server**
   ```bash
   python -m app.main
   ```
   The API will be available at `http://localhost:8000`

### Frontend Setup
1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install Node.js dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```
   The app will open at `http://localhost:3000`

##  How to Use

### **Step 1: Upload Your Document**
- Click "Choose File" and select your document (PDF, DOCX, or TXT)
- Click "Upload Document" to process your file
- Wait for the AI to analyze your content

### **Step 2: Take Your Test**
- Review the document information
- Start answering the 10 questions in your first batch
- Use the navigation to move between questions
- Submit your answers when ready

### **Step 3: Review & Continue**
- See your performance score and difficulty level
- Choose to continue with more questions or end the test
- Watch as the difficulty adapts to your performance
- Track your progress across multiple question batches

### **Step 4: Complete & Analyze**
- End your test when you're satisfied
- Review your complete performance summary
- Start a new test with the same or different document

##  Configuration Options

### **Difficulty Adjustment Thresholds**
- **Score 80%+**: Difficulty increases (Easy → Medium → Hard)
- **Score 60-79%**: Difficulty remains stable
- **Score below 40%**: Difficulty decreases to build confidence

### **Test Parameters**
- **Questions per batch**: 10 questions (configurable)
- **Time limit**: 10 minutes per batch
- **Question types**: Multiple choice with 4 options (A, B, C, D)

### **Supported File Formats**
- **PDF**: Portable Document Format
- **DOCX**: Microsoft Word documents
- **TXT**: Plain text files

##  Use Cases

### **Education & Training**
- **Teachers**: Create tests from course materials and textbooks
- **Students**: Practice with study materials and assess understanding
- **Corporate Training**: Generate assessments from training documents
- **Self-Study**: Transform any document into a learning tool

### **Content Assessment**
- **Researchers**: Test comprehension of research papers
- **Professionals**: Assess knowledge from technical documentation
- **Book Clubs**: Create discussion questions from reading materials
- **Language Learning**: Generate vocabulary and comprehension tests

##  Features in Detail

### **Intelligent Question Generation**
- **Context-Aware**: Questions are generated based on actual document content
- **Difficulty Scaling**: Questions match the current difficulty level
- **Variety**: Multiple question types and approaches to test different aspects
- **Relevance**: All questions are directly related to your uploaded content

### **Performance Analytics**
- **Real-time Scoring**: Immediate feedback on your performance
- **Progress Tracking**: Monitor improvement across multiple test sessions
- **Difficulty Progression**: Visual representation of your learning journey
- **Performance Insights**: Understand your strengths and areas for improvement

### **User Experience**
- **Intuitive Interface**: Clean, modern design that's easy to navigate
- **Responsive Design**: Works perfectly on all devices and screen sizes
- **Progress Indicators**: Clear visual feedback on test progress
- **Error Handling**: Graceful error handling with helpful messages

## 🚧 Development Status

This project is actively developed and includes:
-  **Core Functionality**: Document upload, AI question generation, adaptive testing
-  **Backend API**: Complete REST API with FastAPI
-  **Frontend Interface**: Modern React.js user interface
-  **AI Integration**: Google Gemini AI for intelligent question generation
-  **Vector Database**: ChromaDB for semantic document storage
-  **Adaptive Learning**: Intelligent difficulty adjustment algorithms

##  Contributing

We welcome contributions! Here are some areas where you can help:
- **Bug Reports**: Help us identify and fix issues
- **Feature Requests**: Suggest new features and improvements
- **Code Contributions**: Submit pull requests for enhancements
- **Documentation**: Help improve our documentation and guides
- **Testing**: Test the application and provide feedback



##  Acknowledgments

- **Google Gemini AI** for providing the language model capabilities
- **LangGraph** for workflow orchestration tools
- **ChromaDB** for vector database technology
- **FastAPI** for the modern Python web framework
- **React.js** for the frontend framework

##  Support & Contact

If you have questions, need help, or want to contribute:
- **Issues**: Use the GitHub issues page
- **Discussions**: Join our community discussions
- **Email**: [Your contact information]

---

**Ready to transform your learning experience?** 

Upload your first document and discover how AI can make learning more intelligent, adaptive, and engaging!
