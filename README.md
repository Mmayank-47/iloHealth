# ilo

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org/) [![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/) [![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/) [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![License](https://img.shields.io/badge/license-Not%20specified-lightgrey)](#license)

**ilo** is a student counselling and mental wellness platform designed for educational institutions. It gives students a private, accessible way to find support while helping counsellors manage requests, sessions, schedules, and conversations from one workspace.

## Overview

Counselling support is often difficult to access, while institutions may have too few resources and too many students to support manually. ilo provides a lightweight web platform that connects both sides of that experience:

- **Students** can explore wellbeing resources, complete self-checks, request support, message counsellors, and join scheduled sessions.
- **Counsellors** can review requests, manage student conversations, maintain schedules, and run their day-to-day counselling workflow.
- **Institutions** can provide an organised, privacy-conscious support channel for their community.

ilo is being developed as a Next.js and Supabase application for Indian educational institutions, with a focus on making counselling practical and scalable for underserved institutions.

## Key Features

### For Students

- Home dashboard for counselling and wellbeing tools
- Preference and profile management
- Counsellor discovery and availability-based booking
- Counselling request creation and tracking
- Dedicated messages and session views
- Feelings and wellbeing check-ins
- Self-check experiences
- Learning resources

### For Counsellors

- Counsellor login and dedicated workspace
- Inbox for conversations
- Request review and management
- Schedule and availability management
- Student overview
- Clinical notes with sealed-storage support

### Platform Capabilities

- Supabase authentication and PostgreSQL data storage
- Institution/college-scoped access
- Student and counsellor role separation
- End-to-end encrypted messaging and key management
- Daily-powered video call creation and secure participant tokens
- Browser-side mental-health signal processing with ONNX Runtime
- Responsive UI built with Tailwind CSS and reusable components

> **Important:** ilo is a support platform, not a replacement for professional medical care or emergency services. Production deployments must include appropriate clinical oversight and crisis escalation procedures.

## Tech Stack

| Category | Technology |
| --- | --- |
| Framework | Next.js 16, App Router |
| Language | TypeScript |
| UI | React 19, Tailwind CSS 4 |
| Components | Base UI, Lucide icons |
| Backend / Auth | Supabase SSR, Supabase JS |
| Database | PostgreSQL through Supabase |
| Video | Daily.co |
| Encryption | libsodium, Web Crypto APIs |
| On-device ML | ONNX Runtime Web |

## Project Structure

```text
app/
├── (site)/                # Public landing and information pages
├── (student)/             # Student-facing application
├── (counsellor)/          # Counsellor login and workspace
├── auth/                  # Authentication callbacks and sign-out flows
├── api/calls/             # Video call start and token endpoints
├── models/                # Application model assets
└── layout.tsx             # Global application layout

components/                # Reusable UI components
lib/
├── e2ee/                  # Encryption, keys, recovery, and secure storage
├── mental-health/         # On-device wellbeing signal processing
├── supabase/              # Supabase server and browser clients
├── booking.ts             # Booking workflows
├── chat.ts                # Messaging workflows
├── sessions.ts            # Session management
└── availability.ts        # Counsellor availability

supabase/
├── migrations/            # PostgreSQL schema migrations
└── setup_college.example.sql

doc/                       # Product, architecture, and project documentation
public/                    # Static public assets
```

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- A Supabase project
- A Daily.co account for video sessions

### 1. Clone the Repository

```bash
git clone https://github.com/Mmayank-47/iloHealth.git
cd iloHealth
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the repository root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
DAILY_API_KEY=your_daily_api_key
DAILY_DOMAIN=your_daily_domain
```

Never expose server-only keys through `NEXT_PUBLIC_*` variables.

### 4. Set Up Supabase

1. Create a Supabase project.
2. Run the SQL migrations in `supabase/migrations/` in ascending filename order.
3. Review `supabase/setup_college.example.sql` for college bootstrap data.
4. Configure the redirect URLs used by the authentication callback.

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run the configured lint task |

## Authentication and Roles

The application has separate student and counsellor experiences, backed by Supabase authentication and institution-scoped database policies.

- Student routes live below `app/(student)`.
- Counsellor routes live below `app/(counsellor)/counsellor`.
- Auth callbacks and sign-out routes live below `app/auth`.
- Database migrations define profiles, institution access, bookings, sessions, counsellor metadata, and clinical-note access controls.

## Privacy and Security

ilo includes several security-oriented components:

- End-to-end encryption utilities for sensitive client-side data
- Key and recovery modules
- Institution and role-based access foundations
- Database migrations for restricted clinical notes
- Supabase authentication and SSR integration

Security is not a substitute for a formal privacy review. Before production use, obtain legal guidance and perform a threat model covering minors, consent, data retention, breach response, clinical record access, and emergency escalation.

## Product Documentation

Additional planning and architecture material is available in [`doc/`](./doc):

- [`doc/context.md`](./doc/context.md) — product context and project background
- [`doc/contextarc.md`](./doc/contextarc.md) — architecture context
- `ilo Architecture (MVP).pdf`
- `ilo Product Requirements Document (PRD).pdf`

## Roadmap

- Complete the MVP student and counsellor workflows
- Strengthen college onboarding and role administration
- Finalise retention and consent flows
- Harden production security and privacy controls
- Improve crisis escalation procedures and clinical oversight
- Expand to additional educational institution segments

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make your changes and add or update tests where applicable.
4. Run `npm run lint` and `npm run build`.
5. Open a pull request with a clear description of the change.

## License

No license has been specified yet. All rights are currently presumed to belong to the repository owner until a license is added.

## About

ilo is an effort to make real, accessible student counselling infrastructure more practical for educational institutions, rather than treating counselling as a compliance-only requirement.
