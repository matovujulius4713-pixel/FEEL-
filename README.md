/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      colors: {
        canvas: "#FBF9F6",
        ink: "#1C1A17",
        mutedEarth: "#7E766D",
      },
      fontFamily: {
        serif: ["Playfair Display", "Georgia", "serif"],
        sans: ["Inter", "sans-serif"],
      },
    },
  },
  plugins: export interface PaintColor {
  id: string;
  name: string;
  slug: string;
  hex: string;
  collection: 'Nordic Clean' | 'Warm Editorial' | 'Desert Modern' | 'Muted Baroque';
  family: 'Neutral' | 'Warm' | 'Cool' | 'Earth';
  description: string;
  pricePerGallon: number;
  finishes: ('Flat Matte' | 'Eggshell' | 'Satin' | 'Semi-Gloss')[];
}

export const PAINT_COLLECTIONS: PaintColor[] = [
  {
    id: "p1",
    name: "Alabaster Silk",
    slug: "alabaster-silk",
    hex: "#F4F0EA",
    collection: "Nordic Clean",
    family: "Neutral",
    description: "A luminous, soft white with complex warm undertones that shifts elegantly with light.",
    pricePerGallon: 68.00,
    finishes: ["Flat Matte", "Eggshell", "Satin"],
  },
  {
    id: "p2",
    name: "Terracotta Hearth",
    slug: "terracotta-hearth",
    hex: "#C3836E",
    collection: "Warm Editorial",
    family: "Warm",
    description: "A rich, saturated clay red that instills an immediate sense of tactile legacy.",
    pricePerGallon: 74.00,
    finishes: ["Flat Matte", "Eggshell"],
  },
  {
    id: "p3",
    name: "Sage Atelier",
    slug: "sage-atelier",
    hex: "#879282",
    collection: "Desert Modern",
    family: "Earth",
    description: "An atmospheric, dried-herb green with structural gray nodes perfect for quiet environments.",
    pricePerGallon: 72.00,
    finishes: ["Eggshell", "Satin", "Semi-Gloss"],
  },
  {
    id: "p4",
    name: "Obsidian Velvet",
    slug: "obsidian-velvet",
    hex: "#2B2E33",
    collection: "Muted Baroque",
    family: "Cool",
    description: "A commanding deep slate charcoal that anchors dynamic editorial frameworks.",
    pricePerGallon: 78.00,
    finishes: ["Flat Matte", "Semi-Gloss"],
  }
];

export const VISUALIZER_ROOMS = [
  {
    id: "living-room",
    name: "Minimalist Atelier",
    url: "https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&w=1200&q=80",
    wallOverlayCoords: "polygon(10% 10%, 90% 10%, 90% 80%, 65% 80%, 65% 55%, 35% 55%, 35% 80%, 10% 80%)"
  },
  {
    id: "bedroom",
    name: "Serene Chamber",
    url: "https://images.unsplash.com/photo-1616594039964-ae9021a400a0?auto=format&fit=crop&w=1200&q=80",
    wallOverlayCoords: "polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)"
  }
]
import React, { createContext, useContext, useState, useEffect } from 'react';

export interface CartItem {
  id: string;
  colorId: string;
  colorName: string;
  hex: string;
  finish: string;
  quantity: number;
  size: 'Gallon' | 'Sample Pot';
  price: number;
}

interface CartContextProps {
  items: CartItem[];
  isCartOpen: boolean;
  setCartOpen: (open: boolean) => void;
  addToCart: (item: Omit<CartItem, 'id'>) => void;
  removeFromCart: (id: string) => void;
  updateQuantity: (id: string, qty: number) => void;
  cartTotal: number;
}

const CartContext = createContext<CartContextProps | undefined>(undefined);

export const CartProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [items, setItems] = useState<CartItem[]>([]);
  const [isCartOpen, setCartOpen] = useState(false);

  const addToCart = (newItem: Omit<CartItem, 'id'>) => {
    setItems((prev) => {
      const match = prev.find(i => i.colorId === newItem.colorId && i.finish === newItem.finish && i.size === newItem.size);
      if (match) {
        return prev.map(i => i.id === match.id ? { ...i, quantity: i.quantity + newItem.quantity } : i);
      }
      return [...prev, { ...newItem, id: `${Date.now()}-${Math.random()}` }];
    });
    setCartOpen(true);
  };

  const removeFromCart = (id: string) => setItems(p => p.filter(i => i.id !== id));
  const updateQuantity = (id: string, qty: number) => {
    if (qty <= 0) return removeFromCart(id);
    setItems(p => p.map(i => i.id === id ? { ...i, quantity: qty } : i));
  };

  const cartTotal = items.reduce((acc, item) => acc + (item.price * item.quantity), 0);

  return (
    <CartContext.Provider value={{ items, isCartOpen, setCartOpen, addToCart, removeFromCart, updateQuantity, cartTotal }}>
      {children}
    </CartContext.Provider>
  );
};

export const useCart = () => {
  const context = useContext(CartContext);
  if (!context) throw new Error('useCart must be called inside CartProvider');
  return context;
import React, { useState } from 'react';
import { PAINT_COLLECTIONS, PaintColor } from '../data/paintData';
import { useCart } from '../context/CartContext';

export const Shop: React.FC<{ onNavigateToVisualizer: (color: PaintColor) => void }> = ({ onNavigateToVisualizer }) => {
  const { addToCart } = useCart();
  const [selectedFamily, setSelectedFamily] = useState<string>('All');
  const [selectedFinish, setSelectedFinish] = useState<string>('All');
  const [hoveredColor, setHoveredColor] = useState<string | null>(null);

  const families = ['All', 'Neutral', 'Warm', 'Cool', 'Earth'];

  const filteredPaints = PAINT_COLLECTIONS.filter(paint => {
    const matchFamily = selectedFamily === 'All' || paint.family === selectedFamily;
    const matchFinish = selectedFinish === 'All' || paint.finishes.includes(selectedFinish as any);
    return matchFamily && matchFinish;
  });

  return (
    <div className="bg-canvas text-ink min-h-screen px-6 py-12 md:px-16 transition-colors duration-500" style={{ backgroundColor: hoveredColor ? `${hoveredColor}15` : '#FBF9F6' }}>
      {/* Editorial Header */}
      <header className="max-w-7xl mx-auto mb-16 border-b border-ink/10 pb-8">
        <span className="text-xs font-mono uppercase tracking-widest text-mutedEarth">Architectural Coatings</span>
        <h1 className="text-5xl md:text-7xl font-serif mt-2 tracking-tight">The Living Palette</h1>
        <p className="mt-4 text-mutedEarth max-w-xl font-sans text-sm leading-relaxed">
          Saturated earth elements refined for modern structures. Curated profiles crafted with extreme mineral fidelity.
        </p>
      </header>

      {/* Filter Systems */}
      <div className="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-4 gap-12">
        <aside className="space-y-8 lg:col-span-1">
          <div>
            <h3 className="text-xs uppercase tracking-wider font-mono font-bold mb-4">Color Family</h3>
            <div className="flex flex-wrap gap-2 lg:flex-col lg:items-start">
              {families.map(f => (
                <button key={f} onClick={() => setSelectedFamily(f)} className={`text-sm font-sans tracking-tight py-1 transition-all ${selectedFamily === f ? 'text-ink font-bold border-b border-ink' : 'text-mutedEarth hover:text-ink'}`}>
                  {f}
                </button>
              ))}
            </div>
          </div>
        </aside>

        {/* Paint Product Cards Asymmetric Grid */}
        <main className="lg:col-span-3 grid grid-cols-1 md:grid-cols-2 gap-8">
          {filteredPaints.map((paint) => (
            <div 
              key={paint.id} 
              className="group border border-ink/5 bg-white p-6 rounded-none transition-all duration-300 hover:shadow-xl hover:border-ink/20 flex flex-col justify-between"
              onMouseEnter={() => setHoveredColor(paint.hex)}
              onMouseLeave={() => setHoveredColor(null)}
            >
              <div>
                {/* Large Tactile Color Canvas Block */}
                <div className="w-full h-64 transition-transform duration-500 group-hover:scale-[1.01] relative shadow-inner mb-6" style={{ backgroundColor: paint.hex }}>
                  <div className="absolute inset-0 bg-gradient-to-t from-black/10 to-transparent pointer-events-none" />
                  <span className="absolute bottom-4 left-4 bg-white/90 backdrop-blur-sm px-2 py-1 text-[10px] font-mono tracking-widest uppercase">
                    {paint.hex}
                  </span>
                </div>

                <div className="flex justify-between items-start mb-2">
                  <h2 className="text-2xl font-serif tracking-tight">{paint.name}</h2>
                  <span className="text-sm font-mono mt-1">${paint.pricePerGallon.toFixed(2)}</span>
                </div>
                <p className="text-xs font-mono text-mutedEarth uppercase tracking-wide mb-3">{paint.collection}</p>
                <p className="text-sm text-mutedEarth line-clamp-2 mb-6 font-sans leading-relaxed">{paint.description}</p>
              </div>

              <div className="flex gap-2 pt-4 border-t border-ink/5">
                <button 
                  onClick={() => addToCart({
                    colorId: paint.id,
                    colorName: paint.name,
                    hex: paint.hex,
                    finish: paint.finishes[0],
                    size: 'Gallon',
                    quantity: 1,
                    price: paint.pricePerGallon
                  })}
                  className="flex-1 text-center bg-ink text-canvas py-3 text-xs uppercase tracking-widest font-mono hover:bg-mutedEarth transition-colors"
                >
                  Quick Add
                </button>
                <button 
                  onClick={() => onNavigateToVisualizer(paint)}
                  className="px-4 border border-ink/20 text-ink text-xs uppercase tracking-widest font-mono hover:bg-ink hover:text-canvas transition-colors"
                >
                  Visualize
                </button>
              </div>
            </div>
          ))}
        </main>
      </div>
    </div>
  );
import React, { useState } from 'react';
import { PAINT_COLLECTIONS, VISUALIZER_ROOMS, PaintColor } from '../data/paintData';

export const Visualizer: React.FC<{ initialColor?: PaintColor }> = ({ initialColor }) => {
  const [activeColor, setActiveColor] = useState<PaintColor>(initialColor || PAINT_COLLECTIONS[0]);
  const [activeRoom, setActiveRoom] = useState(VISUALIZER_ROOMS[0]);

  return (
    <div className="bg-canvas min-h-screen text-ink grid grid-cols-1 lg:grid-cols-3">
      {/* Interactive Controls Panel */}
      <div className="p-8 md:p-12 border-r border-ink/10 flex flex-col justify-between lg:col-span-1">
        <div>
          <span className="text-[10px] font-mono uppercase tracking-widest text-mutedEarth block mb-2">Simulated Testing Environment</span>
          <h2 className="text-4xl font-serif tracking-tight mb-4">Atelier Engine</h2>
          <p className="text-sm text-mutedEarth leading-relaxed mb-8">
            Click any curated collection node below to visualize changes instantly across natural shadow arrays.
          </p>

          {/* Room Selection Tabs */}
          <div className="mb-8">
            <h4 className="text-xs font-mono uppercase tracking-wider text-mutedEarth mb-3">Select Space Matrix</h4>
            <div className="flex gap-2">
              {VISUALIZER_ROOMS.map(room => (
                <button 
                  key={room.id}
                  onClick={() => setActiveRoom(room)}
                  className={`px-3 py-2 text-xs font-mono border transition-all ${activeRoom.id === room.id ? 'bg-ink text-canvas border-ink' : 'border-ink/20 text-ink hover:border-ink'}`}
                >
                  {room.name}
                </button>
              ))}
            </div>
          </div>

          {/* Tactile Swatch Selection List */}
          <div>
            <h4 className="text-xs font-mono uppercase tracking-wider text-mutedEarth mb-4">Available Swatches</h4>
            <div className="grid grid-cols-2 gap-3">
              {PAINT_COLLECTIONS.map(color => (
                <div 
                  key={color.id}
                  onClick={() => setActiveColor(color)}
                  className={`p-3 border flex items-center gap-3 cursor-pointer transition-all ${activeColor.id === color.id ? 'border-ink shadow-sm bg-white' : 'border-ink/5 bg-white/50 hover:border-ink/20'}`}
                >
                  <div className="w-8 h-8 rounded-none border border-black/10 shadow-inner shrink-0" style={{ backgroundColor: color.hex }} />
                  <div className="truncate">
                    <p className="text-xs font-serif font-bold truncate">{color.name}</p>
                    <p className="text-[10px] font-mono text-mutedEarth tracking-tight">{color.hex}</p>
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>

        {/* Selected Metadata Readout */}
        <div className="mt-12 pt-6 border-t border-ink/10">
          <p className="text-xs font-mono uppercase tracking-wider text-mutedEarth">Active Selection</p>
          <h3 className="text-2xl font-serif mt-1">{activeColor.name}</h3>
          <p className="text-xs text-mutedEarth mt-2 leading-normal">{activeColor.description}</p>
        </div>
      </div>

      {/* Advanced Visualizer Viewport Render Layer */}
      <div className="lg:col-span-2 relative bg-neutral-900 flex items-center justify-center overflow-hidden h-[60vh] lg:h-screen">
        <div className="relative w-full h-full">
          {/* Base Environment Photography */}
          <img 
            src={activeRoom.url} 
            alt={activeRoom.name}
            className="w-full h-full object-cover mix-blend-normal"
          />

          {/* SVG Blend Filter Core Layer */}
          <div 
            className="absolute inset-0 pointer-events-none transition-all duration-700"
            style={{
              clipPath: activeRoom.wallOverlayCoords,
              backgroundColor: activeColor.hex,
              mixBlendMode: 'multiply',
              opacity: 0.85
            }}
          />
          <div 
            className="absolute inset-0 pointer-events-none transition-all duration-700"
            style={{
              clipPath: activeRoom.wallOverlayCoords,
              backgroundColor: activeColor.hex,
              mixBlendMode: 'overlay',
              opacity: 0.3
            }}
          />
        </div>
      </div>
    </div>
  );
import React from 'react';
import { useCart } from '../context/CartContext';

export const CartDrawer: React.FC = () => {
  const { items, isCartOpen, setCartOpen, updateQuantity, removeFromCart, cartTotal } = useCart();

  if (!isCartOpen) return null;

  return (
    <div className="fixed inset-0 z-50 overflow-hidden font-sans">
      <div className="absolute inset-0 bg-ink/40 backdrop-blur-xs transition-opacity" onClick={() => setCartOpen(false)} />
      
      <div className="absolute inset-y-0 right-0 max-w-full flex pl-10">
        <div className="w-screen max-w-md bg-canvas text-ink shadow-2xl flex flex-col h-full">
          {/* Header */}
          <div className="p-6 border-b border-ink/10 flex items-center justify-between">
            <h2 className="text-lg font-mono uppercase tracking-wider">Your Atelier Selection</h2>
            <button onClick={() => setCartOpen(false)} className="text-sm font-mono uppercase tracking-widest opacity-60 hover:opacity-100">Close</button>
          </div>

          {/* Items Loop Container */}
          <div className="flex-1 overflow-y-auto p-6 space-y-6">
            {items.length === 0 ? (
              <p className="text-sm text-mutedEarth font-serif italic text-center pt-12">The order matrix is currently vacant.</p>
            ) : (
              items.map((item) => (
                <div key={item.id} className="flex gap-4 border-b border-ink/5 pb-4 items-center justify-between">
                  <div className="flex gap-4 items-center">
                    <div className="w-12 h-12 shrink-0 border border-black/10 shadow-inner" style={{ backgroundColor: item.hex }} />
                    <div>
                      <h4 className="text-sm font-serif font-bold">{item.colorName}</h4>
                      <p className="text-xs text-mutedEarth">{item.size} • {item.finish}</p>
                      <p className="text-xs font-mono mt-1">${(item.price * item.quantity).toFixed(2)}</p>
                    </div>
                  </div>

                  {/* Operational Quantity Control Inputs */}
                  <div className="flex items-center border border-ink/10">
                    <button onClick={() => updateQuantity(item.id, item.quantity - 1)} className="px-2 py-1 text-xs hover:bg-ink/5">-</button>
                    <span className="px-3 text-xs font-mono">{item.quantity}</span>
                    <button onClick={() => updateQuantity(item.id, item.quantity + 1)} className="px-2 py-1 text-xs hover:bg-ink/5">+</button>
                  </div>
                </div>
              ))
            )}
          </div>

          {/* Totals Panel Checkout Trigger */}
          {items.length > 0 && (
            <div className="p-6 border-t border-ink/10 bg-white">
              <div className="flex justify-between items-center mb-4 font-mono text-sm">
                <span>Estimated Matrix Total</span>
                <span className="font-bold">${cartTotal.toFixed(2)}</span>
              </div>
              <button 
                onClick={() => alert("Simulated secure transactional handoff initiated.")} 
                className="w-full bg-ink text-canvas py-4 text-xs font-mono uppercase tracking-widest transition-colors hover:bg-mutedEarth"
              >
                Proceed to Checkout
              </button>
            </div>
          )}
        </div>
      </div>
    </import React, { useState } from 'react';
import { CartProvider, useCart } from './context/CartContext';
import { Shop } from './pages/Shop';
import { Visualizer } from './pages/Visualizer';
import { CartDrawer } from './components/CartDrawer';
import { PaintColor } from './data/paintData';

const AppContent: React.FC = () => {
  const [currentPage, setCurrentPage] = useState<'shop' | 'visualizer'>('shop');
  const [selectedPaint, setSelectedPaint] = useState<PaintColor | undefined>(undefined);
  const { items, setCartOpen } = useCart();

  const handleRouteToVisualizer = (paint: PaintColor) => {
    setSelectedPaint(paint);
    setCurrentPage('visualizer');
  };

  return (
    <div className="bg-canvas min-h-screen text-ink antialiased">
      {/* Top Application Bar Nav System */}
      <nav className="w-full border-b border-ink/5 py-4 px-6 md:px-12 flex justify-between items-center bg-white/80 backdrop-blur-md sticky top-0 z-40">
        <div className="flex items-center gap-8">
          <span className="font-serif font-bold text-xl tracking-tighter cursor-pointer" onClick={() => setCurrentPage('shop')}>
            ATELIER OCHRE
          </span>
          <div className="flex gap-4 text-xs font-mono uppercase tracking-wider">
            <button onClick={() => setCurrentPage('shop')} className={`hover:text-mutedEarth ${currentPage === 'shop' ? 'font-bold underline underline-offset-4' : ''}`}>Shop</button>
            <button onClick={() => setCurrentPage('visualizer')} className={`hover:text-mutedEarth ${currentPage === 'visualizer' ? 'font-bold underline underline-offset-4' : ''}`}>Visualizer Space</button>
          </div>
        </div>

        <button onClick={() => setCartOpen(true)} className="relative font-mono text-xs uppercase tracking-widest flex items-center gap-2">
          Cart <span>({items.reduce((acc, i) => acc + i.quantity, 0)})</span>
        </button>
      </nav>

      {/* Pages Router Conditional Render Tree */}
      {currentPage === 'shop' ? (
        <Shop onNavigateToVisualizer={handleRouteToVisualizer} />
      ) : (
        <Visualizer initialColor={selectedPaint} />
      )}

      {/* Cart Drawer Canvas Node Mount */}
      <CartDrawer />
    </div>
  );
};

export default function App() {
  return (
    <CartProvider>
      <AppContent />
    </CartProvider>
  );
}




     

