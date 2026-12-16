# TripCraft
# PROJECT: TRIPCRAFT – AI-POWERED TRAVEL PLANNING PLATFORM

Act as a Senior Product Designer, UI/UX Architect and Senior Frontend Engineer with 10+ years of experience building premium SaaS platforms and consumer applications.

Your task is to design and develop a beautiful, responsive, user-friendly travel planning website called **TripCraft**.

Do not create a generic travel website or a simple landing-page mockup. Build a polished, functional, modern travel-tech product with a consistent design system, intuitive navigation and realistic user interactions.

## 1. PRODUCT VISION

TripCraft helps users discover destinations, plan personalized trips, estimate travel budgets, explore places on interactive maps and organize their journeys using AI.

Core tagline:

"Your journey. Your budget. Your perfect itinerary."

Target audience:
- Students and budget travellers
- Solo travellers
- Friends and groups
- Families
- International travellers

The interface should feel premium, welcoming, adventurous and trustworthy.

## 2. DESIGN DIRECTION

Create a premium travel-inspired visual identity.

Design references:
- Airbnb: clean layouts and destination discovery.
- Google Travel: practical travel information.
- Linear: polished SaaS interface and visual consistency.
- Notion: simplicity and intuitive organization.

Visual style:
- Modern and minimal.
- Large, high-quality destination photography.
- Generous whitespace.
- Rounded cards and subtle shadows.
- Elegant typography.
- Smooth micro-interactions.
- Clear visual hierarchy.

Suggested colour palette:
- Primary: Deep navy #172B4D
- Secondary: Ocean blue #2676A8
- Accent: Warm coral #FF795C
- Background: #F8FAFC
- Surface: #FFFFFF
- Main text: #172033
- Secondary text: #68758A
- Success: #22966D

Use a consistent design system throughout the application.

Typography:
- Use Inter or Plus Jakarta Sans.
- Clear heading hierarchy.
- Readable body text.
- Comfortable line spacing.

Avoid:
- Excessive gradients.
- Too many colours.
- Overcrowded layouts.
- Excessive animations.
- Generic AI-generated dashboard appearances.
- Tiny text and confusing navigation.

## 3. WEBSITE STRUCTURE

Build the following pages:

### A. LANDING PAGE

Create an impressive homepage.

Navigation bar:
- TripCraft logo.
- Explore.
- Destinations.
- How It Works.
- My Trips.
- Login.
- Sign Up.
- Prominent "Plan a Trip" button.

Hero section:
- Large, immersive travel photograph.
- Headline: "Your Next Adventure Starts Here."
- Subtitle: "Discover amazing destinations and create personalized travel itineraries with AI."
- Prominent destination search field.
- CTA: "Plan My Trip".

Include:
- Popular destinations.
- Trending travel experiences.
- How TripCraft works.
- Why choose TripCraft.
- Testimonials with clearly identified demo content.
- Frequently asked questions.
- Attractive footer.

### B. EXPLORE DESTINATIONS PAGE

Create a destination discovery experience.

Features:
- Destination search.
- Search suggestions.
- Category filters.
- Beach destinations.
- Mountain destinations.
- Adventure destinations.
- Historical destinations.
- Budget-friendly destinations.
- Beautiful destination cards.

Each destination card should display:
- Destination photograph.
- Destination name.
- Country.
- Short description.
- Estimated budget range.
- Best time to visit, if verified.
- View destination button.

Include loading, empty and error states.

### C. CREATE YOUR TRIP PAGE

Design a guided multi-step trip creation form.

Step 1: Destination
- Search destination.
- Autocomplete suggestions.
- Destination selection.

Step 2: Travel dates
- Start date.
- End date.
- Trip duration.

Step 3: Travellers
- Adults.
- Children.
- Number of travellers.

Step 4: Budget
- Total budget.
- Per-person or total budget selection.
- Currency selection.

Step 5: Travel preferences
- Adventure.
- Beaches.
- Food.
- Nature.
- Shopping.
- History.
- Relaxation.
- Nightlife.

Step 6: Travel style
- Budget.
- Balanced.
- Premium.

Show a progress indicator throughout the form.

Provide:
- Back and Continue buttons.
- Form validation.
- Clear error messages.
- Selected-state indicators.
- Final trip summary.

Final CTA: "Generate My Itinerary".

### D. AI-GENERATED ITINERARY PAGE

This is the most important page.

Design a professional itinerary dashboard.

Header:
- Destination name.
- Travel dates.
- Number of travellers.
- Edit trip button.
- Share button.
- Download PDF button.

Main content:
- Day-wise itinerary.
- Morning, afternoon and evening activities.
- Destination photographs.
- Attraction descriptions.
- Estimated visit duration.
- Estimated activity costs.
- Travel distance where verified.
- Notes and recommendations.

Allow users to:
- Edit activities.
- Remove activities.
- Add new activities.
- Rearrange activities.
- Regenerate a day.
- Save itinerary changes.

Include an expense breakdown:
- Transportation.
- Accommodation.
- Food.
- Activities.
- Miscellaneous expenses.

Clearly distinguish AI-generated estimates from verified live prices.

### E. INTERACTIVE MAP PAGE

Integrate an interactive map.

Features:
- Destination markers.
- Attraction markers.
- Location details.
- Route visualization.
- Nearby attractions.
- Selected-place highlighting.
- Day-wise map filtering.

Use Leaflet with OpenStreetMap initially, keeping map usage compliant with provider policies.

### F. MY TRIPS DASHBOARD

Create a personal dashboard.

Display:
- Upcoming trips.
- Saved trips.
- Completed trips.
- Recently viewed destinations.

Each trip card should include:
- Destination image.
- Destination.
- Travel dates.
- Budget.
- Number of travellers.
- View itinerary.
- Edit trip.
- Delete trip.

Include a user profile section and account settings.

## 4. RESPONSIVE DESIGN

The website must work beautifully on:
- Desktop.
- Laptop.
- Tablet.
- Mobile phones.

Desktop:
- Spacious layouts.
- Multi-column destination grids.
- Sidebar where useful.

Mobile:
- Mobile-first layouts.
- Responsive navigation.
- Touch-friendly buttons.
- Stacked cards.
- Readable typography.
- No horizontal overflow.

Test all important pages at different screen sizes.

## 5. FRONTEND TECHNOLOGY

Use the following stack:

- Next.js with App Router.
- React.
- TypeScript.
- Tailwind CSS.
- Lucide React icons.
- Reusable React components.
- React Hook Form for complex forms.
- Zod for validation.
- Leaflet for interactive maps.

Use a clean, modular project structure.

Suggested components:
- Navbar
- Footer
- HeroSection
- DestinationCard
- SearchBar
- TripForm
- BudgetCard
- ItineraryTimeline
- ActivityCard
- InteractiveMap
- TripDashboard
- LoadingSkeleton
- EmptyState
- ErrorState

Keep components reusable and maintainable.

## 6. FUNCTIONALITY REQUIREMENTS

Do not build a static design.

Implement working interactions:
- Navigation between pages.
- Destination search and filtering.
- Multi-step trip form.
- Form validation.
- Date selection.
- Budget calculations.
- Dynamic destination cards.
- Editable itinerary activities.
- Save and delete trip interactions.
- Responsive navigation.
- Loading and error states.

For the initial frontend prototype:
- Use realistic sample destination data.
- Use local mock data where necessary.
- Use browser storage only for temporary prototype persistence.
- Clearly separate mock functionality from real API functionality.

Do not create fake booking confirmations, fake live prices or fake availability.

## 7. BACKEND-READY ARCHITECTURE

Structure the frontend so it can later connect to:

Supabase:
- User authentication.
- User profiles.
- Trips.
- Itinerary days.
- Itinerary activities.
- Saved destinations.

AI API:
- Generate personalized itineraries.
- Suggest activities.
- Generate budget estimates.
- Provide travel recommendations.

Maps API:
- Geocoding.
- Places information.
- Directions and routes.

Keep API integrations behind clean service functions.

Never expose private API keys in frontend code.

## 8. USER EXPERIENCE PRINCIPLES

Follow these principles:

1. Every page should have one clear primary action.
2. Users should understand how to plan a trip without instructions.
3. Avoid unnecessary form fields.
4. Use progressive disclosure for complex settings.
5. Give immediate feedback after user actions.
6. Provide helpful validation messages.
7. Keep navigation consistent.
8. Make important information easy to find.
9. Include accessibility-friendly colour contrast and keyboard navigation.
10. Never sacrifice usability for visual decoration.

## 9. PERFORMANCE AND CODE QUALITY

- Optimize destination images.
- Use lazy loading.
- Avoid unnecessary component re-renders.
- Use semantic HTML.
- Follow accessibility best practices.
- Add proper TypeScript types.
- Handle API errors.
- Maintain a clean folder structure.
- Avoid duplicated code.
- Ensure production builds successfully.

## 10. DEVELOPMENT INSTRUCTIONS

Build the application in stages.

Stage 1:
Create the design system, navigation, landing page and responsive layouts.

Stage 2:
Create the destination discovery and trip creation pages.

Stage 3:
Build the itinerary dashboard and budget interface.

Stage 4:
Implement interactive map functionality.

Stage 5:
Create the My Trips dashboard.

Stage 6:
Connect real backend and AI services when credentials and integrations are available.

Important:
- Do not stop after creating a homepage.
- Do not create non-functional buttons.
- Do not use placeholder links for navigation.
- Do not claim API integrations work when they are mocked.
- Use realistic demo content.
- Maintain consistent styling across every page.
- Explain the project structure and setup instructions.
- Ensure the application runs without compilation errors.

## FINAL DELIVERABLE

Deliver a complete, polished, responsive TripCraft frontend prototype with all the pages above, realistic sample data and working client-side interactions.

The result should look and feel like a premium travel technology startup that is ready for backend integration and further development.

Prioritize usability, consistency, visual quality and maintainable code over unnecessary complexity.
