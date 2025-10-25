# PRD: Development Perception Platform
## Phase 2+: Advanced Features & Scaling

**Target: Post-MVP validation, weeks 2-12**

---

## Overview

This document outlines features for expansion after successful MVP validation. Implement these features based on:
- User feedback and usage patterns
- Demonstrated product-market fit
- Available resources and budget
- Strategic priorities

**Prerequisites:** Phase 0-1 complete, active user base, validated core concept

---

## Phase 2: Community Features (Weeks 2-4)

### 1. User Accounts & Profiles

**Purpose:** Enable saved work, attribution, and community building

**Features:**
- Email/social login (Clerk or Auth0)
- User profile pages
- Personal gallery of saved edits
- Edit history with timestamps
- Public/private edit toggle

**Database Schema:**
```typescript
users: defineTable({
  email: v.string(),
  name: v.string(),
  avatar: v.optional(v.string()),
  createdAt: v.number(),
}),

userEdits: defineTable({
  userId: v.id("users"),
  editId: v.id("edits"),
  isPublic: v.boolean(),
  title: v.optional(v.string()),
  description: v.optional(v.string()),
})
  .index("by_user", ["userId"])
  .index("by_public", ["isPublic"]),
```

**Implementation Notes:**
- Optional accounts (allow anonymous use)
- Link to claim anonymous edits
- Export data functionality
- Account deletion/GDPR compliance

### 2. Community Voting & Preferences

**Purpose:** Surface community design preferences, identify patterns

**Features:**
- Upvote/downvote edits
- "Would support this" button
- Comments on edits (optional, moderated)
- Trending edits page
- Most popular style by development

**Data Collection:**
```typescript
votes: defineTable({
  userId: v.optional(v.id("users")),
  editId: v.id("edits"),
  voteType: v.union(v.literal("up"), v.literal("down")),
  createdAt: v.number(),
})
  .index("by_edit", ["editId"])
  .index("by_user", ["userId"]),

preferences: defineTable({
  developmentId: v.id("developments"),
  category: v.string(), // "materials", "height", "style"
  preference: v.string(), // "traditional", "modern", etc.
  voteCount: v.number(),
})
  .index("by_development", ["developmentId"]),
```

**Visualization:**
- Preference heatmaps per development
- "Community wants X% more traditional" insights
- Style preference charts
- Geographic preference patterns

### 3. Social Sharing

**Purpose:** Viral growth, broader reach

**Features:**
- Share individual edits (unique URLs)
- Embed edits in external sites (iframe)
- Social media preview cards (Open Graph)
- "Compare two edits" shareable links
- Download high-res for presentations

**Implementation:**
- Generate share URLs: `site.com/edit/[edit-id]`
- Twitter/Meta preview tags
- Copy link button
- WhatsApp/email share
- QR codes for physical planning meetings

### 4. Edit Collections & Comparisons

**Purpose:** Enable systematic comparison of design approaches

**Features:**
- Create "collections" of edits
- Side-by-side comparison (up to 4)
- "Evolution" view showing progression
- Community-curated collections
- "Best of" galleries by category

**Use Cases:**
- "Different approaches to height reduction"
- "Material alternatives for [development]"
- "Before/after/community preference"
- "Objection responses compared"

---

## Phase 3: Advanced AI & Editing (Weeks 5-8)

### 1. Multi-Stage Editing Workflow

**Purpose:** Allow iterative refinement, compound edits

**Features:**
- Edit history with branching
- Apply multiple edits sequentially
- Undo/redo individual changes
- "Start from this edit" button
- Blend two edits together

**Technical:**
- Store edit chain in database
- Re-apply edits in sequence
- Cache intermediate steps
- Version control for images

### 2. Advanced Masking & Inpainting

**Purpose:** Precise control over edit areas

**Features:**
- Polygon selection tool
- Magic wand (AI-assisted selection)
- "Select facade only" smart selection
- Layer-based editing
- Multiple masked areas per edit
- Negative masks (protect areas)

**Models:**
- SAM (Segment Anything Model) for smart selection
- Advanced inpainting models
- ControlNet for structural preservation

### 3. Style Transfer & Reference Images

**Purpose:** Match specific architectural examples

**Features:**
- Upload reference building photo
- "Make it look like this" transformation
- Style extraction from reference
- Blend styles from multiple references
- Gallery of style references (Victorian, Modern, etc.)

**Implementation:**
```typescript
styleReferences: defineTable({
  name: v.string(),
  imageUrl: v.string(),
  category: v.string(), // "Victorian", "Art Deco", etc.
  region: v.string(),
  description: v.string(),
})
```

### 4. Guided Editing Wizard

**Purpose:** Help non-experts create better prompts

**Features:**
- Step-by-step questionnaire
- "What would you like to change?" flow
- Visual multiple choice (show options)
- AI suggests improvements to prompts
- Template prompts by objection type

**Example Flow:**
1. "What aspect?" → Height / Materials / Style / Greenery
2. "Show me options" → Display 3 preset variations
3. "Adjust further" → Sliders for intensity
4. "Generate"

### 5. Architectural Constraint Validation

**Purpose:** Ensure edits are realistic/buildable

**Features:**
- Height limit warnings
- Density calculations
- Sunlight/daylight analysis hints
- Planning policy compatibility checks
- "This might not be feasible" warnings

**Implementation:**
- Rules engine for basic validation
- Integration with planning policy data
- Community expert flagging
- Educational tooltips

---

## Phase 4: Brownfield Development Tools (Weeks 9-12)

### 1. Full Brownfield Site Editor

**Purpose:** Enable users to envision developments on vacant land

**Features:**
- Upload Street View or own photos
- AI-generate building on vacant site
- Multiple development type presets:
  - Low-rise housing (2-4 stories)
  - Mid-rise apartments (5-8 stories)
  - Mixed-use development
  - Community buildings
  - Parks/green space
- Adjust scale, density, style
- Show multiple options side-by-side

**AI Models:**
- Image generation (FLUX, SDXL)
- ControlNet for perspective matching
- Depth estimation for realistic placement
- Shadow/lighting matching

### 2. Site Analysis Tools

**Purpose:** Help users understand site potential

**Features:**
- Automatic site area calculation
- Density estimator (units per hectare)
- Approximate capacity calculator
- Nearby amenities map
- Transport accessibility score (PTAL)
- Flood risk data overlay
- Conservation area checker

**Data Sources:**
- Planning.data.gov.uk
- OpenStreetMap
- Environment Agency
- Historic England

### 3. Community Brownfield Gallery

**Purpose:** Crowdsource ideas for vacant sites

**Features:**
- Gallery per brownfield site
- Vote on preferred visions
- "I live nearby" verified voting
- Discussion threads per site
- Export report for planning meetings
- Share with local council

**Engagement:**
- Email alerts for new visions on followed sites
- Monthly "best brownfield vision" highlight
- Media outreach opportunities

### 4. Developer Engagement Tools

**Purpose:** Bridge gap between community and developers

**Features:**
- "Developer view" showing popular preferences
- Aggregate data by location
- Style preference reports
- "Community would support" indicators
- Contact form for serious developers
- Anonymous developer accounts

---

## Phase 5: Integration & Partnerships (Months 4-6)

### 1. Planning Portal Integration

**Purpose:** Connect to actual planning processes

**Features:**
- Import developments directly from planning portals
- Link to official objection forms
- Track application status changes
- Notify users of updates
- Integration with PlanningFinder API
- Automated data scraping (where permitted)

**Partnerships:**
- Local councils for pilot programs
- Planning Portal aggregators
- PropTech companies

### 2. Developer Dashboard

**Purpose:** Provide insights to developers, monetization opportunity

**Features:**
- Upload developments for feedback
- Run multiple design variants
- Access to preference analytics
- A/B test designs with community
- Generate engagement reports
- Professional export options

**Pricing Model:**
- Free tier: Public projects
- Premium: Private testing, analytics, priority support
- Enterprise: White-label, API access

### 3. Consultant/Architect Tools

**Purpose:** Professional use case, B2B opportunity

**Features:**
- Import from CAD/BIM software
- Batch processing multiple views
- High-resolution outputs
- Custom branding
- Collaboration features
- Client presentation mode
- PDF report generation

**Target Users:**
- Planning consultants
- Architectural practices
- Community engagement specialists
- Planning lawyers

### 4. API for Third-Party Use

**Purpose:** Enable ecosystem, expand reach

**Endpoints:**
```
POST /api/edit
  - imageUrl, prompt → edited image

GET /api/developments
  - List all developments

GET /api/preferences/:developmentId
  - Get community preference data

POST /api/vote
  - Submit preference vote
```

**Rate Limits & Pricing:**
- Free tier: 10 requests/hour
- Developer: $50/month, 1000 requests
- Professional: $200/month, 10,000 requests

---

## Phase 6: Advanced Features (Months 6-12)

### 1. Mobile App (iOS/Android)

**Features:**
- React Native or Flutter
- Photo capture in-app
- AR preview (overlay development on site)
- Push notifications
- Offline mode for viewing
- Location-based discovery

**AR Features:**
- Point phone at brownfield site
- See AI-generated development overlaid
- Walk around to view from angles
- Share AR view video

### 2. AI-Powered Insights Dashboard

**Features:**
- Aggregate trends across all developments
- "Most controversial design element" analysis
- Geographic style preferences map
- Success predictors ("developments with X get Y% more support")
- Policy recommendations based on data
- Research exports for academics

### 3. Educational Content & Gamification

**Features:**
- "Planning 101" tutorial
- "Design challenges" - optimize a development
- Leaderboards for best designs
- Badges/achievements
- Educational tooltips throughout
- Case studies of successful applications

### 4. Advanced Visualization

**Features:**
- 3D model editing (if source available)
- 360° panoramas
- Time-of-day lighting variations
- Seasonal variations (summer/winter trees)
- Weather conditions
- Animated "walk-through"

**Models:**
- Text-to-3D (Meshy, Luma AI)
- NeRF for photorealistic renders
- Real-time ray tracing

---

## Scaling Considerations

### Infrastructure

**Traffic Projections:**
- Year 1: 10K monthly active users
- Year 2: 50K monthly active users
- Year 3: 200K monthly active users

**Technical Needs:**
- CDN for images (Cloudflare R2)
- Edge caching (Cloudflare Workers)
- Database scaling (Convex handles most, consider sharding)
- Background job processing (Inngest, Trigger.dev)
- Monitoring (Sentry, LogRocket)

**Cost Projections:**
| Phase | Monthly Users | AI Cost | Storage | Total |
|-------|--------------|---------|---------|-------|
| 1 | 100 | $10 | $5 | $15 |
| 2 | 1,000 | $100 | $20 | $150 |
| 3 | 10,000 | $500 | $100 | $800 |
| 4+ | 50,000+ | $2,000+ | $300 | $3,000+ |

### Content Moderation

**Challenges:**
- Inappropriate AI-generated images
- Offensive prompts
- Copyright violations (uploading others' work)
- Spam/abuse

**Solutions:**
- AI content filtering (OpenAI Moderation API)
- User reporting system
- Community moderators
- Automated flagging rules
- Human review queue

### Legal & Compliance

**Requirements:**
- Terms of Service
- Privacy Policy (GDPR compliant)
- Cookie consent
- Copyright policy
- Takedown procedure (DMCA)
- Data retention policy
- Age verification (if needed)

**Considerations:**
- Using planning application CGIs (public domain?)
- AI-generated image ownership
- Defamation (negative edits)
- Professional liability (if used by developers)

---

## Monetization Strategy

### Free Tier
- 5 edits per month
- Access to all developments
- View community edits
- Basic brownfield explorer

### Premium Individual ($10/month)
- Unlimited edits
- High-resolution downloads
- Priority processing
- Early access to features
- Ad-free experience

### Professional ($50/month)
- Everything in Premium
- Private projects
- Advanced analytics
- API access
- Custom branding
- Collaboration tools

### Enterprise (Custom)
- White-label option
- Dedicated support
- Custom integrations
- On-premise deployment option
- Training and onboarding

### Alternative Revenue:
- Sponsored developments (paid placement)
- Research data licensing
- Affiliate partnerships (planning consultants)
- Grant funding (civic tech, housing research)
- Consulting services

---

## Success Metrics by Phase

### Phase 2 Metrics
- User registration rate (target: 20% of visitors)
- Average edits per registered user (target: 8+)
- Social shares per edit (target: 0.5+)
- Return visitor rate (target: 30%+)
- Community voting participation (target: 40% of users)

### Phase 3 Metrics
- Advanced tool usage rate (target: 15%+)
- Multi-stage edit completion rate
- Reference image usage
- Style transfer satisfaction score
- Wizard completion vs. direct prompt ratio

### Phase 4 Metrics
- Brownfield sites with user visions (target: 500+)
- Visions per site average (target: 5+)
- Local resident verification rate
- Developer dashboard signups
- Community reports generated

### Phase 5 Metrics
- Planning portal integrations (target: 5+ councils)
- Developer dashboard conversions (target: 50+ paying)
- API adoption rate
- B2B revenue as % of total
- Professional user retention

### Phase 6 Metrics
- Mobile app downloads (target: 10K+)
- AR feature usage
- Educational content completion rate
- Research papers citing platform
- Policy changes influenced

---

## Risk Mitigation

### Technical Risks

**AI Quality Issues**
- Risk: Generated images look unrealistic
- Mitigation:
  - Use multiple model fallbacks
  - Quality scoring before display
  - Human review for featured edits
  - User feedback loop for improvements

**Performance/Scalability**
- Risk: Site slows down with traffic
- Mitigation:
  - Aggressive caching strategy
  - CDN for all images
  - Background job processing
  - Rate limiting and queuing

**Data Loss**
- Risk: User edits lost
- Mitigation:
  - Automated backups (Convex built-in)
  - Redundant storage
  - Export functionality
  - Audit logging

### Business Risks

**Copyright/Legal**
- Risk: Sued for using planning images
- Mitigation:
  - Legal review of copyright
  - Only use public planning documents
  - Terms requiring user rights
  - DMCA compliance process
  - Liability insurance

**Low Adoption**
- Risk: Users don't find value
- Mitigation:
  - Extensive user testing
  - Iterate based on feedback
  - Marketing to right communities
  - Educational content
  - Free tier to reduce friction

**Competitive Threat**
- Risk: Larger player copies concept
- Mitigation:
  - Move fast, build community
  - Data moat (community preferences)
  - Focus on niche use case
  - Build relationships with councils
  - Open source consideration

### Reputational Risks

**Misuse**
- Risk: Used to mock/harass objectors
- Mitigation:
  - Clear community guidelines
  - Neutral framing/language
  - Moderation systems
  - Educational content about planning
  - Ban abusive users

**Bias Concerns**
- Risk: AI reflects architectural biases
- Mitigation:
  - Diverse style references
  - Transparent about AI limitations
  - User control over outcomes
  - Academic partnerships
  - Regular bias audits

**Political Perception**
- Risk: Seen as pro-developer tool
- Mitigation:
  - Balanced messaging
  - Show community benefits
  - Partner with civic groups
  - Transparent about funding
  - Feature successful community-led projects

---

## Partnership Opportunities

### Government/Councils
- **Local Authorities:** Pilot programs for pre-application community engagement
- **Planning Inspectorate:** Official consultation tool
- **Ministry of Housing:** Research partnership on design preferences
- **GLA/Mayoral Offices:** London-specific implementation

### Industry
- **RIBA:** Architectural community engagement
- **HBF (Home Builders Federation):** Developer outreach
- **PropTech companies:** Integration partnerships
- **Planning consultancies:** Professional tier adoption

### Civic Organizations
- **CPRE:** Countryside protection perspective
- **Create Streets:** Traditional architecture advocates
- **YIMBY groups:** Pro-development community
- **Local civic societies:** Community engagement

### Academic
- **UCL Bartlett:** Research on planning/design
- **LSE:** Housing policy research
- **Cambridge CUSPE:** Built environment studies
- **Data publication:** Academic journal partnerships

---

## Launch & Marketing Strategy

### Phase 2 Launch (Community Features)

**Pre-Launch (2 weeks):**
- Beta program with 50 users
- Bug fixes and UX improvements
- Prepare case studies
- Seed content (20+ quality edits)

**Launch Week:**
- Blog post: "What 1,000 edits taught us about planning objections"
- Twitter/X thread with interesting findings
- Submit to Product Hunt
- Outreach to planning journalists
- Email to beta users

**Post-Launch:**
- Weekly feature highlights
- User spotlight series
- Share interesting edits
- Engage with urban planning communities

### Phase 3-4 Launch (Advanced Features)

**Content Marketing:**
- "The State of Planning Objections" report
- Interactive data visualizations
- Case studies from Phase 2
- Video tutorials
- Podcast interviews (planning shows)

**Partnerships:**
- Joint webinars with planning organizations
- Guest posts on planning blogs
- Conference presentations
- Local news coverage

### Phase 5-6 (Professional Tools)

**B2B Marketing:**
- LinkedIn campaigns
- Planning conference sponsorships
- Direct outreach to consultancies
- White papers and research
- Professional certifications/training

**PR Strategy:**
- Major media outlets (Guardian, FT, Dezeen)
- Trade publications (Planning Magazine, AJ)
- Success story press releases
- Policy impact announcements

---

## Open Questions for Future Phases

### Technical
1. Should we support video edits (CGI animations)?
2. Real-time collaborative editing?
3. Integration with BIM/Revit software?
4. Blockchain for edit provenance/NFTs?
5. Open source the codebase?

### Product
1. Should developers be able to respond to edits?
2. Anonymous voting vs. verified residents?
3. Gamification: too much or helpful?
4. Mobile-first vs. desktop-first for new features?
5. Focus on UK or expand internationally?

### Business
1. Non-profit vs. for-profit structure?
2. Accept VC funding or bootstrap?
3. Advertise to developers or stay neutral?
4. Paid tiers: too early or right time?
5. Open data: share everything or keep proprietary?

### Impact
1. How to measure real-world planning outcomes?
2. Risk of oversimplifying complex issues?
3. Does this increase or decrease nimbyism?
4. How to ensure equitable access?
5. Balance speed/beauty vs. housing need?

---

## Appendix: Feature Priority Matrix

### High Impact, Low Effort (Do First)
- Social sharing
- Edit caching for cost savings
- Mobile responsive improvements
- Popular edits showcase
- Simple voting system

### High Impact, High Effort (Plan Carefully)
- User accounts
- Developer dashboard
- Planning portal integration
- Mobile app
- Advanced AI features

### Low Impact, Low Effort (Nice to Have)
- Additional preset styles
- Keyboard shortcuts
- Dark mode
- Email notifications
- Export to PDF

### Low Impact, High Effort (Deprioritize)
- VR integration
- Blockchain features
- Complex 3D modeling
- Real-time collaboration
- Custom AI model training

---

## Conclusion

This roadmap provides a clear path from MVP to comprehensive platform. Key principles:

1. **Validate early:** Don't build advanced features until core value proven
2. **Listen to users:** Let actual usage drive priorities
3. **Stay lean:** Keep costs low, avoid premature scaling
4. **Build community:** Users are the moat
5. **Measure impact:** Track real-world planning outcomes
6. **Remain neutral:** Tool for understanding, not advocacy
7. **Iterate quickly:** Months, not years between phases
8. **Be transparent:** Open about capabilities and limitations

**Success looks like:**
- Communities using the tool in actual planning consultations
- Developers improving designs based on insights
- Planning decisions informed by visualized alternatives
- Research showing impact on housing outcomes
- Self-sustaining through user growth and revenue

The goal is not just a cool AI tool, but a genuine contribution to better planning outcomes and more beautiful, community-supported development.
