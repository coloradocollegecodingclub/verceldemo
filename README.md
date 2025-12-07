# OpenAI Chat App

A simple chat application built with Next.js and the OpenAI API.

## Features

- Real-time chat interface with OpenAI's GPT-3.5-turbo
- Clean and responsive UI built with Tailwind CSS
- TypeScript for type safety
- No chat history persistence (conversations reset on page refresh)

## Getting Started

### Prerequisites

- Node.js 18+ installed
- An OpenAI API key (get one at https://platform.openai.com/api-keys)

### Installation

1. Clone or navigate to this project directory

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the root directory:
```bash
cp .env.example .env.local
```

4. Add your OpenAI API key to `.env.local`:
```
OPENAI_API_KEY=your_actual_api_key_here
```

### Running the App

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to start chatting!

### Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
openai-chat-app/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts      # OpenAI API endpoint
│   ├── globals.css           # Global styles
│   ├── layout.tsx            # Root layout
│   └── page.tsx              # Main chat UI
├── .env.example              # Environment variables template
├── next.config.ts            # Next.js configuration
├── tailwind.config.ts        # Tailwind CSS configuration
└── tsconfig.json             # TypeScript configuration
```

## How It Works

1. User types a message in the input field
2. Message is sent to `/api/chat` endpoint
3. API route forwards the conversation to OpenAI
4. Response is displayed in the chat interface
5. Conversation continues in the current session (not persisted)

## Notes

- Conversations are not saved and will be lost on page refresh
- The app uses OpenAI's GPT-3.5-turbo model by default
- You can modify the model in `app/api/chat/route.ts` if needed
