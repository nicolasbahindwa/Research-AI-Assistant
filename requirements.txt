# Enhanced Research AI Assistant 🤖

![Python](https://img.shields.io/badge/python-v3.11+-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-✅-green.svg)
![LangGraph](https://img.shields.io/badge/LangGraph-✅-purple.svg)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-FF6384?style=flat&logo=chart.js&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green.svg)

> **Advanced AI Research Assistant with Multi-Provider Search, and Interactive Data Visualization**

research assistant built with LangGraph that combines web search capabilities, intelligent query processing, and dynamic answer generation. Features an interactive React frontend functionality, data visualization, and human-in-the-loop feedback mechanisms.

## 🚀 Features

### Backend (Python + LangGraph)
- **Multi-Provider Search Engine**: Integrates Tavily (current info), Wikipedia (facts), and DuckDuckGo (general web)
- **Intelligent Query Classification**: Advanced prompt engineering for optimal search strategy selection
- **Dynamic Language Support**: Universal language protocol supporting any language the LLM understands
- **Streaming Responses**: Real-time answer generation with resumable streams
- **Human-in-the-Loop**: Interactive clarification requests when information is insufficient
- **Smart Tool Selection**: LLM automatically chooses between current info search vs comprehensive research

### Frontend (React + TypeScript)
- **Interactive Data Visualization**: Automatic chart generation from structured data
- **Message Versioning**: Edit and resend messages with conversation branching
- **Resume Generation**: Continue incomplete responses from where they stopped
- **Real-time Streaming**: Live display of search activities and answer generation
- **Responsive Design**: Modern, accessible interface

### Data Visualization Engine
- **Automatic Chart Detection**: Intelligent detection of visualizable data patterns
- **Multi-Chart Support**: Bar charts, line charts, pie charts, area charts, and scatter plots
- **Multi-Series Data**: Support for comparative data visualization (US vs EU trends, etc.)
- **Interactive Tables**: Sortable, filterable data tables with export capabilities
- **Streaming-Safe Parsing**: Robust handling of incomplete data during live streaming

## 🏗️ Architecture

### Backend Components
- **LangGraph Orchestrator**: State-based conversation flow management
- **Search Manager**: Multi-provider search abstraction layer  
- **LLM Manager**: Provider-agnostic language model interface
- **Query Processor**: Advanced query analysis and optimization
- **Answer Generator**: Context-aware response synthesis with visualization detection

### Frontend Components
- **Chat Interface**: Real-time messaging with typing indicators
- **Content Renderer**: Markdown parsing with embedded visualizations
- **Chart Engine**: Recharts-based data visualization
- **Stream Manager**: WebSocket-based real-time updates

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.11+
- Node.js 18+
- npm or yarn

### Backend Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/enhanced-research-ai.git
cd enhanced-research-ai
```

2. **Install Python dependencies**
```bash
pip install -r requirements.txt
```

3. **Environment configuration**
```bash
cp .env.example .env
# Edit .env with your API keys
```

Required environment variables:
```bash
# LLM Provider Keys
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key

# Search Provider Keys  
TAVILY_API_KEY=your_tavily_key
SERP_API_KEY=your_serp_key

# Application Settings
PORT=2024
LOG_LEVEL=INFO
```

4. **Start the backend server**
```bash
python -m uvicorn main:app --host 0.0.0.0 --port 2024 --reload
```

### Frontend Setup

1. **Navigate to frontend directory**
```bash
cd frontend
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Start the development server**
```bash
npm run dev
# or
yarn dev
```

4. **Access the application**
Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📡 API Configuration

The backend exposes a LangGraph-compatible streaming API:

- **Base URL**: `http://localhost:2024`
- **Stream Endpoint**: `/threads/{thread_id}/runs/stream`
- **Assistant ID**: `orchestrator`

### Example API Usage
```javascript
const response = await fetch('http://localhost:2024/threads/runs/stream', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    assistant_id: 'orchestrator',
    input: {
      messages: [{ type: "human", content: "Your query here" }],
      streamResumable: true
    }
  })
});
```

## 🔧 Key Technologies

### Backend Stack
- **LangGraph**: Conversation state management and tool orchestration
- **LangChain**: LLM abstraction and tool integration
- **FastAPI**: High-performance async web framework
- **Pydantic**: Data validation and settings management
- **AsyncIO**: Concurrent request handling

### Frontend Stack
- **React 18**: Modern component-based UI library
- **TypeScript**: Type-safe JavaScript development
- **Recharts**: Responsive data visualization library
- **Tailwind CSS**: Utility-first styling framework
- **Lucide Icons**: Modern icon library

### Search Providers
- **Tavily**: Real-time news and current information
- **Wikipedia**: Factual and encyclopedic content
- **DuckDuckGo**: General web search with privacy focus
- **Custom Multi-Search**: Intelligent provider selection

## 🎯 Usage Examples

### Research Query
```
"Compare US vs EU employment rates from 2020-2024"
```
**Result**: Comprehensive analysis with interactive line chart showing trends

### Current Information
```
"Latest developments in AI regulation this week"
```
**Result**: Up-to-date news summary from multiple sources

### Data Analysis
```
"Market share breakdown of social media platforms 2024"
```
**Result**: Interactive pie chart with detailed breakdown table

## 🔮 Advanced Features

### Answer Carousel
- Generate multiple versions of the same answer
- Navigate between different approaches or perspectives
- Resume incomplete generations
- Compare different reasoning paths

### Human-in-the-Loop
- Automatic clarification requests for ambiguous queries
- Interactive feedback collection
- Query refinement and reprocessing
- Context preservation across interactions

### Visualization Intelligence
- Automatic detection of visualizable data patterns
- Support for time series, comparisons, and distributions
- Multi-series data handling for complex comparisons
- Responsive charts that adapt to data structure

## 🤝 Contributing

We welcome contributions! This project is open for forking and improvement.

### How to Contribute
1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**: Implement your improvements
4. **Add tests**: Ensure your code is well-tested
5. **Commit changes**: `git commit -m 'Add amazing feature'`
6. **Push to branch**: `git push origin feature/amazing-feature`
7. **Submit a Pull Request**

### Areas for Improvement
- **Additional Search Providers**: Integrate more specialized search APIs
- **Enhanced Visualizations**: Add support for more chart types
- **Mobile Optimization**: Improve mobile responsiveness
- **Voice Interface**: Add speech-to-text and text-to-speech
- **Export Capabilities**: PDF/Word export for research reports
- **Collaboration Features**: Multi-user research sessions

## 📝 Project Structure

```
enhanced-research-ai/
├── backend/
│   ├── core/
│   │   ├── llm_manager.py      # LLM abstraction layer
│   │   └── search_manager.py   # Multi-provider search
│   ├── agents/
│   │   └── orchestrator.py     # Main LangGraph agent
│   ├── tools/
│   │   └── search_tools.py     # Search tool implementations
│   └── main.py                 # FastAPI server
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── EnhancedLangGraphChatApp.tsx
│   │   │   └── renders/
│   │   │       └── genericRenderer.tsx
│   │   └── App.tsx
│   └── package.json
├── requirements.txt
├── .env.example
└── README.md
```

## 🐛 Troubleshooting

### Common Issues

**Backend fails to start**
- Check your API keys in `.env`
- Verify Python version (3.11+ required)
- Install missing dependencies: `pip install -r requirements.txt`

**Frontend connection errors**
- Ensure backend is running on port 2024
- Check for CORS issues in browser console
- Verify WebSocket connections are allowed

**Charts not rendering**
- Check browser console for JavaScript errors
- Ensure data format matches expected schema
- Verify Recharts dependency installation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **LangChain/LangGraph Team**: For the excellent framework
- **Recharts Contributors**: For the visualization library
- **Search Provider APIs**: Tavily, Wikipedia, DuckDuckGo for data access
- **Open Source Community**: For inspiration and best practices

---

**Ready to enhance your research capabilities?** Fork this project and build something amazing! 🚀

For questions, issues, or feature requests, please open an issue on GitHub.