# Forge MMA

Nowoczesna aplikacja webowa do treningów MMA (**Next.js 15**, App Router, TypeScript). Motyw „klatka”: ciemne tło i czerwono-pomarańczowe akcenty. Cały interfejs jest po polsku.

## Uruchomienie

```bash
npm install
npm run dev
```

Otwórz [http://localhost:3000](http://localhost:3000) — pierwsze wejście uruchamia onboarding i generuje spersonalizowany plan (Zustand + `localStorage`).

## Zmienne środowiskowe (AI Coach)

Skopiuj `.env.example` do `.env.local` i uzupełnij jeden z kluczy:

- `GROQ_API_KEY` — szybkie odpowiedzi (domyślny dostawca w aplikacji)
- `OPENAI_API_KEY` — modele OpenAI

Możesz też wpisać klucz w **Profilu** (wygodnie tylko lokalnie; nie zaleca się na współdzielonym komputerze).

## Stack

- Next.js 15, React 19, Tailwind CSS 4, shadcn/ui (Base UI)
- Zustand (persist), TanStack Query, Framer Motion, Recharts, canvas-confetti
- Lucide React, `clsx`, `tailwind-merge`

## Struktura

- `src/app/(app)/` — strony z shell (sidebar / dolna nawigacja)
- `src/components/forge/` — widoki domenowe
- `src/stores/` — stan aplikacji
- `src/data/` — biblioteka treningów, cytaty, wideo
- `src/lib/plan-generator.ts` — logika planu wg profilu
- `src/app/api/chat/route.ts` — proxy do OpenAI / Groq

## Skrypty

- `npm run dev` — serwer deweloperski (Turbopack)
- `npm run build` — build produkcyjny
- `npm run start` — serwer po buildzie
- `npm run lint` — ESLint
