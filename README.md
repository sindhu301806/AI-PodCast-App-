# 🎙️ AI Podcast App

An AI-powered podcast creation platform built with **Next.js, React, TypeScript, OpenAI, Convex, and Clerk**.

The application allows users to create podcasts from text prompts using AI-generated audio, manage generated podcasts, listen to episodes through an integrated player, and create podcast thumbnails. It provides a modern web interface with authentication and a structured backend for storing and retrieving podcast data.

## ✨ Features

* 🤖 **AI Podcast Generation**

  * Enter a text prompt or script.
  * Select a voice.
  * Generate podcast audio using AI.
  * Listen to the generated podcast directly in the application.

* 🎧 **Podcast Player**

  * Play and pause generated episodes.
  * Display podcast information.
  * Track audio duration and playback.
  * Dedicated podcast detail and player components.

* 🖼️ **AI Thumbnail Generation**

  * Generate podcast thumbnails for episodes.
  * Store and associate thumbnails with podcast content.

* 🔐 **User Authentication**

  * Secure user authentication using Clerk.
  * Sign-in and sign-up flows.
  * User-specific podcast experience.

* ☁️ **Cloud Storage**

  * Generated audio files are uploaded and stored using Convex.
  * Audio URLs can be retrieved dynamically for playback.

* 🔎 **Podcast Discovery**

  * Search and navigation components for finding podcasts.
  * Podcast cards and detailed podcast views.

* 📱 **Responsive UI**

  * Desktop and mobile navigation.
  * Reusable React components.
  * Tailwind CSS-based styling.

* 🔔 **User Feedback**

  * Toast notifications for successful operations and errors.
  * Loading states while AI content is being generated.

---

## 🛠️ Tech Stack

### Frontend

* **Next.js 14**
* **React 18**
* **TypeScript**
* **Tailwind CSS**
* **Radix UI**
* **Lucide React**
* **Embla Carousel**

### Backend & Data

* **Convex**

  * Database/backend functionality
  * File upload and storage
  * Server-side actions and mutations

### AI

* **OpenAI API**

  * AI-powered podcast audio generation

### Authentication

* **Clerk**

  * User authentication
  * Sign-in/sign-up management

### Forms & Validation

* **React Hook Form**
* **Zod**

The project's `package.json` confirms the use of Next.js 14.2.3, React 18, TypeScript, Convex, OpenAI, Clerk, Tailwind CSS, Zod, React Hook Form and other supporting libraries.

---

## 🏗️ Project Architecture

```text
Al_PodCast_App/
│
├── app/
│   ├── (auth)/
│   │   └── Authentication pages
│   │
│   ├── (root)/
│   │   └── Main application pages
│   │
│   ├── globals.css
│   └── layout.tsx
│
├── components/
│   ├── ui/
│   ├── Carousel.tsx
│   ├── GeneratePodcast.tsx
│   ├── GenerateThumbnail.tsx
│   ├── Header.tsx
│   ├── LeftSidebar.tsx
│   ├── RightSidebar.tsx
│   ├── MobileNav.tsx
│   ├── PodcastCard.tsx
│   ├── PodcastPlayer.tsx
│   ├── PodcastDetailPlayer.tsx
│   ├── ProfileCard.tsx
│   ├── Searchbar.tsx
│   └── ...
│
├── convex/
│   └── Backend actions, mutations and data logic
│
├── constants/
│   └── Application constants
│
├── lib/
│   └── Utility functions
│
├── providers/
│   └── Application providers
│
├── public/
│   └── Static assets
│
├── types/
│   └── TypeScript types
│
├── middleware.ts
├── next.config.mjs
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

The repository currently contains dedicated `app`, `components`, `convex`, `constants`, `lib`, `providers`, `public`, and `types` directories.

---

## 🔄 How It Works

The podcast generation process follows this general workflow:

```text
User
 │
 │ Enter podcast prompt
 ▼
Next.js / React Interface
 │
 │ Select voice + submit prompt
 ▼
Convex Backend
 │
 │ Call AI generation action
 ▼
OpenAI
 │
 │ Generate audio
 ▼
Audio Blob
 │
 │ Upload
 ▼
Convex Storage
 │
 │ Retrieve audio URL
 ▼
Podcast Player
 │
 ▼
🎧 Listen to Podcast
```

The `GeneratePodcast` component sends the selected voice and prompt to a Convex action that generates audio through the OpenAI integration. The resulting MP3 is then uploaded to storage, a storage ID is retained, and the audio URL is retrieved for playback in the browser.

---

## 🚀 Getting Started
### 1. Clone the repository
```bash
git clone https://github.com/sindhu301806/Al_PodCast_App.git
```
### 2. Navigate to the project
```bash
cd Al_PodCast_App
```
### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env.local` file in the project root.

```env
CONVEX_DEPLOYMENT=
NEXT_PUBLIC_CONVEX_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

Add the required OpenAI and Convex configuration used by your backend before running the application.

> **Important:** Never commit API keys or other secrets to GitHub.

---

## ▶️ Run the Application

Start the development server:

```bash
npm run dev
```

Then open:

```text
http://localhost:3000
```

---

## 📦 Available Scripts

| Command         | Description                  |
| --------------- | ---------------------------- |
| `npm run dev`   | Start the development server |
| `npm run build` | Create a production build    |
| `npm start`     | Start the production server  |
| `npm run lint`  | Run ESLint                   |

These scripts are defined in the project's `package.json`.

---

## 🎙️ Creating a Podcast

1. Sign in to the application.
2. Navigate to the podcast creation interface.
3. Enter a text prompt or podcast script.
4. Select the desired voice.
5. Click **Generate**.
6. The application sends the prompt to the AI audio-generation backend.
7. The generated MP3 is uploaded to cloud storage.
8. The application retrieves the audio URL.
9. The podcast becomes available through the built-in audio player.

The current implementation also displays a loading state while generation is in progress and provides success/error toast notifications.

---

## 🧩 Main Components

### `GeneratePodcast.tsx`

Responsible for the podcast generation workflow.

It:

* Accepts the podcast prompt.
* Handles voice selection.
* Calls the Convex/OpenAI audio-generation action.
* Converts the response into an MP3.
* Uploads the generated audio.
* Retrieves the stored audio URL.
* Provides the generated audio to the player.

### `GenerateThumbnail.tsx`

Handles the podcast thumbnail-generation functionality and integrates generated visual content into the podcast creation workflow.

### `PodcastPlayer.tsx`

Provides the audio playback interface for podcasts.

### `PodcastDetailPlayer.tsx`

Provides the player and controls for an individual podcast detail page.

### `PodcastCard.tsx`

Displays podcast information in reusable card-based UI.

### `Header.tsx`, `LeftSidebar.tsx`, `RightSidebar.tsx`

Provide the application's main navigation and layout structure.

---

## 🔐 Authentication

Authentication is implemented using **Clerk**.

The application uses Clerk environment variables for the publishable and secret keys and provides separate authentication routes under the `app/(auth)` directory.

---

## ☁️ Backend & Storage

The project uses **Convex** for backend functionality.

Convex is responsible for operations such as:

* Database interactions
* Podcast-related mutations
* Server-side actions
* File upload URL generation
* Audio storage
* Retrieving stored audio URLs

For example, the podcast generation component uses Convex mutations and actions to generate upload URLs, call the AI audio-generation function, and retrieve the final audio URL.

---

## 🎨 UI & Design

The application uses:

* Tailwind CSS
* Radix UI components
* Lucide icons
* Embla Carousel
* Custom reusable React components

The component structure separates reusable UI elements from application-specific podcast functionality, making the project easier to maintain and extend.

---

## 🔒 Environment Variables

The application requires environment configuration for services such as:

```text
Convex
Clerk
OpenAI
```

Example:

```env
CONVEX_DEPLOYMENT=your_convex_deployment
NEXT_PUBLIC_CONVEX_URL=your_convex_url

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

Replace the placeholder values with your own credentials.

---

## 🚧 Future Improvements

Possible improvements for future versions include:

* 🎤 More AI voice options
* 🌍 Multi-language podcast generation
* 📝 Automatic podcast transcription
* 📊 Podcast analytics and listener statistics
* ⭐ Favorites and playlists
* 📥 Podcast download functionality
* 🔗 Podcast sharing
* 🎵 Background audio playback
* 🧠 AI-generated episode summaries
* 🖼️ More advanced thumbnail customization
* 📱 Progressive Web App support

---



