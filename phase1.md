# PRD: Development Perception Platform
## Phase 0 & 1: MVP Implementation

**Target: Functional prototype within 4-6 hours of LLM agent development**

---

## Project Overview

### Purpose
A web platform demonstrating how AI image editing can bridge the gap between planning objections and development proposals. Users can visualize alternative architectural approaches to real proposed developments.

### Core Hypothesis
- Planning objections are often aesthetic rather than substantive
- Visual experimentation helps communities articulate design preferences
- Developers could gain support through better architectural design choices

---

## Phase 0: Proof of Concept (Hours 1-4)

### Goal
Single working page that demonstrates core AI image editing functionality with one real development.

### Technical Stack
- **Frontend Framework:** React with TypeScript
- **Styling:** Tailwind CSS
- **Backend/Database:** Convex
- **AI Image Processing:** fal.ai API (`fal-ai/flux/dev/image-to-image`)
- **Hosting:** Vercel
- **State Management:** React hooks (useState, useEffect)

### Features

#### 1. Single Development Display
**Requirements:**
- Display one hardcoded development
- Show 2-3 CGI images in a gallery
- Include basic development information:
  - Name
  - Location
  - Key stats (units, height, type)
  - Link to planning application

**Data Structure:**
```typescript
interface Development {
  id: string;
  name: string;
  location: string;
  planningAppUrl: string;
  stats: {
    units: number;
    height: string;
    type: string;
  };
  images: Array<{
    url: string;
    caption: string;
  }>;
  description: string;
}
```

**Implementation Notes:**
- Hardcode development data in a constants file
- Use responsive image gallery component
- Mobile-first design

#### 2. Preset AI Transformations
**Three Initial Presets:**

1. **"More Traditional"**
   - Prompt: "Transform this modern building to have traditional architectural elements: use brick or stone facade, add classical detailing, pitched roofs, sash windows, cornices and traditional proportions. Keep the same building footprint and height."

2. **"Add Greenery"**
   - Prompt: "Add extensive greenery and plants to this building: vertical gardens on the facade, plants on every balcony, green roof with vegetation, trees at street level, living walls. Make it look lush and green."

3. **"More Contextual"**
   - Prompt: "Redesign this building to match the architectural style and materials of surrounding Victorian/Georgian buildings: match the facade colors, window styles, building heights, and street rhythm of neighboring structures."

**UI Requirements:**
- Three clearly labeled buttons
- Loading state while AI processes (show spinner + estimated time)
- Disable buttons during processing
- Clear visual feedback

#### 3. Custom Prompt Editor
**Requirements:**
- Text area for custom editing instructions
- Character limit: 500 characters
- "Generate" button
- Clear/reset button
- Example prompts shown as placeholder text

**Example Prompts to Display:**
- "Make it 5 stories shorter"
- "Change facade to glass and steel"
- "Add retail spaces on ground floor"
- "Make it look like surrounding buildings"

#### 4. Before/After Comparison
**Requirements:**
- Side-by-side comparison view
- Slider component to reveal before/after
- Labels: "Original" and "AI Modified"
- Download button for both images
- "Try Another Edit" button to return

**Implementation:**
- Use react-compare-image or similar library
- Ensure mobile responsiveness
- Keyboard navigation support

#### 5. Image Processing Pipeline
**fal.ai Integration:**

```typescript
interface ImageEditRequest {
  imageUrl: string;
  prompt: string;
  strength?: number; // 0.1 to 1.0, default 0.8
}

interface ImageEditResponse {
  imageUrl: string;
  seed: number;
  processingTime: number;
}
```

**API Call Pattern:**
```typescript
const response = await fal.subscribe("fal-ai/flux/dev/image-to-image", {
  input: {
    image_url: originalImageUrl,
    prompt: editPrompt,
    strength: 0.75,
    guidance_scale: 7.5,
    num_inference_steps: 28
  }
});
```

**Error Handling:**
- Timeout after 60 seconds
- Retry logic (max 2 retries)
- User-friendly error messages
- Fallback to original image on failure

#### 6. Storage Strategy (Phase 0)
**Minimal Storage:**
- Original images: Hosted on public CDN or hardcoded URLs
- Generated images: Return URL from fal.ai, display immediately
- No persistence: Users lose edits on refresh (acceptable for MVP)
- Browser memory only

**Cost Optimization:**
- No database writes in Phase 0
- No file storage costs
- Only pay for API calls (~$0.05-0.10 per generation)

### Page Structure

```
Header
├─ Site Title: "Development Redesign Lab"
├─ Tagline: "Visualize better planning outcomes"
└─ About (modal)

Development Section
├─ Development Name & Info
├─ Original Images Gallery
└─ Planning Application Link

Editor Section
├─ Selected Image Display
├─ Preset Buttons (3)
├─ Custom Prompt Textarea
├─ Generate Button
└─ Loading State

Results Section (conditional)
├─ Before/After Slider
├─ Download Buttons
└─ Try Another Edit Button

Footer
├─ Credits
├─ About the Project
└─ GitHub Link
```

### Development Data Source

**First Development Selection Criteria:**
- Publicly available CGI images
- Visible planning objections online
- Controversial enough to be interesting
- Good quality source images (high res, clear)

**Suggested First Development:**
Pick one from recent major applications in London, Manchester, or Birmingham with public CGI renders available.

### Success Criteria for Phase 0
- [ ] Page loads and displays development
- [ ] All three presets generate modified images
- [ ] Custom prompts work
- [ ] Before/after comparison is smooth
- [ ] Mobile responsive
- [ ] No console errors
- [ ] Processing time under 30 seconds per image

---

## Phase 1: Enhanced MVP (Days 1-3)

### Goal
Expand to multiple developments, add persistence, improve UX, add basic brownfield explorer.

### New Features

#### 1. Multiple Developments (5 total)
**Requirements:**
- Gallery/grid view of all developments
- Click to view individual development
- Filter by location (dropdown)
- Simple routing (/ for gallery, /development/:id for detail)

**Data Structure Enhancement:**
```typescript
interface Development {
  // ... existing fields
  objections: Array<{
    category: 'height' | 'materials' | 'character' | 'other';
    text: string;
    count: number; // how many similar objections
  }>;
  thumbnailUrl: string;
  status: 'approved' | 'rejected' | 'pending';
}
```

**Development Curation:**
- Find 4 more developments with public CGI
- Ensure geographic diversity
- Mix of scales and styles
- Gather 3-5 representative objections per development from planning documents

#### 2. Objection-Based Generation
**Requirements:**
- Display actual objections from planning docs
- "Address This Objection" button next to each
- Auto-generate prompt based on objection text
- Show objection alongside before/after

**Implementation:**
```typescript
interface Objection {
  category: string;
  text: string; // original objection quote
  aiPrompt: string; // translated to image edit instruction
}

// Example transformation:
// Objection: "The red brick is out of character"
// AI Prompt: "Change the facade from red brick to materials matching surrounding Victorian terraces, use yellow/brown brick or stone"
```

**Objection Categories:**
1. Height/Scale
2. Materials/Facade
3. Character/Style
4. Density

#### 3. Draw-to-Edit Tool
**Requirements:**
- Canvas overlay on image
- Simple brush tool (adjustable size)
- Mask the area to edit
- Text prompt for changes to masked area
- Clear mask button
- Visual feedback showing masked area

**Technical Implementation:**
- Use HTML5 Canvas for drawing
- Convert mask to base64
- Send masked image + prompt to fal.ai inpainting model
- Use `fal-ai/flux-pro/v1.1-ultra` with inpainting support

**UX Flow:**
1. User selects image
2. Clicks "Draw to Edit" mode
3. Draws over area to modify
4. Enters prompt describing desired change
5. AI modifies only masked area
6. Show result

#### 4. Persistent Storage (Convex)
**Schema:**

```typescript
// convex/schema.ts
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
    objections: v.array(v.object({
      category: v.string(),
      text: v.string(),
      count: v.number(),
    })),
    status: v.string(),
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

**Storage Strategy:**
- Store original development data in Convex
- Store generated image URLs (from fal.ai CDN)
- Cache popular edits to reduce API costs
- Show "Previous Edits" gallery before generating new ones

#### 5. Brownfield Explorer (Basic)
**Requirements:**
- New page/tab: "Explore Brownfield Sites"
- MapLibre map component
- Load brownfield data from planning.data.gov.uk API
- Click site to see details
- "Envision Development Here" button (leads to image upload)

**Map Setup:**
```typescript
interface BrownfieldSite {
  id: string;
  name: string;
  coordinates: [number, number]; // [lng, lat]
  area: number; // hectares
  ownership: string;
  planningStatus: string;
  constraints: string[];
}
```

**API Integration:**
- Fetch from: `https://www.planning.data.gov.uk/entity.json?dataset=brownfield-land`
- Parse GeoJSON
- Display as map markers
- Filter by area size, location

**Phase 1 Brownfield Features:**
- Map display only
- Site information popup
- Link to planning.data.gov.uk for details
- (Image editing of brownfield sites postponed to Phase 2)

#### 6. Enhanced UI/UX

**Navigation:**
- Header with tabs: "Developments" | "Brownfield Explorer" | "About"
- Breadcrumbs for deep pages
- Back button

**Gallery Improvements:**
- Grid of development cards
- Hover states
- Quick stats visible
- "X objections filed" badge
- Status indicator (approved/rejected/pending)

**Editing Improvements:**
- Prompt history (last 5 prompts)
- "Popular prompts" suggestions
- Estimated processing time before generation
- Progress bar during generation
- Better error messages

**Results Improvements:**
- Share button (copy link with query params)
- Gallery of all edits for this development
- Upvote favorite edits (simple counter)
- Download high-res button

#### 7. Cost Management

**Caching Strategy:**
```typescript
// Check if this exact edit exists before calling API
const cachedEdit = await ctx.db
  .query("edits")
  .withIndex("by_development", (q) =>
    q.eq("developmentId", developmentId)
  )
  .filter((q) =>
    q.eq(q.field("prompt"), prompt)
  )
  .first();

if (cachedEdit) {
  return cachedEdit.editedImageUrl;
}

// Otherwise, generate new edit
```

**Rate Limiting:**
- 5 edits per session (browser storage counter)
- Show remaining edits counter
- Encourage exploring existing edits first
- After limit: "Share this site to unlock more edits"

**Cost Projection:**
- With caching: ~50% reduction in API calls
- Expected: $10-20/month for 100 active users
- Scaling plan: Add rate limits, consider premium tier

### Success Criteria for Phase 1
- [ ] 5 developments live with real data
- [ ] Gallery view functional
- [ ] Objection-based generation works
- [ ] Draw-to-edit tool functional
- [ ] Brownfield map displays correctly
- [ ] Persistent storage working
- [ ] Caching reduces duplicate API calls
- [ ] Mobile responsive
- [ ] Load time under 3 seconds
- [ ] No breaking bugs

---

## Technical Implementation Guide

### File Structure
```
/
├── convex/
│   ├── schema.ts
│   ├── developments.ts (queries)
│   └── edits.ts (mutations)
├── src/
│   ├── components/
│   │   ├── DevelopmentCard.tsx
│   │   ├── ImageGallery.tsx
│   │   ├── PresetButtons.tsx
│   │   ├── CustomPromptEditor.tsx
│   │   ├── BeforeAfterSlider.tsx
│   │   ├── DrawToEdit.tsx
│   │   └── BrownfieldMap.tsx
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── DevelopmentDetail.tsx
│   │   └── BrownfieldExplorer.tsx
│   ├── lib/
│   │   ├── fal-client.ts
│   │   └── constants.ts
│   ├── types/
│   │   └── index.ts
│   └── App.tsx
├── public/
│   └── (development images if self-hosted)
└── package.json
```

### Environment Variables
```bash
VITE_FAL_API_KEY=your_fal_key
CONVEX_DEPLOYMENT=your_convex_deployment
VITE_PLANNING_DATA_API=https://www.planning.data.gov.uk
```

### Key Dependencies
```json
{
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "@fal-ai/serverless-client": "^0.14.0",
    "convex": "^1.16.0",
    "react-router-dom": "^6.22.0",
    "maplibre-gl": "^4.0.0",
    "react-compare-image": "^3.4.0",
    "lucide-react": "^0.263.1"
  }
}
```

---

## Testing Checklist

### Phase 0
- [ ] Preset edits generate successfully
- [ ] Custom prompts work
- [ ] Before/after slider smooth
- [ ] Error handling for failed API calls
- [ ] Loading states display correctly
- [ ] Mobile responsive (test on phone)
- [ ] Images load quickly
- [ ] Download buttons work

### Phase 1
- [ ] All 5 developments load
- [ ] Navigation between developments works
- [ ] Objection-based generation works
- [ ] Draw-to-edit produces correct results
- [ ] Map loads brownfield data
- [ ] Caching prevents duplicate API calls
- [ ] Rate limiting enforced
- [ ] Data persists in Convex
- [ ] No memory leaks

---

## Deployment Steps

### Phase 0
1. Set up Convex project (convex dev)
2. Add fal.ai API key to environment
3. Deploy to Vercel
4. Test production build
5. Share link for feedback

### Phase 1
1. Migrate development data to Convex
2. Test all API integrations
3. Enable Convex production mode
4. Configure custom domain (optional)
5. Set up analytics (Plausible/Simple Analytics)
6. Soft launch to planning communities

---

## Success Metrics

### Engagement
- Number of edits generated
- Most popular preset
- Custom prompt usage rate
- Time spent on site
- Return visitor rate

### Technical
- API success rate (target: >95%)
- Average generation time (target: <20s)
- Cache hit rate (target: >40%)
- Error rate (target: <2%)

### Cost
- Cost per user (target: <$0.20)
- API calls per session (target: <3)
- Bandwidth usage

---

## Known Limitations & Future Work

### Phase 0-1 Limitations
- No user accounts (anonymous only)
- No social features
- Limited to 5 developments
- Basic brownfield explorer (no editing)
- No comparison between multiple edits
- No integration with actual planning processes

### Planned for Phase 2+ (See separate document)
- User accounts and galleries
- Community voting
- Developer toolkit
- Full brownfield development editor
- Advanced AI features
- Mobile app
- Integration with planning consultations
