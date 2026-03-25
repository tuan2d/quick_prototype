# Quick_Prototype - Autonomous Product Team

Quick_Prototype is an autonomous product team platform that transforms user specifications into comprehensive documentation and interactive prototypes. The system features AI agents and follows a streamlined workflow for rapid product development.

## How It Works

1. **Write Spec**: Users describe requirements or upload BRD/Figma files
2. **Generate Prototype**: System creates FRD, SRS, and viewable UI prototypes
3. **Iterate/Share Feedback**: Collaborate with team members
4. **Ship with Confidence**: Handoff complete specs and prototypes

## Features

- **AI Agents**: PM, Engineer, Growth, and Analytics agents
- **Spec Processing**: Automatic FRD and SRS generation
- **Live Preview**: Real-time prototype rendering
- **Collaboration**: Share links with permissions
- **Version History**: Track changes and diffs
- **Integrations**: Connect with Stripe, PostHog, GA, Sentry, GitHub, Slack

## Current Phase

**Phase A - MVP Monolithic**: Building core features in a single application for rapid deployment.

## Getting Started

See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) for the overall development roadmap.

Detailed phase-specific plans are available in the [implementation_plans/](implementation_plans/) directory:
- [Phase 1: Foundation](implementation_plans/implementation_plan_A_phase_1.md)
- [Phase 2: Core Editor](implementation_plans/implementation_plan_A_phase_2.md)
- [Phase 3: Preview System](implementation_plans/implementation_plan_A_phase_3.md)
- [Phase 4: Collaboration & History](implementation_plans/implementation_plan_A_phase_4.md)
- [Phase 5: AI Agents & Integrations](implementation_plans/implementation_plan_A_phase_5.md)
- [Phase 6: Polish & Launch](implementation_plans/implementation_plan_A_phase_6.md)

## Tech Stack

- Frontend: Next.js, React, Tailwind CSS
- Backend: Next.js API, PostgreSQL, Prisma
- AI: OpenAI API, LangChain
- Hosting: Vercel

## Contributing

This is a prototype project. For development setup and contribution guidelines, refer to the implementation plan.