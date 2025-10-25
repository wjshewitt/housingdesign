# Development Perception Platform - Agent Instructions

**Project:** Development Redesign Lab (working title)
**Goal:** Build a web platform for AI-powered editing of planning development CGI images
**Timeline:** Phase 0 in 4-6 hours, Phase 1 in 2-3 days
**Stack:** React + TypeScript + Convex + fal.ai + MapLibre

---

## Project Context

### What We're Building
A platform that allows users to:
1. View proposed planning developments with their CGI renders
2. Use AI to transform those images (e.g., "make it more traditional")
3. Address specific planning objections through visual edits
4. Explore brownfield sites and envision developments

### Why It Matters
- Planning objections are often aesthetic but hard to articulate
- Developers could gain support with better design
- Communities need tools to visualize alternatives
- Bridges gap between "yes vs. no" to "yes, but designed like this"

### Core Hypothesis
Many planning objections are about design, not density. If communities could see better-designed alternatives, support would increase.

---

## Technical Architecture

### Stack Overview
```
Frontend:  React 18 + TypeScript + Vite
Styling:   Tailwind CSS
Backend:   Convex (serverless, real-time DB)
AI:        fal.ai (image-to-image editing)
Maps:      MapLibre GL JS
Hosting:   Vercel
```

### Key Dependencies
```json
{
  "@fal-ai/serverless-client": "^0.14.0",
  "convex": "^1.16.0",
  "react": "^18.3.1",
  "react-router-dom": "^6.22.0",
  "maplibre-gl": "^4.0.0",
  "react-compare-image": "^3.4.0",
  "lucide-react": "^0.263.1"
}
```

### Environment Variables Needed
```bash
VITE_FAL_API_KEY=          # fal.ai API key
CONVEX_DEPLOYMENT=         # Convex deployment URL
VITE_PLANNING_DATA_API=https://www.planning.data.gov.uk
```

---

## Phase 0: Minimal MVP (4-6 Hours)

### Objective
Single working page demonstrating AI image editing on one real development.

### What to Build

#### 1. Project Setup (30 mins)
```bash
npm create vite@latest dev-redesign-lab -- --template react-ts
cd dev-redesign-lab
npm install

# Install dependencies
npm install @fal-ai/serverless-client convex react-router-dom maplibre-gl react-compare-image lucide-react

# Install Convex
npm install convex
npx convex dev
```

#### 2. File Structure
Create this structure:
```
src/
├── components/
│   ├── DevelopmentInfo.tsx      # Display dev details
│   ├── ImageGallery.tsx         # Show original CGIs
│   ├── PresetButtons.tsx        # 3 preset edit buttons
│   ├── CustomPromptEditor.tsx   # Text input for prompts
│   └── BeforeAfterSlider.tsx    # Compare original vs edited
├── lib/
│   ├── fal-client.ts            # fal.ai API wrapper
│   ├── constants.ts             # Hardcoded development data
│   └── types.ts                 # TypeScript interfaces
├── App.tsx                      # Main component
└── main.tsx                     # Entry point
```

#### 3. Core Components to Implement

**A. Constants File (`lib/constants.ts`)**
```typescript
export const DEMO_DEVELOPMENT = {
  id: "demo-1",
  name: "Example Tower, Camden",
  location: "Camden, London",
  planningAppUrl: "https://example-planning-portal.gov.uk/123456",
  stats: {
    units: 150,
    height: "15 stories",
    type: "Residential"
  },
  images: [
    {
      url: "https://example.com/cgi-1.jpg", // REPLACE with real CGI
      caption: "Street view"
    },
    {
      url: "https://example.com/cgi-2.jpg", // REPLACE with real CGI
      caption: "Context view"
    }
  ],
  description: "Proposed residential development in Camden..."
};

export const PRESETS = {
  traditional: {
    label: "More Traditional",
    prompt: "Transform this modern building to have traditional architectural elements: brick or stone facade, classical detailing, pitched roofs, sash windows, cornices. Keep the same footprint and height."
  },
  green: {
    label: "Add Greenery",
    prompt: "Add extensive greenery to this building: vertical gardens on facade, plants on balconies, green roof with vegetation, trees at street level, living walls. Make it lush and green."
  },
  contextual: {
    label: "More Contextual",
    prompt: "Redesign this building to match surrounding Victorian/Georgian buildings: match facade colors, window styles, building heights, and street rhythm of neighboring structures."
  }
};
```

**B. fal.ai Client (`lib/fal-client.ts`)**
```typescript
import * as fal from "@fal-ai/serverless-client";

fal.config({
  credentials: import.meta.env.VITE_FAL_API_KEY,
});

export interface ImageEditRequest {
  imageUrl: string;
  prompt: string;
  strength?: number;
}

export interface ImageEditResponse {
  imageUrl: string;
  timeTaken: number;
}

export async function editImage(
  request: ImageEditRequest
): Promise<ImageEditResponse> {
  const startTime = Date.now();

  const result = await fal.subscribe("fal-ai/flux/dev/image-to-image", {
    input: {
      image_url: request.imageUrl,
      prompt: request.prompt,
      strength: request.strength || 0.75,
      guidance_scale: 7.5,
      num_inference_steps: 28,
    },
    logs: true,
    onQueueUpdate: (update) => {
      if (update.status === "IN_PROGRESS") {
        console.log("Processing...", update.logs);
      }
    },
  });

  const timeTaken = Date.now() - startTime;

  return {
    imageUrl: result.data.images[0].url,
    timeTaken,
  };
}
```

**C. Main App Component (`App.tsx`)**
```typescript
import { useState } from "react";
import { DEMO_DEVELOPMENT, PRESETS } from "./lib/constants";
import { editImage } from "./lib/fal-client";
import DevelopmentInfo from "./components/DevelopmentInfo";
import PresetButtons from "./components/PresetButtons";
import CustomPromptEditor from "./components/CustomPromptEditor";
import BeforeAfterSlider from "./components/BeforeAfterSlider";

export default function App() {
  const [selectedImage, setSelectedImage] = useState(DEMO_DEVELOPMENT.images[0]);
  const [editedImageUrl, setEditedImageUrl] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleEdit = async (prompt: string) => {
    setIsLoading(true);
    setError(null);

    try {
      const result = await editImage({
        imageUrl: selectedImage.url,
        prompt,
      });
      setEditedImageUrl(result.imageUrl);
    } catch (err) {
      setError("Failed to generate edit. Please try again.");
      console.error(err);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-gray-50">
      <header className="bg-white shadow-sm">
        <div className="max-w-7xl mx-auto px-4 py-6">
          <h1 className="text-3xl font-bold">Development Redesign Lab</h1>
          <p className="text-gray-600 mt-2">Visualize better planning outcomes</p>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 py-8">
        <DevelopmentInfo development={DEMO_DEVELOPMENT} />

        <div className="mt-8 grid grid-cols-1 lg:grid-cols-2 gap-8">
          <div>
            <h2 className="text-xl font-semibold mb-4">Original Design</h2>
            <img
              src={selectedImage.url}
              alt={selectedImage.caption}
              className="w-full rounded-lg shadow-md"
            />

            <div className="mt-6">
              <h3 className="font-semibold mb-3">Try a Preset Edit:</h3>
              <PresetButtons
                presets={PRESETS}
                onSelectPreset={handleEdit}
                disabled={isLoading}
              />
            </div>

            <div className="mt-6">
              <CustomPromptEditor
                onSubmit={handleEdit}
                disabled={isLoading}
              />
            </div>
          </div>

          <div>
            {isLoading && (
              <div className="flex items-center justify-center h-96">
                <div className="text-center">
                  <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto"></div>
                  <p className="mt-4 text-gray-600">Generating edit...</p>
                  <p className="text-sm text-gray-500">This usually takes 15-30 seconds</p>
                </div>
              </div>
            )}

            {error && (
              <div className="bg-red-50 border border-red-200 rounded-lg p-4">
                <p className="text-red-800">{error}</p>
              </div>
            )}

            {editedImageUrl && !isLoading && (
              <div>
                <h2 className="text-xl font-semibold mb-4">AI-Modified Design</h2>
                <BeforeAfterSlider
                  beforeImage={selectedImage.url}
                  afterImage={editedImageUrl}
                />
                <div className="mt-4 flex gap-3">
                  <button
                    onClick={() => setEditedImageUrl(null)}
                    className="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
                  >
                    Try Another Edit
                  </button>
                  <a
                    href={editedImageUrl}
                    download
                    className="px-4 py-2 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300"
                  >
                    Download
                  </a>
                </div>
              </div>
            )}
          </div>
        </div>
      </main>
    </div>
  );
}
```

**D. Preset Buttons Component**
```typescript
// components/PresetButtons.tsx
interface Preset {
  label: string;
  prompt: string;
}

interface PresetButtonsProps {
  presets: Record<string, Preset>;
  onSelectPreset: (prompt: string) => void;
  disabled: boolean;
}

export default function PresetButtons({ presets, onSelectPreset, disabled }: PresetButtonsProps) {
  return (
    <div className="flex flex-col gap-2">
      {Object.entries(presets).map(([key, preset]) => (
        <button
          key={key}
          onClick={() => onSelectPreset(preset.prompt)}
          disabled={disabled}
          className="px-4 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-300 disabled:cursor-not-allowed text-left"
        >
          {preset.label}
        </button>
      ))}
    </div>
  );
}
```

**E. Custom Prompt Editor**
```typescript
// components/CustomPromptEditor.tsx
import { useState } from "react";

interface CustomPromptEditorProps {
  onSubmit: (prompt: string) => void;
  disabled: boolean;
}

export default function CustomPromptEditor({ onSubmit, disabled }: CustomPromptEditorProps) {
  const [prompt, setPrompt] = useState("");

  const handleSubmit = () => {
    if (prompt.trim()) {
      onSubmit(prompt);
    }
  };

  return (
    <div>
      <h3 className="font-semibold mb-3">Or Describe Your Own Changes:</h3>
      <textarea
        value={prompt}
        onChange={(e) => setPrompt(e.target.value)}
        placeholder="E.g., Make it 5 stories shorter, or Add retail on ground floor..."
        className="w-full p-3 border border-gray-300 rounded-lg resize-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        rows={4}
        maxLength={500}
        disabled={disabled}
      />
      <div className="mt-2 flex justify-between items-center">
        <span className="text-sm text-gray-500">{prompt.length}/500</span>
        <button
          onClick={handleSubmit}
          disabled={disabled || !prompt.trim()}
          className="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 disabled:bg-gray-300 disabled:cursor-not-allowed"
        >
          Generate
        </button>
      </div>
    </div>
  );
}
```

**F. Before/After Slider**
```typescript
// components/BeforeAfterSlider.tsx
import ReactCompareImage from "react-compare-image";

interface BeforeAfterSliderProps {
  beforeImage: string;
  afterImage: string;
}

export default function BeforeAfterSlider({ beforeImage, afterImage }: BeforeAfterSliderProps) {
  return (
    <div className="rounded-lg overflow-hidden shadow-md">
      <ReactCompareImage
        leftImage={beforeImage}
        rightImage={afterImage}
        leftImageLabel="Original"
        rightImageLabel="AI Modified"
        sliderLineColor="#3B82F6"
      />
    </div>
  );
}
```

#### 4. Finding First Development

**Agent Task:** Find a real UK planning development with:
- Publicly available CGI renders (high quality)
- Active/recent planning application
- Visible objections (search planning portal)
- Interesting architectural features

**Suggested sources:**
- Planning applications for major UK cities (London, Manchester, Birmingham)
- Look for "Major Applications" section
- Check planning committee reports (have CGIs)
- Example search: "London planning application CGI residential tower 2024"

**What you need:**
1. 2-3 CGI image URLs (must be high quality, public)
2. Planning application number and URL
3. Development name and location
4. Basic stats (units, height, type)

#### 5. Testing Checklist

Before considering Phase 0 complete:
- [ ] Page loads without errors
- [ ] Development info displays correctly
- [ ] All 3 presets generate images
- [ ] Custom prompts work
- [ ] Before/after slider smooth
- [ ] Loading states show correctly
- [ ] Error handling works (try invalid image URL)
- [ ] Mobile responsive (test in dev tools)
- [ ] Images download correctly
- [ ] Can try multiple edits in sequence

---

## Phase 1: Multi-Development + Persistence (Days 1-3)

### Objective
Expand to 5 developments, add Convex database, implement objection-based edits, basic brownfield map.

### Convex Setup

#### 1. Initialize Convex
```bash
npx convex dev
```

#### 2. Schema (`convex/schema.ts`)
```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  developments: defineTable({
    name: v.string(),
    location: v.string(),
    planningAppUrl: v.string(),
    stats: v.object({
      units: v.number(),
      height: v.string(),
      type: v.string(),
    }),
    images: v.array(v.object({
      url: v.string(),
      caption: v.string(),
    })),
    description: v.string(),
    objections: v.array(v.object({
      category: v.string(),
      text: v.string(),
      count: v.number(),
    })),
    status: v.string(),
    thumbnailUrl: v.string(),
  }),

  edits: defineTable({
    developmentId: v.id("developments"),
    originalImageUrl: v.string(),
    editedImageUrl: v.string(),
    prompt: v.string(),
    presetType: v.optional(v.string()),
    createdAt: v.number(),
  }).index("by_development", ["developmentId"]),
});
```

#### 3. Queries (`convex/developments.ts`)
```typescript
import { query } from "./_generated/server";

export const list = query({
  handler: async (ctx) => {
    return await ctx.db.query("developments").collect();
  },
});

export const get = query({
  args: { id: v.id("developments") },
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);
  },
});
```

#### 4. Mutations (`convex/edits.ts`)
```typescript
import { mutation, query } from "./_generated/server";
import { v } from "convex/values";

export const create = mutation({
  args: {
    developmentId: v.id("developments"),
    originalImageUrl: v.string(),
    editedImageUrl: v.string(),
    prompt: v.string(),
    presetType: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    // Check if this exact edit already exists (caching)
    const existing = await ctx.db
      .query("edits")
      .withIndex("by_development", (q) =>
        q.eq("developmentId", args.developmentId)
      )
      .filter((q) =>
        q.and(
          q.eq(q.field("prompt"), args.prompt),
          q.eq(q.field("originalImageUrl"), args.originalImageUrl)
        )
      )
      .first();

    if (existing) {
      return existing._id;
    }

    return await ctx.db.insert("edits", {
      ...args,
      createdAt: Date.now(),
    });
  },
});

export const listByDevelopment = query({
  args: { developmentId: v.id("developments") },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("edits")
      .withIndex("by_development", (q) =>
        q.eq("developmentId", args.developmentId)
      )
      .order("desc")
      .take(20);
  },
});
```

### New Components Needed

#### 1. Development Gallery (`pages/Home.tsx`)
```typescript
import { useQuery } from "convex/react";
import { api } from "../convex/_generated/api";
import { Link } from "react-router-dom";

export default function Home() {
  const developments = useQuery(api.developments.list);

  if (!developments) {
    return <div>Loading...</div>;
  }

  return (
    <div className="max-w-7xl mx-auto px-4 py-8">
      <h1 className="text-3xl font-bold mb-8">Proposed Developments</h1>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {developments.map((dev) => (
          <Link
            key={dev._id}
            to={`/development/${dev._id}`}
            className="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition"
          >
            <img
              src={dev.thumbnailUrl}
              alt={dev.name}
              className="w-full h-48 object-cover"
            />
            <div className="p-4">
              <h3 className="font-semibold text-lg">{dev.name}</h3>
              <p className="text-gray-600 text-sm">{dev.location}</p>
              <div className="mt-2 flex gap-2 text-xs text-gray-500">
                <span>{dev.stats.units} units</span>
                <span>•</span>
                <span>{dev.stats.height}</span>
              </div>
              {dev.objections.length > 0 && (
                <div className="mt-2">
                  <span className="inline-block px-2 py-1 bg-orange-100 text-orange-800 text-xs rounded">
                    {dev.objections.length} objection types
                  </span>
                </div>
              )}
            </div>
          </Link>
        ))}
      </div>
    </div>
  );
}
```

#### 2. Development Detail Page
Update App.tsx to use React Router and create separate detail page component.

#### 3. Objection-Based Generation
```typescript
// components/ObjectionsList.tsx
interface ObjectionsListProps {
  objections: Array<{
    category: string;
    text: string;
    count: number;
  }>;
  onAddressObjection: (objectionPrompt: string) => void;
  disabled: boolean;
}

export default function ObjectionsList({ objections, onAddressObjection, disabled }: ObjectionsListProps) {
  const generatePromptFromObjection = (objection: string): string => {
    // Simple prompt engineering based on objection text
    // This should be smarter in production
    if (objection.toLowerCase().includes("height")) {
      return "Reduce the building height by 30%, maintain proportions";
    }
    if (objection.toLowerCase().includes("brick") || objection.toLowerCase().includes("material")) {
      return "Change facade materials to match surrounding traditional buildings";
    }
    // ... more logic
    return `Address this concern: ${objection}`;
  };

  return (
    <div className="space-y-3">
      <h3 className="font-semibold">Common Objections:</h3>
      {objections.map((obj, idx) => (
        <div key={idx} className="border border-gray-200 rounded-lg p-4">
          <div className="flex justify-between items-start">
            <div className="flex-1">
              <span className="text-xs font-medium text-gray-500 uppercase">
                {obj.category}
              </span>
              <p className="mt-1 text-sm text-gray-700">"{obj.text}"</p>
              <span className="text-xs text-gray-500 mt-1">
                {obj.count} similar objections
              </span>
            </div>
            <button
              onClick={() => onAddressObjection(generatePromptFromObjection(obj.text))}
              disabled={disabled}
              className="ml-4 px-3 py-1 text-sm bg-purple-600 text-white rounded hover:bg-purple-700 disabled:bg-gray-300"
            >
              Address This
            </button>
          </div>
        </div>
      ))}
    </div>
  );
}
```

#### 4. Draw-to-Edit Tool
```typescript
// components/DrawToEdit.tsx
import { useRef, useState, useEffect } from "react";

interface DrawToEditProps {
  imageUrl: string;
  onGenerate: (maskedImageData: string, prompt: string) => void;
}

export default function DrawToEdit({ imageUrl, onGenerate }: DrawToEditProps) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [isDrawing, setIsDrawing] = useState(false);
  const [brushSize, setBrushSize] = useState(20);
  const [prompt, setPrompt] = useState("");
  const [imageLoaded, setImageLoaded] = useState(false);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const img = new Image();
    img.crossOrigin = "anonymous";
    img.onload = () => {
      canvas.width = img.width;
      canvas.height = img.height;
      ctx.drawImage(img, 0, 0);
      setImageLoaded(true);
    };
    img.src = imageUrl;
  }, [imageUrl]);

  const startDrawing = (e: React.MouseEvent<HTMLCanvasElement>) => {
    setIsDrawing(true);
    draw(e);
  };

  const stopDrawing = () => {
    setIsDrawing(false);
  };

  const draw = (e: React.MouseEvent<HTMLCanvasElement>) => {
    if (!isDrawing && e.type !== "mousedown") return;

    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const rect = canvas.getBoundingClientRect();
    const x = (e.clientX - rect.left) * (canvas.width / rect.width);
    const y = (e.clientY - rect.top) * (canvas.height / rect.height);

    ctx.globalCompositeOperation = "source-over";
    ctx.fillStyle = "rgba(255, 0, 0, 0.3)"; // Red mask overlay
    ctx.beginPath();
    ctx.arc(x, y, brushSize, 0, Math.PI * 2);
    ctx.fill();
  };

  const clearMask = () => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const img = new Image();
    img.crossOrigin = "anonymous";
    img.onload = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(img, 0, 0);
    };
    img.src = imageUrl;
  };

  const handleGenerate = () => {
    const canvas = canvasRef.current;
    if (!canvas || !prompt.trim()) return;

    const dataUrl = canvas.toDataURL("image/png");
    onGenerate(dataUrl, prompt);
  };

  return (
    <div className="space-y-4">
      <div className="border-2 border-dashed border-gray-300 rounded-lg overflow-hidden">
        <canvas
          ref={canvasRef}
          onMouseDown={startDrawing}
          onMouseMove={draw}
          onMouseUp={stopDrawing}
          onMouseLeave={stopDrawing}
          className="w-full cursor-crosshair"
          style={{ maxHeight: "600px" }}
        />
      </div>

      <div className="flex gap-4 items-center">
        <div className="flex-1">
          <label className="text-sm font-medium">Brush Size: {brushSize}px</label>
          <input
            type="range"
            min="5"
            max="50"
            value={brushSize}
            onChange={(e) => setBrushSize(Number(e.target.value))}
            className="w-full"
          />
        </div>
        <button
          onClick={clearMask}
          className="px-4 py-2 bg-gray-200 text-gray-800 rounded hover:bg-gray-300"
        >
          Clear Mask
        </button>
      </div>

      <div>
        <label className="block text-sm font-medium mb-2">
          What should change in the masked area?
        </label>
        <textarea
          value={prompt}
          onChange={(e) => setPrompt(e.target.value)}
          placeholder="E.g., Replace with traditional windows, Add balconies..."
          className="w-full p-3 border rounded-lg"
          rows={3}
        />
      </div>

      <button
        onClick={handleGenerate}
        disabled={!prompt.trim() || !imageLoaded}
        className="w-full px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 disabled:bg-gray-300"
      >
        Generate with Mask
      </button>
    </div>
  );
}
```

#### 5. Brownfield Map Component
```typescript
// components/BrownfieldMap.tsx
import { useEffect, useRef, useState } from "react";
import maplibregl from "maplibre-gl";
import "maplibre-gl/dist/maplibre-gl.css";

interface BrownfieldSite {
  type: "Feature";
  properties: {
    name: string;
    site_reference?: string;
    hectares?: number;
    ownership?: string;
  };
  geometry: {
    type: "Point";
    coordinates: [number, number];
  };
}

export default function BrownfieldMap() {
  const mapContainer = useRef<HTMLDivElement>(null);
  const map = useRef<maplibregl.Map | null>(null);
  const [selectedSite, setSelectedSite] = useState<BrownfieldSite | null>(null);

  useEffect(() => {
    if (!mapContainer.current || map.current) return;

    map.current = new maplibregl.Map({
      container: mapContainer.current,
      style: "https://tiles.openfreemap.org/styles/liberty",
      center: [-0.1276, 51.5074], // London
      zoom: 10,
    });

    map.current.on("load", async () => {
      if (!map.current) return;

      // Fetch brownfield data
      try {
        const response = await fetch(
          "https://www.planning.data.gov.uk/entity.json?dataset=brownfield-land&limit=100"
        );
        const data = await response.json();

        // Add source
        map.current.addSource("brownfield", {
          type: "geojson",
          data: {
            type: "FeatureCollection",
            features: data.entities || [],
          },
        });

        // Add layer
        map.current.addLayer({
          id: "brownfield-sites",
          type: "circle",
          source: "brownfield",
          paint: {
            "circle-radius": 6,
            "circle-color": "#f59e0b",
            "circle-stroke-width": 2,
            "circle-stroke-color": "#fff",
          },
        });

        // Add click handler
        map.current.on("click", "brownfield-sites", (e) => {
          if (!e.features || !e.features[0]) return;
          const feature = e.features[0] as unknown as BrownfieldSite;
          setSelectedSite(feature);
        });

        // Change cursor on hover
        map.current.on("mouseenter", "brownfield-sites", () => {
          if (map.current) map.current.getCanvas().style.cursor = "pointer";
        });

        map.current.on("mouseleave", "brownfield-sites", () => {
          if (map.current) map.current.getCanvas().style.cursor = "";
        });
      } catch (error) {
        console.error("Failed to load brownfield data:", error);
      }
    });

    return () => {
      map.current?.remove();
    };
  }, []);

  return (
    <div className="relative">
      <div ref={mapContainer} className="w-full h-[600px] rounded-lg" />

      {selectedSite && (
        <div className="absolute top-4 right-4 bg-white rounded-lg shadow-lg p-4 max-w-sm">
          <button
            onClick={() => setSelectedSite(null)}
            className="absolute top-2 right-2 text-gray-500 hover:text-gray-700"
          >
            ✕
          </button>
          <h3 className="font-semibold text-lg mb-2">
            {selectedSite.properties.name || "Unnamed Site"}
          </h3>
          {selectedSite.properties.hectares && (
            <p className="text-sm text-gray-600">
              Area: {selectedSite.properties.hectares} hectares
            </p>
          )}
          {selectedSite.properties.ownership && (
            <p className="text-sm text-gray-600">
              Ownership: {selectedSite.properties.ownership}
            </p>
          )}
          <button
            className="mt-4 w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
            onClick={() => {
              // TODO: Implement envision development flow
              console.log("Envision development on:", selectedSite);
            }}
          >
            Envision Development
          </button>
        </div>
      )}
    </div>
  );
}
```

### Data Collection Tasks

**Agent Instructions: Find 4 more developments**

For each development, gather:
1. **Name & Location**
2. **Planning Application URL** (must be public)
3. **2-3 High-Quality CGI Images** (URLs or downloadable)
4. **Stats:** units, height, type
5. **3-5 Representative Objections** from planning documents

**Where to look:**
- London: https://www.london.gov.uk/what-we-do/planning/planning-applications-database
- Birmingham: https://pa.birmingham.gov.uk/online-applications/
- Manchester: https://pa.manchester.gov.uk/online-applications/
- Other councils: Search "[city] planning applications"

**Objection extraction:**
- Look for planning committee reports
- Search for "representations" or "objections" sections
- Copy verbatim quotes from residents
- Categorize: height, materials, character, density, other

**Geographic diversity target:**
- 1 London
- 1 Manchester/Liverpool
- 1 Birmingham/Midlands
- 1 Bristol/South West
- 1 Edinburgh/Glasgow (if possible)

### Caching Implementation

Add this to the edit flow to check cache first:

```typescript
// Before calling fal.ai
const existingEdit = await convex.query(api.edits.findExact, {
  developmentId,
  originalImageUrl: selectedImage.url,
  prompt: prompt,
});

if (existingEdit) {
  // Use cached result
  setEditedImageUrl(existingEdit.editedImageUrl);
  return;
}

// Otherwise, generate new edit
const result = await editImage({...});

// Save to cache
await convex.mutation(api.edits.create, {
  developmentId,
  originalImageUrl: selectedImage.url,
  editedImageUrl: result.imageUrl,
  prompt,
});
```

### Rate Limiting

Implement simple browser-based rate limiting:

```typescript
// lib/rate-limit.ts
const EDITS_PER_SESSION = 5;
const STORAGE_KEY = "edit_count";

export function getRemainingEdits(): number {
  const count = parseInt(localStorage.getItem(STORAGE_KEY) || "0");
  return Math.max(0, EDITS_PER_SESSION - count);
}

export function incrementEditCount(): boolean {
  const current = parseInt(localStorage.getItem(STORAGE_KEY) || "0");
  if (current >= EDITS_PER_SESSION) {
    return false; // Rate limit exceeded
  }
  localStorage.setItem(STORAGE_KEY, String(current + 1));
  return true;
}

export function resetEditCount(): void {
  localStorage.removeItem(STORAGE_KEY);
}
```

Use in App:
```typescript
const handleEdit = async (prompt: string) => {
  const remaining = getRemainingEdits();

  if (remaining <= 0) {
    setError("You've used your 5 free edits. Share the site to unlock more!");
    return;
  }

  if (!incrementEditCount()) {
    setError("Rate limit exceeded");
    return;
  }

  // ... proceed with edit
};
```

---

## Agent Best Practices

### Code Quality
- **TypeScript strict mode:** Enable in tsconfig.json
- **Error handling:** Try-catch all async operations
- **Loading states:** Always show loading UI during API calls
- **Responsive design:** Mobile-first with Tailwind breakpoints
- **Accessibility:** ARIA labels, keyboard navigation, alt text

### Performance
- **Image optimization:** Use appropriate sizes
