import React, { useState, useEffect, useRef } from 'react';
import { 
  Type, 
  Image as ImageIcon, 
  Palette, 
  Download, 
  Sparkles, 
  RefreshCw, 
  Layout, 
  Trash2,
  ChevronRight,
  ChevronLeft,
  Briefcase
} from 'lucide-react';

const apiKey = ""; // Environment handles the key

const PosterGenius = () => {
  // --- State ---
  const [poster, setPoster] = useState({
    headline: "Your Business Name",
    subheadline: "Quality You Can Trust",
    cta: "Contact Us Today",
    contact: "www.yourwebsite.com",
    bgColor: "#ffffff",
    textColor: "#1a1a1a",
    accentColor: "#3b82f6",
    layout: "centered", // centered, split, minimalist, bold
    backgroundImage: null,
    overlayOpacity: 0.3,
    fontSize: {
      headline: 48,
      subheadline: 24
    }
  });

  const [loading, setLoading] = useState({
    image: false,
    text: false
  });
  
  const [prompt, setPrompt] = useState("");
  const [activeTab, setActiveTab] = useState('content');
  const posterRef = useRef(null);

  // --- AI Logic: Exponential Backoff Wrapper ---
  const fetchWithRetry = async (url, options, retries = 5, backoff = 1000) => {
    try {
      const response = await fetch(url, options);
      if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
      return await response.json();
    } catch (error) {
      if (retries > 0) {
        await new Promise(resolve => setTimeout(resolve, backoff));
        return fetchWithRetry(url, options, retries - 1, backoff * 2);
      }
      throw error;
    }
  };

  // --- Generate Background Image ---
  const generateImage = async () => {
    if (!prompt) return;
    setLoading(prev => ({ ...prev, image: true }));
    try {
      const url = `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`;
      const payload = {
        instances: [{ prompt: `Professional high-quality business background for a poster, ${prompt}, clean composition, aesthetic, high resolution` }],
        parameters: { sampleCount: 1 }
      };

      const result = await fetchWithRetry(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (result.predictions?.[0]?.bytesBase64Encoded) {
        const imageUrl = `data:image/png;base64,${result.predictions[0].bytesBase64Encoded}`;
        setPoster(prev => ({ ...prev, backgroundImage: imageUrl }));
      }
    } catch (err) {
      console.error("Image generation failed", err);
    } finally {
      setLoading(prev => ({ ...prev, image: false }));
    }
  };

  // --- Generate Catchy Copy ---
  const generateCopy = async () => {
    setLoading(prev => ({ ...prev, text: true }));
    try {
      const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
      const systemPrompt = "You are a professional marketing copywriter. Generate a catchy headline and subheadline for a business poster. Return ONLY a JSON object with keys 'headline' and 'subheadline'.";
      const userQuery = `My business is: ${poster.headline}. It focuses on ${poster.subheadline}.`;

      const result = await fetchWithRetry(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text: userQuery }] }],
          systemInstruction: { parts: [{ text: systemPrompt }] },
          generationConfig: { responseMimeType: "application/json" }
        })
      });

      const data = JSON.parse(result.candidates[0].content.parts[0].text);
      setPoster(prev => ({
        ...prev,
        headline: data.headline || prev.headline,
        subheadline: data.subheadline || prev.subheadline
      }));
    } catch (err) {
      console.error("Text generation failed", err);
    } finally {
      setLoading(prev => ({ ...prev, text: false }));
    }
  };

  // --- Helpers ---
  const updatePoster = (field, value) => {
    setPoster(prev => ({ ...prev, [field]: value }));
  };

  const handleDownload = () => {
    // In a real app, we'd use html2canvas here. 
    // For this prototype, we'll simulate a success notification.
    const message = document.createElement('div');
    message.className = "fixed bottom-4 right-4 bg-green-600 text-white px-6 py-3 rounded-lg shadow-xl animate-bounce z-50";
    message.innerText = "Poster ready for export! (Feature simulated)";
    document.body.appendChild(message);
    setTimeout(() => message.remove(), 3000);
  };

  // --- Components ---
  const ControlTab = ({ id, icon: Icon, label }) => (
    <button
      onClick={() => setActiveTab(id)}
      className={`flex flex-col items-center p-3 flex-1 transition-colors ${
        activeTab === id ? 'text-blue-600 bg-blue-50' : 'text-gray-500 hover:bg-gray-50'
      }`}
    >
      <Icon size={20} />
      <span className="text-[10px] mt-1 font-medium">{label}</span>
    </button>
  );

  return (
    <div className="flex flex-col h-screen bg-gray-100 font-sans text-gray-900 overflow-hidden">
      {/* Header */}
      <header className="bg-white border-b px-6 py-4 flex justify-between items-center shrink-0">
        <div className="flex items-center gap-2">
          <div className="bg-blue-600 p-2 rounded-lg text-white">
            <Sparkles size={20} />
          </div>
          <h1 className="text-xl font-bold tracking-tight">PosterGenius <span className="text-blue-600">AI</span></h1>
        </div>
        <button 
          onClick={handleDownload}
          className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg flex items-center gap-2 font-medium transition-all shadow-sm"
        >
          <Download size={18} />
          <span>Export</span>
        </button>
      </header>

      <main className="flex-1 flex overflow-hidden flex-col md:flex-row">
        {/* Left Sidebar: Controls */}
        <aside className="w-full md:w-96 bg-white border-r flex flex-col overflow-hidden">
          <div className="flex border-b shrink-0">
            <ControlTab id="content" icon={Type} label="Text Content" />
            <ControlTab id="ai" icon={Sparkles} label="AI Creator" />
            <ControlTab id="style" icon={Palette} label="Design" />
            <ControlTab id="layout" icon={Layout} label="Layout" />
          </div>

          <div className="flex-1 overflow-y-auto p-6">
            {activeTab === 'content' && (
              <div className="space-y-6">
                <div>
                  <label className="block text-sm font-semibold mb-2">Business Name</label>
                  <input 
                    type="text" 
                    value={poster.headline}
                    onChange={(e) => updatePoster('headline', e.target.value)}
                    className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"
                  />
                </div>
                <div>
                  <label className="block text-sm font-semibold mb-2">Tagline / Mission</label>
                  <textarea 
                    value={poster.subheadline}
                    onChange={(e) => updatePoster('subheadline', e.target.value)}
                    className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none h-24 resize-none"
                  />
                </div>
                <div>
                  <label className="block text-sm font-semibold mb-2">Call to Action</label>
                  <input 
                    type="text" 
                    value={poster.cta}
                    onChange={(e) => updatePoster('cta', e.target.value)}
                    className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"
                  />
                </div>
                <div>
                  <label className="block text-sm font-semibold mb-2">Contact Info</label>
                  <input 
                    type="text" 
                    value={poster.contact}
                    onChange={(e) => updatePoster('contact', e.target.value)}
                    className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 outline-none"
                  />
                </div>
              </div>
            )}

            {activeTab === 'ai' && (
              <div className="space-y-6">
                <div className="bg-blue-50 p-4 rounded-xl border border-blue-100">
                  <h3 className="flex items-center gap-2 font-bold text-blue-800 mb-2">
                    <Sparkles size={16} /> AI Slogan Writer
                  </h3>
                  <p className="text-sm text-blue-700 mb-4">Let Gemini write professional copy for your poster based on your current text.</p>
                  <button 
                    onClick={generateCopy}
                    disabled={loading.text}
                    className="w-full py-3 bg-blue-600 text-white rounded-lg font-bold flex items-center justify-center gap-2 hover:bg-blue-700 disabled:opacity-50"
                  >
                    {loading.text ? <RefreshCw className="animate-spin" size={18} /> : <Type size={18} />}
                    Generate New Copy
                  </button>
                </div>

                <div className="bg-purple-50 p-4 rounded-xl border border-purple-100">
                  <h3 className="flex items-center gap-2 font-bold text-purple-800 mb-2">
                    <ImageIcon size={16} /> AI Background Artist
                  </h3>
                  <p className="text-sm text-purple-700 mb-4">Describe the vibe you want (e.g., "modern coffee shop", "abstract blue tech").</p>
                  <input 
                    type="text" 
                    placeholder="Enter keywords..."
                    value={prompt}
                    onChange={(e) => setPrompt(e.target.value)}
                    className="w-full p-3 border border-purple-200 rounded-lg mb-3 focus:ring-2 focus:ring-purple-500 outline-none"
                  />
                  <button 
                    onClick={generateImage}
                    disabled={loading.image || !prompt}
                    className="w-full py-3 bg-purple-600 text-white rounded-lg font-bold flex items-center justify-center gap-2 hover:bg-purple-700 disabled:opacity-50"
                  >
                    {loading.image ? <RefreshCw className="animate-spin" size={18} /> : <Sparkles size={18} />}
                    Generate Image
                  </button>
                  {poster.backgroundImage && (
                    <button 
                      onClick={() => updatePoster('backgroundImage', null)}
                      className="w-full mt-2 py-2 text-purple-800 text-sm font-medium flex items-center justify-center gap-1 hover:underline"
                    >
                      <Trash2 size={14} /> Remove Current Image
                    </button>
                  )}
                </div>
              </div>
            )}

            {activeTab === 'style' && (
              <div className="space-y-6">
                <div>
                  <label className="block text-sm font-semibold mb-2">Background Color</label>
                  <div className="flex gap-2 flex-wrap">
                    {['#ffffff', '#1a1a1a', '#f3f4f6', '#3b82f6', '#ef4444', '#10b981'].map(color => (
                      <button 
                        key={color}
                        onClick={() => updatePoster('bgColor', color)}
                        className={`w-8 h-8 rounded-full border-2 ${poster.bgColor === color ? 'border-blue-500' : 'border-transparent'}`}
                        style={{ backgroundColor: color }}
                      />
                    ))}
                    <input 
                      type="color" 
                      value={poster.bgColor}
                      onChange={(e) => updatePoster('bgColor', e.target.value)}
                      className="w-8 h-8 rounded-full overflow-hidden border-none"
                    />
                  </div>
                </div>

                <div>
                  <label className="block text-sm font-semibold mb-2">Text Color</label>
                  <div className="flex gap-2 flex-wrap">
                    {['#ffffff', '#1a1a1a', '#4b5563', '#2563eb', '#9333ea'].map(color => (
                      <button 
                        key={color}
                        onClick={() => updatePoster('textColor', color)}
                        className={`w-8 h-8 rounded-full border-2 ${poster.textColor === color ? 'border-blue-500' : 'border-transparent'}`}
                        style={{ backgroundColor: color }}
                      />
                    ))}
                  </div>
                </div>

                {poster.backgroundImage && (
                  <div>
                    <label className="block text-sm font-semibold mb-2">Overlay Darkness ({Math.round(poster.overlayOpacity * 100)}%)</label>
                    <input 
                      type="range" 
                      min="0" max="0.9" step="0.1"
                      value={poster.overlayOpacity}
                      onChange={(e) => updatePoster('overlayOpacity', parseFloat(e.target.value))}
                      className="w-full"
                    />
                  </div>
                )}
                
                <div className="grid grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-semibold mb-2 text-xs uppercase">Headline Size</label>
                    <div className="flex items-center gap-2">
                      <button onClick={() => updatePoster('fontSize', {...poster.fontSize, headline: poster.fontSize.headline - 2})} className="p-2 border rounded">-</button>
                      <span className="text-sm font-mono">{poster.fontSize.headline}</span>
                      <button onClick={() => updatePoster('fontSize', {...poster.fontSize, headline: poster.fontSize.headline + 2})} className="p-2 border rounded">+</button>
                    </div>
                  </div>
                  <div>
                    <label className="block text-sm font-semibold mb-2 text-xs uppercase">Tagline Size</label>
                    <div className="flex items-center gap-2">
                      <button onClick={() => updatePoster('fontSize', {...poster.fontSize, subheadline: poster.fontSize.subheadline - 2})} className="p-2 border rounded">-</button>
                      <span className="text-sm font-mono">{poster.fontSize.subheadline}</span>
                      <button onClick={() => updatePoster('fontSize', {...poster.fontSize, subheadline: poster.fontSize.subheadline + 2})} className="p-2 border rounded">+</button>
                    </div>
                  </div>
                </div>
              </div>
            )}

            {activeTab === 'layout' && (
              <div className="grid grid-cols-1 gap-4">
                {[
                  { id: 'centered', label: 'Classic Centered', desc: 'Focus on headline and CTA' },
                  { id: 'bold', label: 'Modern Bold', desc: 'Heavy typography, full focus' },
                  { id: 'split', label: 'Split View', desc: 'Text at top, info at bottom' },
                  { id: 'minimal', label: 'Minimalist', desc: 'Lots of white space, clean' }
                ].map((l) => (
                  <button
                    key={l.id}
                    onClick={() => updatePoster('layout', l.id)}
                    className={`p-4 border rounded-xl text-left transition-all ${
                      poster.layout === l.id ? 'border-blue-500 bg-blue-50 ring-2 ring-blue-200' : 'hover:border-gray-300'
                    }`}
                  >
                    <h4 className="font-bold">{l.label}</h4>
                    <p className="text-xs text-gray-500">{l.desc}</p>
                  </button>
                ))}
              </div>
            )}
          </div>
        </aside>

        {/* Right Preview */}
        <section className="flex-1 p-8 md:p-12 flex items-center justify-center overflow-auto bg-gray-200 relative">
          <div 
            ref={posterRef}
            className={`shadow-2xl overflow-hidden transition-all duration-500 flex flex-col relative
              ${poster.layout === 'bold' ? 'p-16 justify-center text-center' : 'p-12'}
              ${poster.layout === 'split' ? 'justify-between' : ''}
              ${poster.layout === 'minimal' ? 'p-20' : ''}
            `}
            style={{ 
              backgroundColor: poster.bgColor, 
              color: poster.textColor,
              width: '100%',
              maxWidth: '500px',
              aspectRatio: '1/1.414', // A4 aspect ratio
              borderRadius: '8px'
            }}
          >
            {/* Background Image Layer */}
            {poster.backgroundImage && (
              <>
                <div 
                  className="absolute inset-0 z-0 bg-cover bg-center transition-opacity"
                  style={{ backgroundImage: `url(${poster.backgroundImage})` }}
                />
                <div 
                  className="absolute inset-0 z-1"
                  style={{ backgroundColor: 'black', opacity: poster.overlayOpacity }}
                />
              </>
            )}

            {/* Content Layers */}
            <div className={`relative z-10 flex flex-col h-full ${poster.layout === 'centered' ? 'justify-center items-center text-center' : ''}`}>
              
              <div className={poster.layout === 'split' ? 'mt-0' : ''}>
                <h2 
                  className="font-black leading-tight uppercase tracking-tighter"
                  style={{ fontSize: `${poster.fontSize.headline}px` }}
                >
                  {poster.headline}
                </h2>
                
                <p 
                  className="mt-4 font-medium opacity-90 italic"
                  style={{ fontSize: `${poster.fontSize.subheadline}px` }}
                >
                  {poster.subheadline}
                </p>
              </div>

              <div className={`${poster.layout === 'split' ? 'mt-auto' : 'mt-12'} w-full`}>
                <div 
                  className="inline-block px-6 py-3 rounded-md font-bold text-white mb-6 uppercase tracking-widest shadow-lg"
                  style={{ backgroundColor: poster.accentColor }}
                >
                  {poster.cta}
                </div>
                
                <div className="pt-6 border-t border-current opacity-60 flex items-center justify-center gap-4 text-sm font-bold uppercase tracking-widest">
                   <Briefcase size={16} />
                   <span>{poster.contact}</span>
                </div>
              </div>
            </div>

            {/* Loading States Overlays */}
            {loading.image && (
              <div className="absolute inset-0 z-50 bg-white/60 backdrop-blur-sm flex flex-col items-center justify-center">
                 <RefreshCw className="animate-spin text-blue-600 mb-2" size={48} />
                 <p className="font-bold text-blue-800">Generating Masterpiece...</p>
              </div>
            )}
          </div>
        </section>
      </main>

      {/* Footer / Mobile Nav */}
      <footer className="bg-white border-t p-2 md:hidden">
        <div className="flex justify-around">
            <button className="p-2 text-blue-600"><Type size={20}/></button>
            <button className="p-2 text-gray-400"><Palette size={20}/></button>
            <button className="p-2 text-gray-400"><Layout size={20}/></button>
            <button className="p-2 text-gray-400"><Download size={20}/></button>
        </div>
      </footer>
    </div>
  );
};

export default PosterGenius;

