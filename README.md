# Ticket Writer - Generador de Tickets de Lotería

A standalone Next.js application for generating 2-digit lottery tickets. This app provides an accessible, easy-to-use interface for creating lottery tickets with features designed for users with disabilities.

## Features

- **No Authentication Required**: Public-facing tool that anyone can use
- **Step-by-Step Wizard**: Intuitive 3-step process
  1. Select lottery draw/event
  2. Choose betting market
  3. Enter numbers and amounts
- **Accessibility First**: Large fonts, high contrast, intuitive flow
- **BetPuncher Component**: Standalone 2-digit input system with:
  - Auto-advancing slots
  - Blinking cursor animation
  - Speaker icon placeholder for audio feedback
  - Large, touch-friendly inputs
- **Ticket Generation**:
  - Automatically consolidates repeated numbers
  - Paper-style ticket display
  - Click-to-copy functionality
- **WhatsApp Integration**: Send tickets directly to WhatsApp Business number

## Tech Stack

- **Framework**: Next.js 14 (React, TypeScript)
- **Database**: Supabase PostgreSQL (via shared Prisma client)
- **Styling**: Tailwind CSS with custom theme
- **Icons**: React Icons
- **State Management**: React hooks

## Color Scheme

- **Primary** (#144D37): Buttons, active states
- **Background** (#343636): Page background, cards
- **Foreground** (#F9F9F9): Text, borders

## Setup

1. **Install Dependencies**

   ```bash
   pnpm install
   ```

2. **Configure Environment Variables**

   Create `.env.local` file:

   ```env
   DATABASE_URL="your_supabase_connection_string"
   DIRECT_URL="your_supabase_direct_url"
   NEXT_PUBLIC_WHATSAPP_NUMBER="+50612345678"
   ```

3. **Run Development Server**

   ```bash
   pnpm dev
   ```

   App will be available at `http://localhost:3002`

4. **Build for Production**
   ```bash
   pnpm build
   pnpm start
   ```

## Deployment

Configured for Vercel deployment. The `vercel.json` file contains all necessary configuration.

```bash
vercel --prod
```

## Project Structure

```
apps/ticket-writer/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── events/route.ts           # Fetch open lottery events
│   │   │   └── fixtures/[fixtureId]/
│   │   │       └── markets/route.ts      # Fetch markets for event
│   │   ├── globals.css                   # Global styles
│   │   ├── layout.tsx                    # Root layout
│   │   └── page.tsx                      # Main page (wizard)
│   ├── components/
│   │   ├── EventCatalog.tsx              # Step 1: Event selection
│   │   ├── MarketSelector.tsx            # Step 2: Market selection
│   │   ├── BetPuncher.tsx                # Step 3: Main bet input orchestrator
│   │   ├── AmountSelector.tsx            # Amount button selector
│   │   ├── TwoDigitInput.tsx             # Individual 2-digit input field
│   │   ├── PlaysTicket.tsx               # Ticket display (paper style)
│   │   └── WhatsAppButton.tsx            # WhatsApp send integration
│   ├── lib/
│   │   ├── prisma.ts                     # Prisma client singleton
│   │   └── utils.ts                      # Helper functions
│   └── types/
│       └── index.ts                      # TypeScript interfaces
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── next.config.ts
└── vercel.json
```

## API Routes

### GET /api/events

Fetches OPEN lottery fixtures for the next 48 hours.

**Query Parameters:**

- `bookingStatus` (optional): Filter by status (default: "OPEN")

**Response:**

```json
{
  "success": true,
  "events": [...],
  "count": 5
}
```

### GET /api/fixtures/[fixtureId]/markets

Fetches OPEN markets for a specific fixture.

**Response:**

```json
{
  "success": true,
  "markets": [...],
  "count": 3
}
```

## Key Components

### BetPuncher

Standalone component that manages the 2-digit input flow:

- Handles 6 input slots
- Auto-advances on completion
- Consolidates plays by amount
- Clear all functionality

### TwoDigitInput

Individual input field with:

- Validation (00-99)
- Blinking cursor animation
- Speaker icon on hover (accessibility placeholder)
- Auto-complete on 2 digits

### PlaysTicket

Paper-style ticket display:

- Consolidates repeated numbers
- Shows amount × count for each play
- Calculates total
- Click anywhere to copy to clipboard
- Animated copy confirmation

## Usage Flow

1. User opens app (no login required)
2. Selects a lottery draw from available events
3. Chooses betting market (e.g., "2 Dígitos Directo")
4. Selects amount per number (500, 1000, 5000, 10000)
5. Enters 2-digit numbers (00-99) in input slots
6. Numbers automatically added to ticket
7. Reviews consolidated ticket
8. Copies ticket or sends via WhatsApp

## Accessibility Features

- Large font sizes (18px minimum, 24px+ for numbers)
- High contrast colors (WCAG AA compliant)
- Large touch targets (48px minimum)
- Keyboard navigation support
- Focus indicators
- Speaker icon placeholder for future audio feedback
- Intuitive wizard flow

## Future Enhancements

- Audio feedback when entering numbers
- Support for 3-digit and other lottery types
- Ticket history/favorites
- Multiple language support
- Print ticket functionality

## License

Part of the lotto-app-postgres monorepo.
# giova-plays
