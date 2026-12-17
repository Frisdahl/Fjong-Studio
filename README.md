# Fjong Studio

A concept website for Fjong, a fictional graphic design studio offering presentation design, visual identity and print. The copy is in Danish. Built as a portfolio project to explore scroll-driven motion.

## What to look at

The animation system in `src/components/animations/` and `src/context/`:

- **ScrollAnimation, AnimatedElement, AnimatedText:** reusable GSAP wrappers that reveal elements and split text as they enter the viewport.
- **TransitionVideo:** a full-screen video transition between the homepage and a project page.
- **PageAnimationContext and ScrollContext:** shared state so page transitions and smooth scrolling stay in sync.

## Stack

React 19, TypeScript, Vite, Chakra UI with Emotion, GSAP, Framer Motion, React Router.

## Pages

- `/` homepage with services, selected projects, about cards and FAQ
- `/project/:id` project detail page

## Run locally

```bash
npm install
npm run dev
```
