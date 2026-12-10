# MOOON — Project Showcase & Future Vision

An independent digital sanctuary for original music, meditation, artistic expression and community, built through AI-assisted development.

**Live application:** [mooonseed.com](https://mooonseed.com)

## 1. Existing application

I am an independent artist with a degree in Music Production and Sound Engineering from Middlesex University London.

I independently designed and built MOOON through AI-assisted development in Cursor, using multiple models, including Composer 2.5, Grok 4.6 and Grok 4.7. I direct the product vision, visual identity, user experience and technical integrations, work directly with the codebase to troubleshoot issues and make corrections, and rely on AI for more complex implementation.

My background in music gives me a firsthand understanding of the challenges independent artists face, while AI enables me to translate my creative vision into functional technology.

MOOON is a functioning single-artist web application. Rather than a conventional artist profile or social media feed, it brings music, commerce, storytelling and community together in an interconnected world of rooms.

### Current stage

MOOON is now entering its early audience-building phase.

Until now, my primary focus has been developing the product, establishing its technical infrastructure and refining the user experience. The project has been developed independently, without substantial marketing investment.

My next objectives are to grow the audience, validate the concept through real-world engagement and explore its potential to evolve into a larger platform for independent artists.

### Implemented functionality

| Area | Features |
|---|---|
| Access | Public landing page; Google, Discord and email authentication; nicknames; sanctuary navigation; home-screen installation support |
| Frequencies | Golden Clock session timer, meditation selection, Little Library album unlock, looping during a session and audio fades |
| MOOONSEED | The Ocean Burned visualizer, one free trial listen, Stripe purchase, entitled streaming and download, comments and playback effects |
| MOOON-CHAT | Real-time messages, replies, image sharing, surveys, votes, announcements and moderation |
| Merch | Printify-backed product catalogue, variants, mockups, pricing, fallback catalogue and order-status functionality |
| Future plans | Optional direct financial support through Stripe |
| Lore | Artistic storytelling, audio and video content, administrative content management |
| Oracle | Local keyword-based wellbeing suggestions, meditation recommendations and moon-phase display |
| Find me | Artist social links and contact information |
| Legal | Privacy policy and terms |
| Administration | Content editing, moderation, user blocks and social-link management |

### What makes MOOON different

- **An artistic world, not a dashboard:** original gold-on-night visual identity, interconnected rooms and artistic storytelling.
- **Direct artist commerce:** Stripe payments and automated music purchase unlocks, including downloadable recordings.
- **Interactive listening:** an analog-style Golden Clock meditation timer, audio fades, visualizers and optional playback effects.
- **Integrated community:** real-time communication, surveys and moderation within the artist's environment.

### Development status

The web application is live. Gravity (Track 02) remains unreleased, although supporting catalogue and purchase functionality exists. The Lab is a coming-soon room. Oracle currently provides local rule-based suggestions, not a hosted AI assistant.

## 2. Technical architecture

| Layer | Technology and role |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router, TanStack Query and Tailwind CSS |
| Hosting | Cloudflare Pages |
| Backend | Supabase Edge Functions and PostgreSQL |
| Authentication | Supabase Auth with Google, Discord and email/password |
| Real-time features | Supabase Realtime |
| Media infrastructure | Cloudflare Workers, object storage, signed media delivery and HLS |
| Payments | Stripe Payment Element, PaymentIntents, checkout and webhooks |
| Merchandise | Printify catalogue, order tracking and fulfillment integration |

The application uses a shared single-page sanctuary interface. Music and meditation experiences coordinate playback and media-session controls. Authentication, database access and purchase entitlements use Supabase, row-level security and server-side functions. Production refresh handling uses cookies. Signed media delivery, entitlement checks and HLS support protected audio and video. Stripe payment handling records purchases and unlocks eligible content. Printify provides merchandise catalogue and order-related functionality.

This technical overview is based on Cursor's codebase analysis, not an independent security or functionality audit. Source code, credentials and private operational configuration are intentionally excluded.

## 3. Future platform vision

### The opportunity

Music streaming has made listening convenient, but independent artists still face challenges in discovery, sustainable income and direct audience relationships. Music, merchandise, memberships and communities are often distributed across separate services, while artists are expected to compete for attention on general-purpose social media.

I want to explore an alternative: a standalone music and art platform where artists can build their own worlds, listeners can personalize their experience, and financial support can flow more directly to the creators they value.

MOOON, my existing single-artist web application, is the first practical expression of this idea.

### Artist worlds and a shared listening experience

Artists would be able to create customizable environments without programming knowledge, combining music, videos, lore, merchandise, chat, memberships and their own creative experiences.

A shared music player, playlists, library and discovery system would connect these worlds. Listeners could enjoy music without entering a community, or explore the artist behind a song when they want a deeper experience.

Discovery would aim to help emerging artists reach compatible audiences based on musical and artistic resonance rather than popularity alone.

### A flexible music economy

I want to explore a hybrid model combining:

- Free features and artist-authorized song previews or full-length streams.
- Affordable permanent music purchases, including optional prices as low as $0.10 where rights holders agree.
- Optional subscriptions and artist memberships.
- Internal purchasing credits that listeners can allocate toward songs, communities, artistic assets or voluntary support.
- Transparent pricing, fees and artist earnings.

For example, a $10 credit package could provide 1,000 purchasing credits, referred to as MOOON Coins, which users could allocate freely across music purchases, artist support, community access and digital customization assets. This is an illustrative model to test, not a fixed price or a promise of zero fees.

Playlists would remain saved even when a subscription ends. Purchased music would remain available according to its purchase terms, with downloadable copies where permitted. Subscription-only tracks could return to preview access.

Stripe Connect is a potential starting point for marketplace payments. I would also like to explore X Money for low-friction direct payments and micropayments if appropriate commercial integrations become available. Credits, payouts, licensing, fees and regulatory requirements would need validation before launch.

### Personalization beyond conventional music apps

Both artists and listeners would have extensive control over their environments, inspired by the flexibility of personalizing an operating system.

Artists could publish visual themes, widgets, animated environments, soundscapes and interactive experiences. Listeners could combine unlocked elements from different artists to create personal spaces that reflect their taste and identity.

A free Calm Room could provide ambient music, meditation and customizable relaxation experiences, giving people a reason to use the application even before they discover their favorite artists.

Human-created and AI-generated music would have clearly distinguishable spaces and labels, including disclosure for AI-assisted work. Users could choose which types of music they want to discover. AI-generated content would require appropriate commercial-use rights.

### Optional Grok integration

I would like to explore Grok as a contextual assistant throughout the platform, rather than simply adding a chatbot.

For listeners, it could assist with music discovery, playlist creation, navigation and personal environment customization. For artists, it could help configure rooms, design experiences and manage their digital worlds without technical expertise.

An explicit AI on/off setting would preserve a fully functional non-AI experience. AI actions would be permission-based, with user control over relevant personal data.

I am interested in developing the platform using Grok Build and evaluating the Grok API as a possible product integration. I would also welcome the opportunity to investigate potential X Money integration with the relevant team. Neither integration nor a commercial partnership has been secured.

### Initial development goal

My first milestone is a small, invite-only multi-artist web prototype:

1. Assess reusable components from MOOON and establish a separate development environment.
2. Implement artist onboarding, isolated artist accounts and basic customizable worlds.
3. Connect artist catalogues through a universal music player, previews, playlists and personal libraries.
4. Prototype direct purchases and marketplace payments in a test environment.
5. Invite a small group of independent artists and listeners to test discovery, onboarding and monetization.

Deeper customization, internal credits, optional AI assistance, the Calm Room, advanced communities and mobile applications would follow in stages. Development priorities would be informed by real user feedback, rights clearance, technical feasibility and operating costs.

### Artistic development and organic growth potential

Alongside developing MOOON, I am currently working on an extensive body of original music. I have released the introductory track to my upcoming album, which will have its own immersive virtual world.

The album is inspired by our rapidly changing technological and social landscape, exploring the importance of preserving our humanity, individuality and emotional connection in an increasingly technology-driven world.

As my artistic career develops, I envision a mutually reinforcing relationship between my music and MOOON. Growing interest in my music could naturally attract new users to the platform, while MOOON would provide a distinctive way for audiences to experience my artistic work.

If the platform successfully expands to incorporate Grok and potentially X Money, this growth could also introduce more artists and listeners to these technologies through practical, creative and everyday use cases.

My own artistic ecosystem would serve as the first real-world implementation of the broader platform I aspire to build for other independent artists.

### Why Grok for Builders

As an independent musician, I built MOOON using AI-assisted development, primarily through Cursor and Composer 2.5. I direct the creative and product vision, work with the codebase, troubleshoot issues and use AI to implement more complex functionality.

Access to Grok for Builders would help me investigate the multi-artist architecture, prototype new consumer-facing AI experiences and provide practical feedback from a non-traditional builder working in the creative economy.

My goal is to make independent artistic ecosystems accessible to musicians without requiring them to become software developers or social media influencers, and to give listeners more freedom over how they discover, experience and support art.

**Existing project:** [mooonseed.com](https://mooonseed.com)

---

This repository is a public project showcase, not an open-source release. Original creative content is not licensed for redistribution.
