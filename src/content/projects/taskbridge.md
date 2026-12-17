---
title: TaskBridge
subtitle: A Job Board for Vetted Filipino Virtual Assistants
category: web-development
tagline: A job board where U.S. small businesses hire Filipino virtual assistants that have already been vetted. It is being rebuilt in React and Spring Boot and has not launched yet.
role: Full-stack development
tech: [Java 25, Spring Boot 4, PostgreSQL, Flyway, React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Docker]
order: 2.5
status: in-progress
cover:
  src: ../../assets/taskbridge/landing-hero.png
  alt: "TaskBridge landing page with the headline 'Vetted Filipino virtual assistants who work like part of your team' and a four-step how-it-works panel"
---

TaskBridge connects U.S. businesses with Filipino virtual assistants who have been checked before any client sees them. Clients pay one fixed monthly price per VA, and VAs join for free. I'm rebuilding the first version, which was plain HTML and JavaScript on Supabase, as a React and TypeScript front end with a Java Spring Boot API.

## What it does

- **Vetting pipeline:** staff schedule a video interview, record ID and internet checks, English and skills scores, and a recommendation. A second person makes the final decision, and every step is logged in the VA's history.
- **Staff roles:** the founder adds team members, who get a one-time link to set their password.
- **Client side:** clients post hiring requests, get shortlisted VAs, and see their invoices and messages.

## Screenshots

![The TaskBridge pricing section: a fixed monthly price per VA, with what each seat includes](../../assets/taskbridge/pricing.png)
