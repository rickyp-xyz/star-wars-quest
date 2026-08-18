# Star Wars Quest

**Star Wars Quest** is an interactive web application built with React, TypeScript, and Tailwind CSS. It allows Star Wars fans to select their favorite galactic heroes, rate their passion for the franchise, and test their destiny by revealing a randomized Star Wars character to see if it matches their choice.

## Key Features

* **Passion Rating Slider:** A dynamic slider from 0 to 10 that grades your connection to the Force. Sliding to 0 warns of the Dark Side, while reaching 10 crowns you a Jedi Master.
* **Character Selector:** Choose your hero by typing their name manually or using quick-select buttons for popular heroes like Luke Skywalker, Han Solo, Rey, or Din Djarin.
* **Destiny Generator:** Press a button to randomly summon a Star Wars character, complete with their image, faction affiliation, iconic weapon, and famous quote.
* **Choice Comparison:** Instantly compare your selected hero against the randomly generated character to see if your fates align.

## Built With

* **React (v18+):** For building a responsive, component-driven user interface.
* **TypeScript:** For ensuring type-safe, reliable, and predictable code logic.
* **Tailwind CSS:** For modern, clean, and mobile-friendly styling.

## Project Structure

```text
src/
├── assets/img/                     # Character profile images
├── components/                     # Reusable interface sections
│   ├── footer/                     # Page footer
│   ├── game/                       # Main application workspace
│   │   ├── CharacterSelector.tsx   # Hero selection form
│   │   ├── Game.tsx                # Main layout wrapper
│   │   ├── RandomCharacter.tsx     # Character generator & comparison
│   │   └── RatingSlider.tsx        # Interactive Force slider
│   └── header/                     # Page navigation and title
├── styles/
│   └── globals.css                 # Core global styles and Tailwind layout
├── App.tsx                         # Root component housing the core app skeleton
└── index.tsx                       # Main application entry point
```

## Installation & Setup

Follow these quick steps to run the project locally on your machine:

### 1. Clone the repository

```bash
git clone https://github.com/rickyp-xyz/star-wars-quest
cd star-wars-quest
```

### 2. Install dependencies

Ensure you have Node.js installed, then run:

```bash
npm install
```

### 3. Start the development server

```bash
npm start
```

The application will open automatically in your browser at `http://localhost:3000`.

## How to Play

1. Adjust the slider at the top to display your level of Star Wars fandom.
2. Select your hero using the custom input box or click one of the quick-select buttons.
3. Click **"Reveal Your Character"** on the right side to randomly generate a Star Wars legend.
4. Click **"Compare with Your Choice"** to see if your prediction matches your destiny!
