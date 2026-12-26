<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="420" alt="truenavi">
  </picture>
</h1>

<p align="center"><b>Say where you’re going, and it reads you the way out loud.</b><br>The prototype of a navigation app for blind people.</p>

<p align="center">
  <img src="home.jpg" width="230" alt="TrueNavi asks “hola, soy truenavi, ¿a dónde vamos hoy?” and hears “edificio bienestar”.">
  &nbsp;
  <img src="navigation.jpg" width="230" alt="A route on the map of Universidad del Magdalena. TrueNavi says “go straight, 118 meters”.">
</p>


TrueNavi asks where you want to go, listens, and reads you the way. You don't need to look at the screen or find a button.

> [!WARNING]
> **Don't use it to walk somewhere yet.** It doesn't follow you: it always starts from the same place, and reads the instructions one after
> another, whether you've moved or not.

## What it's like

- It asks "Where are we headed?"
- You say the name of a place.
- It tells you the temperature and the chance of rain before you leave, if you want.
- "Go straight, 118 meters." "Please, turn to the left."
- "You have arrived."

It speaks English and Spanish, and it understands a name even if it doesn't hear it perfectly.

## How it's made

There are three parts:

- **The app**, for the person who is walking.
- **The website**, where someone draws the places and paths the app knows.
- **[TrueNavi API](https://github.com/dejesusbg/truenavi-api)**, which keeps that map and finds the shortest way.

## Get TrueNavi

You need:

- [Node.js](https://nodejs.org) 18 or later.
- [TrueNavi API](https://github.com/dejesusbg/truenavi-api) running on your computer. Start with that one.
- A phone with [Expo Go for SDK 52](https://expo.dev/go), or an Android or iPhone simulator.

Then:

1. Download it. This installs the app and the website:

   ```sh
   git clone https://github.com/dejesusbg/truenavi.git && cd truenavi && npm install
   ```

2. Tell both where the API is. Your phone needs your computer's address on your Wi-Fi, not `localhost`:

   ```sh
   echo "NEXT_PUBLIC_API=http://localhost:5000/api" > web/.env.local
   echo "EXPO_PUBLIC_API=http://192.168.1.10:5000/api" > native/.env
   ```

3. Start the website with `npm run web`, and open [localhost:3000](http://localhost:3000).
4. Start the app with `npm run native`, and scan the code with your phone.

## How to use it

**Draw the map first,** on the website:

1. Sign in, and open the map.
2. Press **N** and click to add a place. Give it a name if people will ask for it.
3. Press **C** and click two places to connect them. The app only uses paths you draw.

**Then, in the app,** answer three questions the first time: language, weather and vibration. After that, just say where you're going.

## Is it safe?

- It's a prototype. It doesn't know where you are while you walk.
- It only knows the places and paths someone drew. It can't see traffic, crossings, stairs or anything in your way.
- It needs your location and your microphone. It asks for both.
- The browser inside the app turns your voice into text, so it may send it to Google or Apple. The weather comes from [Open-Meteo](https://open-meteo.com).
- You don't need an account. Your settings are saved under a random number, not your name.

## Questions

**Does it work in my city?** Only where someone has drawn the map. The one in the pictures is Universidad del Magdalena, in Colombia.

**Why does it say there's no route?** The two places aren't connected on the map. Join them on the website.

**Where does it start from?** From a fixed point in the code. To use your real position, change the line marked `development` for the one marked `production` in
[`navigation.ts`](native/utils/flow/navigation.ts).

**Can I change my answers later?** Yes, in the app's settings. You can also start over from there.

## Want to help?

You can [see how it works inside](docs/details.md), or [open an issue](https://github.com/dejesusbg/truenavi/issues). Making it follow the person as they walk is what it needs the most. If you use a screen reader or a cane, your
opinion helps the most.

[MIT license](LICENSE)
