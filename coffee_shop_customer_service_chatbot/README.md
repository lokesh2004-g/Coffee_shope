# ☕ Coffee Shop Customer Service AI Chatbot

An AI-powered coffee shop customer service chatbot built using Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), Multi-Agent Systems, and React Native.

The application provides intelligent customer support, conversational ordering, personalized product recommendations, and detailed menu information through an interactive mobile application.

## 🏷️ Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Llama_3.1-blue?style=for-the-badge)
![RAG](https://img.shields.io/badge/AI-RAG-purple?style=for-the-badge)
![Pinecone](https://img.shields.io/badge/Vector_DB-Pinecone-green?style=for-the-badge)
![RunPod](https://img.shields.io/badge/Cloud-RunPod-673AB7?style=for-the-badge)

## 📌 Project Overview

The Coffee Shop Customer Service AI Chatbot is designed to enhance the customer experience by integrating Artificial Intelligence into a modern coffee shop mobile application.

The system uses specialized AI agents to understand customer intent, process orders, retrieve product information, and recommend complementary products.

It combines conversational AI, machine learning, cloud deployment, and mobile application development into an end-to-end solution.

## ✨ Key Features

- AI-powered customer service chatbot.
- Real-time conversational order management.
- Intelligent menu and product information retrieval.
- RAG-based question answering.
- Personalized product recommendations.
- Market Basket Analysis recommendation engine.
- Multi-agent architecture for efficient query processing.
- Guard Agent for filtering irrelevant and inappropriate queries.
- Interactive React Native mobile application.
- Firebase integration for product data management.
- Cloud-based LLM and API deployment using RunPod.
- Pinecone vector database integration.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend and AI agent development |
| React Native | Mobile application development |
| TypeScript | Frontend programming |
| Expo | Mobile application framework |
| Llama 3.1 8B Instruct | Large Language Model |
| Prompt Engineering | Controlling AI responses |
| RAG | Knowledge retrieval and generation |
| Pinecone | Vector database |
| Firebase | Product and application data |
| RunPod | Cloud deployment |
| Market Basket Analysis | Recommendation engine |
| Jupyter Notebook | Data analysis and model development |
| Git & GitHub | Version control |

## 🧠 Chatbot Agent Architecture

![Chatbot Architecture](./images/chatbot_agent_architecture.jpg)

The system follows a modular multi-agent architecture, where each specialized agent performs a specific task.

### 1. 🛡️ Guard Agent

The Guard Agent acts as the first layer of protection.

- Validates incoming customer queries.
- Blocks irrelevant and inappropriate conversations.
- Ensures interactions remain focused on coffee shop services.

### 2. 🔀 Classification Agent

The Classification Agent identifies customer intent and routes requests to the appropriate agent.

- Classifies user messages.
- Identifies order-related queries.
- Detects product information requests.
- Routes customer requests efficiently.

### 3. 🛒 Order Taking Agent

The Order Taking Agent manages the customer ordering process.

- Accepts customer orders through natural language.
- Captures product selections and preferences.
- Maintains structured order information.
- Guides customers through the ordering process.
- Integrates with the Recommendation Agent.

### 4. 🔍 Details Agent (RAG)

The Details Agent uses Retrieval-Augmented Generation to provide relevant product information.

- Retrieves information from the Pinecone vector database.
- Answers menu-related questions.
- Provides ingredients and allergen information.
- Generates context-aware responses using the LLM.

### 5. 🎯 Recommendation Agent

The Recommendation Agent provides personalized product suggestions using Market Basket Analysis.

- Analyzes customer purchasing patterns.
- Identifies frequently purchased product combinations.
- Recommends complementary products.
- Supports product discovery and upselling.

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[Customer Query] --> B[Guard Agent]
    B --> C{Valid Query?}
    C -->|No| D[Reject Query]
    C -->|Yes| E[Classification Agent]
    E --> F[Order Taking Agent]
    E --> G[Details Agent]
    E --> H[Recommendation Agent]
    F --> H
    G --> I[Pinecone Vector Database]
    H --> J[Recommendation Engine]
    F --> K[Chatbot Response]
    I --> K
    J --> K
    K --> L[React Native Application]
```

1. The customer submits a query through the mobile application.
2. The Guard Agent validates the incoming message.
3. The Classification Agent identifies the customer's intent.
4. The query is routed to the appropriate specialized agent.
5. The selected agent processes the request.
6. The chatbot generates a relevant response.
7. The response is displayed in the mobile application.

## 📱 Mobile Application

![Coffee Shop Mobile Application](./images/mobile_app.png)

The mobile application is developed using React Native and Expo, providing an interactive and user-friendly coffee shop experience.

### Application Screens

- **Landing Page:** Welcoming interface for customers.
- **Home Page:** Displays products and coffee categories.
- **Product Details Page:** Provides detailed product information.
- **Cart Page:** Allows customers to manage their orders.
- **Chatbot Page:** Enables real-time AI-powered conversations.

### Chatbot Capabilities

Customers can interact with the chatbot using natural language.

Example queries:

- "I would like to order a cappuccino."
- "What ingredients are in a latte?"
- "Do you have dairy-free products?"
- "What goes well with an espresso?"
- "Can you recommend something sweet?"

## 📊 Recommendation Engine

The recommendation engine uses Market Basket Analysis to identify relationships between products based on historical coffee shop transaction data.

It helps the system understand customer purchasing patterns and recommend complementary products.

### Benefits

- Personalized product recommendations.
- Improved customer experience.
- Intelligent product suggestions.
- Increased upselling opportunities.
- Data-driven product discovery.

## 🔍 Retrieval-Augmented Generation (RAG)

The RAG system enables the chatbot to retrieve relevant coffee shop information before generating a response.

### RAG Workflow

1. Collect and prepare product information.
2. Generate vector embeddings.
3. Store embeddings in Pinecone.
4. Retrieve relevant information based on customer queries.
5. Provide retrieved context to the LLM.
6. Generate context-aware responses.

This approach helps improve response accuracy and reduce irrelevant AI-generated information.

## 📂 Project Structure

```text
Coffee_shope/
│
└── coffee_shop_customer_service_chatbot/
    │
    ├── coffee_shop_app/
    │   ├── app/
    │   ├── app-example/
    │   ├── assets/
    │   ├── components/
    │   ├── config/
    │   ├── constants/
    │   ├── hooks/
    │   ├── scripts/
    │   ├── services/
    │   ├── types/
    │   ├── app.json
    │   ├── package.json
    │   ├── package-lock.json
    │   ├── tsconfig.json
    │   └── README.md
    │
    ├── python_code/
    │   ├── API/
    │   ├── dataset/
    │   ├── products/
    │   ├── build_vector_database.ipynb
    │   ├── firebase_uploader.ipynb
    │   └── recommendation_engine_training.ipynb
    │
    ├── images/
    ├── .gitignore
    └── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed or configured:

- Python
- Node.js
- npm
- Git
- Expo Go
- RunPod account
- Pinecone account
- Firebase project

### 1. Clone the Repository

```bash
git clone https://github.com/lokesh2004-g/Coffee_shope.git
```

Navigate to the project directory:

```bash
cd Coffee_shope/coffee_shop_customer_service_chatbot
```

### 2. Frontend Setup

Navigate to the React Native application:

```bash
cd coffee_shop_app
```

Install the required dependencies:

```bash
npm install
```

Start the Expo development server:

```bash
npx expo start
```

Scan the QR code using Expo Go or open the application using a compatible mobile emulator.

### 3. Backend Setup

Navigate to the Python backend directory:

```bash
cd ../python_code
```

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment on Linux:

```bash
source .venv/bin/activate
```

Follow the backend-specific documentation to install dependencies, configure the AI agents, and deploy the chatbot API.

### 4. Configure External Services

Configure the required services:

- RunPod LLM endpoint
- RunPod chatbot API endpoint
- Pinecone vector database
- Firebase database

The application requires valid service credentials and API endpoints to function completely.

### 5. RunPod Endpoint

The OpenAI-compatible RunPod endpoint follows this format:

```text
https://api.runpod.ai/v2/YOUR_ENDPOINT_ID/openai/v1
```

Replace `YOUR_ENDPOINT_ID` with your actual RunPod endpoint ID.

## 🔐 Security

Never upload private credentials or API keys to GitHub.

Keep sensitive configuration values in local environment variables or securely managed configuration files.

Exclude sensitive and unnecessary files using `.gitignore`, including:

```text
.env
.env.local
node_modules/
.venv/
venv/
__pycache__/
*.pyc
.expo/
```

Review all project files and notebooks for hardcoded credentials before publishing.

## 🎓 Learning Outcomes

Through this tutorial-based project, I gained practical experience in:

- Artificial Intelligence and Large Language Models.
- Prompt Engineering techniques.
- Retrieval-Augmented Generation.
- Multi-Agent AI architecture.
- Vector databases and embeddings.
- Machine learning recommendation systems.
- Market Basket Analysis.
- API integration and cloud deployment.
- Firebase database integration.
- React Native mobile application development.
- Git and GitHub version control.
- End-to-end AI application development.

## 🌐 Use Cases

- AI-powered coffee shop customer service.
- Smart restaurant ordering applications.
- Conversational commerce.
- Automated customer support.
- Intelligent recommendation systems.
- AI-powered retail applications.
- RAG-based question answering systems.

## 🔮 Future Enhancements

- [ ] Voice-based coffee ordering.
- [ ] Multilingual chatbot support.
- [ ] Online payment integration.
- [ ] Real-time order tracking.
- [ ] Customer authentication.
- [ ] Customer order history.
- [ ] Admin dashboard.
- [ ] Inventory management.
- [ ] Customer loyalty and reward system.
- [ ] Advanced personalized recommendations.

## 📚 References and Resources

- [RunPod](https://www.runpod.io/)
- [RunPod Documentation](https://docs.runpod.io/)
- [Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- [Pinecone Documentation](https://docs.pinecone.io/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [Coffee Shop Transactions Dataset](https://www.kaggle.com/datasets/ylchang/coffee-shop-sample-data-1113)

## 👨‍💻 Maintainer

**Lokesh**

- GitHub: [lokesh2004-g](https://github.com/lokesh2004-g)
- Project Repository: [Coffee_shope](https://github.com/lokesh2004-g/Coffee_shope)

## 🙏 Acknowledgements

This project was developed as a hands-on learning project by following Abdullah Tarek's AI-powered Coffee Shop Customer Service Chatbot tutorial and using the accompanying source code.

The project provided practical exposure to LLMs, RAG, Multi-Agent Systems, recommendation engines, cloud deployment, and mobile application development.

- [YouTube Tutorial](https://www.youtube.com/watch?v=KyQKTJhSIak)
- [Original GitHub Repository](https://github.com/abdullahtarek/coffee_shop_customer_service_chatbot)

---

⭐ If you find this project useful, consider giving it a star!

**Combining Artificial Intelligence with a smarter coffee shop experience. ☕🚀**
