# Here are your Instructions
# InvestSight - Local Development Setup

> AI-Powered Investment Analysis Platform - Local Development Guide

## 🛠 Local Setup Instructions

### Prerequisites

- **Node.js** (v18+ recommended)
- **Python** (v3.11+ recommended) 
- **MongoDB** (v6.0+)
- **Yarn** package manager

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd investsight-platform
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

**Create `.env` file in `/backend` directory:**
```env
MONGO_URL="mongodb://localhost:27017"
DB_NAME="investsight_db"
CORS_ORIGINS="*"
GEMINI_KEY ="*'
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory (from root)
cd frontend

# Install dependencies
yarn install
```

**Create `.env` file in `/frontend` directory:**
```env
REACT_APP_BACKEND_URL=http://localhost:8001
WDS_SOCKET_PORT=443
```

### 4. Database Setup

**Option A: Local MongoDB**
```bash
# Install MongoDB locally
# Ubuntu/Debian:
sudo apt-get install -y mongodb

# macOS:
brew install mongodb-community

# Start MongoDB service
sudo systemctl start mongod  # Linux
brew services start mongodb-community  # macOS
```

**Option B: MongoDB with Docker**
```bash
docker run -d -p 27017:27017 --name mongodb mongo:6.0
```

### 5. Run the Application

**Terminal 1 - Start Backend:**
```bash
cd backend
source venv/bin/activate  # Activate virtual environment
python -m uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

**Terminal 2 - Start Frontend:**
```bash
cd frontend
yarn start
```

### 6. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8001
- **API Documentation**: http://localhost:8001/docs

## 🔧 Configuration Files

### Backend Requirements (`/backend/requirements.txt`)
```
fastapi==0.110.1
uvicorn==0.25.0
pymongo==4.5.0
motor==3.3.1
python-multipart>=0.0.9
aiofiles>=24.1.0
emergentintegrations
PyPDF2>=3.0.1
python-pptx>=1.0.2
pillow>=11.3.0
python-dotenv>=1.0.1
pydantic>=2.6.4
```

### Frontend Dependencies (`/frontend/package.json`)
Key dependencies:
- React 19
- React Router DOM
- Axios for API calls
- React Dropzone for file uploads
- Shadcn/UI components
- Tailwind CSS

## 🧪 Test the Setup

### 1. Test Backend API
```bash
curl http://localhost:8001/api/
# Should return: {"message": "InvestSight API - AI Investment Analysis Platform"}
```

### 2. Test Frontend
- Navigate to http://localhost:3000
- Should see the InvestSight landing page
- Click "Start Analysis" to go to upload page

### 3. Test Full Workflow
1. Go to http://localhost:3000/analyze
2. Enter company name and founder name
3. Upload a test document (PDF, PPT, etc.)
4. Click "Start AI Analysis"
5. Wait for analysis completion
6. Review results in tabbed interface

## 🚨 Troubleshooting

### Common Issues

**1. MongoDB Connection Error**
```bash
# Check if MongoDB is running
sudo systemctl status mongod  # Linux
brew services list | grep mongodb  # macOS

# Start MongoDB if not running
sudo systemctl start mongod  # Linux
brew services start mongodb-community  # macOS
```

**2. Python Dependencies Error**
```bash
# Make sure virtual environment is activated
source venv/bin/activate

# Upgrade pip and reinstall
pip install --upgrade pip
pip install -r requirements.txt
```

**3. Node Modules Error**
```bash
# Clear node modules and reinstall
rm -rf node_modules package-lock.json
yarn install
```

**4. Port Already in Use**
```bash
# Kill processes on ports 3000 and 8001
sudo lsof -ti:3000 | xargs kill -9
sudo lsof -ti:8001 | xargs kill -9
```

### Environment Variables Issues

**Backend `.env` must include:**
- `MONGO_URL` - MongoDB connection string
- `DB_NAME` - Database name
- `EMERGENT_LLM_KEY` - AI integration key

**Frontend `.env` must include:**
- `REACT_APP_BACKEND_URL` - Backend API URL

## 📁 Project Structure

```
/investsight-platform/
├── backend/                 # FastAPI backend
│   ├── server.py           # Main FastAPI application
│   ├── requirements.txt    # Python dependencies
│   └── .env               # Backend environment variables
├── frontend/               # React frontend
│   ├── src/               # React source code
│   │   ├── App.js         # Main React component
│   │   ├── App.css        # Styles
│   │   └── components/ui/ # Shadcn UI components
│   ├── package.json       # Node dependencies
│   └── .env              # Frontend environment variables
├── uploads/               # Document upload directory (created automatically)
└── README.md             # This file
```

## 🎯 Key Features to Test

1. **Document Upload**: Drag & drop multiple file types
2. **AI Analysis**: Document processing with Gemini AI
3. **Interview Questions**: GPT-4o generated question categories
4. **Results Interface**: Tabbed view with analysis details
5. **Error Handling**: Graceful fallbacks for AI processing issues

## 🔑 Getting Emergent LLM Key

The platform uses Emergent LLM integration. The key `sk-emergent-81f85F331B77eBe8aE` is included for development/testing purposes. For production, you may want to:

1. Get your own Emergent LLM key
2. Or configure individual AI provider keys (OpenAI, Anthropic, Google)

## 📞 Support

If you encounter issues during local setup:

1. Check that all prerequisites are installed
2. Verify environment variables are set correctly
3. Ensure MongoDB is running and accessible
4. Check console logs for specific error messages

**Happy coding! 🚀**



python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt



backend: uvicorn server:app --host 0.0.0.0 --port 8002 --reload\\\

frntend yarn start
