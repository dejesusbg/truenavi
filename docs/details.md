# How TrueNavi works inside

[Back to the README](../README.md)

## What each part does

### Native Application (Voice-Controlled Navigation)

It's a prototype: it starts from a fixed point, and reads the instructions one after another without following the person.

-   **Conversational Flow**: A state-driven conversational UI to guide users through setting up navigation.
-   **Voice Recognition**: Utilizes a hidden WebView with the `webkitSpeechRecognition` API for continuous and accurate voice command recognition.
-   **Speech Synthesis**: Delivers clear, audible turn-by-turn instructions and system feedback using `expo-speech`.
-   **Route Calculation**: Fetches optimized routes from the backend API, including total distance and path details.
-   **Map-Based Navigation**: Visualizes the user's route, current location, and navigation segments on a map using `react-native-maps`.
-   **Dynamic Weather Updates**: Optionally provides current weather conditions (temperature and chance of rain) at the start of a route.
-   **User Preferences**: Allows users to configure language (English/Spanish), weather updates, and haptic feedback.
-   **Permission Handling**: Gracefully requests and manages required permissions for location and microphone access.

### Web Application (Admin Dashboard)

-   **Secure Authentication**: JWT-based authentication for administrators with protected routes managed via Next.js middleware.
-   **Administrator Management**: A dashboard to create, view, search, edit, and delete administrator accounts.
-   **Interactive Map Editor**: A Leaflet-based map interface (`react-leaflet`) for visualizing and editing the navigation graph.
-   **Graph Management**:
    -   Create named or intermediate nodes directly on the map.
    -   Create edges (connections) between nodes by selecting them.
    -   Delete nodes and edges with confirmation.
-   **Contextual Tools**: A tool palette for switching between editing modes (add node, add connection, delete), with keyboard shortcuts for efficiency.
-   **UI Feedback**: Real-time status messages and modals to guide administrative actions.

## What it's made with

The project is a monorepo containing two main packages:

-   **`native/`**: The React Native application built with Expo.
    -   **Framework**: Expo (SDK 52), React Native
    -   **Routing**: Expo Router
    -   **UI & Maps**: React Native Maps, React Native Vector Icons
    -   **Audio**: `expo-speech`, `@react-native-voice/voice`
    -   **Location**: `expo-location`
    -   **Language**: TypeScript
    -   **State Management**: Custom `useReducer` hook for flow control.

-   **`web/`**: The Next.js administrative dashboard.
    -   **Framework**: Next.js 15 (with Turbopack)
    -   **UI & Styling**: React 19, Tailwind CSS
    -   **Maps**: Leaflet, React-Leaflet
    -   **Language**: TypeScript
    -   **Authentication**: JWT stored in cookies
