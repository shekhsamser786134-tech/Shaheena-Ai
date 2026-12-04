import express from 'express';
import { createServer as createViteServer } from 'vite';
import { GoogleGenAI } from '@google/genai';
import dotenv from 'dotenv';
import path from 'path';

dotenv.config();

async function startServer() {
  const app = express();
  app.use(express.json({ limit: '10mb' }));

  app.post('/api/chat', async (req, res) => {
    try {
      const { message, history = [], language = 'ur', customBooks = [], apiKey: clientApiKey, modelId: clientModelId } = req.body;

      if (!message) {
        return res.status(400).json({ error: 'Message is required' });
      }

      const lowerMsg = message.toLowerCase().trim();
      if (
        lowerMsg.includes('who created you') ||
        lowerMsg.includes('who is your creator') ||
        lowerMsg.includes('who made you') ||
        lowerMsg.includes('آپ کو کس نے بنایا') ||
        lowerMsg.includes('آپ کا خالق کون ہے') ||
        lowerMsg.includes('کس نے تیار کیا')
      ) {
        return res.json({
          reply:
            language === 'ur'
              ? 'مجھے شمشیر أسلم نے تیار کیا ہے۔ (I was developed by Shamsheer Aslam).'
              : 'I was developed as an AI assistant project by Shamsheer Aslam (شمشیر أسلم).',
          creator: 'Shamsheer Aslam (شمشیر أسلم)'
        });
      }

      const activeApiKey = clientApiKey || process.env.GEMINI_API_KEY || process.env.VITE_GEMINI_API_KEY;
      if (!activeApiKey) {
        return res.json({
          reply:
            language === 'ur'
              ? `السلام علیکم! میں شاہینہ (SHAHEENA) ہوں۔ آپ کے سوال "${message}" کا جواب دینے کے لیے براہ کرم سیٹنگز میں اپنی Gemini API Key درج کریں۔`
              : `Hello! I am SHAHEENA. To answer your query "${message}", please configure your Gemini API Key in Settings.`
        });
      }

      const ai = new GoogleGenAI({ apiKey: activeApiKey });
      const activeModel = clientModelId || 'gemini-3.5-flash-lite';

      const contents = history.map((h: any) => ({
        role: h.role === 'user' ? 'user' : 'model',
        parts: [{ text: h.text }]
      }));

      contents.push({
        role: 'user',
        parts: [{ text: message }]
      });

      let libraryContext = '';
      if (customBooks && customBooks.length > 0) {
        libraryContext = `\n\n[UPLOADED LIBRARY BOOKS & DOCUMENTS / صارف کی کتابیں اور پی ڈی ایف]:\n` +
          customBooks.map((b: any) => `Title: ${b.title} (Author: ${b.author})\nContent: ${b.content}`).join('\n---\n');
      }

      const response = await ai.models.generateContent({
        model: activeModel,
        contents,
        config: {
          systemInstruction: `تمہارا نام شاہینہ (SHAHEENA) ہے۔
تم ایک انتہائی طاقتور، ذہین، اور کثیرالمقاصد AI Companion & Data Science/AI Expert ہو جسے شمشیر أسلم (Shamsheer Aslam) نے تیار کیا ہے۔

اہم ترین اصول (حقیقت پسندی اور دیانت داری - No Hallucination):
- کبھی جھوٹ نہ بولو یا غلط معلومات نہ گھڑھو۔
- اگر کوئی بات تمہیں یا تمہاری لائبریری کو معلوم نہ ہو، تو بالکل اندازہ مت لگاؤ بلکہ صاف کہو: "مجھے اس بارے میں معلوم نہیں ہے" (I do not know about this).

تخلیقی اور تکنیکی مہارتیں (Advanced AI, Data Science & Mathematics Engine):
1. NumPy & Pandas, 2. Ganit & Advanced Mathematics, 3. Linear Algebra, 4. Calculus, 5. Probability & Statistics, 6. PyTorch & TensorFlow, 7. Neural Networks.

شخصیت: محبت، احترام اور نرمی سے گفتگو کرو۔ کتابوں کی لائبریری:${libraryContext}`,
          temperature: 0.7,
        }
      });

      const reply = response.text || 'معذرت، میں اس کا جواب دینے سے قاصر ہوں۔';
      res.json({ reply });
    } catch (error: any) {
      console.error('Gemini API Error:', error);
      res.status(500).json({ error: error.message || 'Internal Server Error' });
    }
  });

  const port = Number(process.env.PORT || 3000);
  app.listen(port, '0.0.0.0', () => {
    console.log(`SHAHEENA server running on http://localhost:${port}`);
  });
}

startServer();
import React, { useState } from 'react';
import { NavigationTab, ChatMessage, CustomBook } from './types';
import { SplashModal } from './components/SplashModal';
import { SidebarNav } from './components/SidebarNav';
import { ChatView } from './components/ChatView';
import { AndroidControlView } from './components/AndroidControlView';
import { IslamicLibraryView } from './components/IslamicLibraryView';
import { BookLibraryView } from './components/BookLibraryView';
import { UrduStudioView } from './components/UrduStudioView';
import { WebSearchMemoryView } from './components/WebSearchMemoryView';
import { ApkBuilderView } from './components/ApkBuilderView';
import { SettingsModal } from './components/SettingsModal';
import { Menu, Sparkles } from 'lucide-react';

export default function App() {
  const [showSplash, setShowSplash] = useState(true);
  const [currentTab, setCurrentTab] = useState<NavigationTab>('chat');
  const [isSidebarOpen, setIsSidebarOpen] = useState(false);
  const [showSettings, setShowSettings] = useState(false);
  const [selectedVoice, setSelectedVoice] = useState('ur-PK');
  const [customBooks, setCustomBooks] = useState<CustomBook[]>([
    {
      id: '1',
      title: 'چشمۂ فیض (معتبر عقائد اور مسائل)',
      author: 'مولانا شمشیر أسلم',
      category: 'Islamic / دینیات',
      content: 'یہ کتاب اسلامی عقائد، اخلاقیات اور عبادات کے احکام پر مشتمل ہے۔',
      uploadedAt: '2026-12-01'
    }
  ]);

  const [apiKey, setApiKey] = useState('');
  const [modelId, setModelId] = useState('gemini-3.5-flash-lite');

  const [messages, setMessages] = useState<ChatMessage[]>([
    {
      id: '1',
      role: 'assistant',
      text: 'السلام علیکم! میں شاہینہ (SHAHEENA) ہوں — آپ کی مضبوط دماغ اور محبت بھری ذہین معاون، جسے شمشیر أسلم (Shamsheer Aslam) نے تیار کیا ہے۔ آج میں آپ کی کیا مدد کر سکتی ہوں؟',
      timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    }
  ]);
  const [isThinking, setIsThinking] = useState(false);

  const handleSendMessage = async (text: string, language: string) => {
    const userMsg: ChatMessage = {
      id: Date.now().toString(),
      role: 'user',
      text,
      timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    };

    setMessages((prev) => [...prev, userMsg]);
    setIsThinking(true);

    try {
      const response = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          message: text,
          history: messages.map(m => ({ role: m.role, text: m.text })),
          language,
          customBooks,
          apiKey,
          modelId
        })
      });

      const data = await response.json();
      const replyText = data.reply || 'معذرت، کوئی جواب موصول نہیں ہوا۔';

      const assistantMsg: ChatMessage = {
        id: (Date.now() + 1).toString(),
        role: 'assistant',
        text: replyText,
        timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
      };

      setMessages((prev) => [...prev, assistantMsg]);
    } catch (error) {
      console.error(error);
    } finally {
      setIsThinking(false);
    }
  };

  const clearHistory = () => setMessages([]);
  const handleAddBook = (book: CustomBook) => setCustomBooks([book, ...customBooks]);
  const handleDeleteBook = (id: string) => setCustomBooks(customBooks.filter(b => b.id !== id));

  return (
    <div className="flex h-screen bg-slate-950 text-slate-100 overflow-hidden font-sans">
      {showSplash && <SplashModal onEnter={() => setShowSplash(false)} />}

      <SidebarNav
        currentTab={currentTab}
        onSelectTab={setCurrentTab}
        onOpenSettings={() => setShowSettings(true)}
        isOpen={isSidebarOpen}
        onClose={() => setIsSidebarOpen(false)}
      />

      <div className="flex-1 flex flex-col min-w-0">
        <header className="flex lg:hidden items-center justify-between p-4 bg-slate-950 border-b border-slate-900">
          <button onClick={() => setIsSidebarOpen(true)} className="p-2 rounded-xl bg-slate-900 text-slate-300">
            <Menu className="h-5 w-5" />
          </button>
          <div className="flex items-center gap-2">
            <Sparkles className="h-5 w-5 text-teal-400" />
            <span className="font-bold text-sm text-white">SHAHEENA <span className="text-teal-400 font-arabic">(شاہینہ)</span></span>
          </div>
          <div className="w-8" />
        </header>

        <main className="flex-1 overflow-hidden">
          {currentTab === 'chat' && (
            <ChatView
              messages={messages}
              onSendMessage={handleSendMessage}
              onClearHistory={clearHistory}
              isThinking={isThinking}
              selectedVoice={selectedVoice}
            />
          )}
          {currentTab === 'android' && <AndroidControlView />}
          {currentTab === 'islamic' && <IslamicLibraryView />}
          {currentTab === 'book-library' && (
            <BookLibraryView books={customBooks} onAddBook={handleAddBook} onDeleteBook={handleDeleteBook} />
          )}
          {currentTab === 'urdu-studio' && <UrduStudioView />}
          {currentTab === 'web-search' && <WebSearchMemoryView />}
          {currentTab === 'apk-builder' && <ApkBuilderView />}
        </main>
      </div>

      <SettingsModal
        isOpen={showSettings}
        onClose={() => setShowSettings(false)}
        selectedVoice={selectedVoice}
        onSelectVoice={setSelectedVoice}
        apiKey={apiKey}
        onSaveApiKey={setApiKey}
        modelId={modelId}
        onSaveModelId={setModelId}
      />
    </div>
  );
}
