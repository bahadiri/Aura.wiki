# Saga Project Specification

## 1. Project Overview
The **Saga Project** is an interactive brainstorming tool designed to help users analyze movies they like, extract core themes, and generate new movie ideas or creative prompts based on those themes. It mirrors the workflow of the *GibiGibi* series project but focuses on cinematic content.

## 2. Goals
- **Brainstorming**: Facilitate a creative flow where users discuss movies.
- **Theme Extraction**: Analyze selected movies to identify common tropes, styles, and "vibe".
- **Agentic Enrichment**: Use AI agents to enrich movie data (plot, visual style, director style) beyond basic metadata.
- **Shared Aura Core**: Utilize **Aura** (the conversational agent and window manager) to facilitate the brainstorming and interaction.

## 3. Core Features

### 3.1 Data Source & Management
- **Primary Database**: external API (e.g., **TMDB** - The Movie Database) for retrieving movie metadata (title, year, director, poster, cast).
- **Local Database**:
  - Store "Enriched" data (Deep Plot, Visual Style Tags, Director Habits).
  - Caching mechanism to avoid re-enriching popular movies.
- **Search**: Auto-complete search for movies.

### 3.2 User Workflow
1. **Search & Select**: User searches for movies (e.g., "The Grand Budapest Hotel", "Blade Runner").
2. **Enrichment (Background)**:
   - System fetches basic data.
   - **Agentic Worker** enriches data: "What is the visual style?", "Key themes?".
   - *UI shows "Gathering Aura..." or hourglass.*
3. **Selection Review**: User confirms the list of movies.
4. **Theme Analysis**: System analyzes the combination of movies to find a collective "vibe" or thematic summary.
5. **Brainstorming Session (With Aura)**:
   - Voice-enabled chat mediated by **Aura** (the agent).
   - User discusses what they like/dislike.
   - Aura suggests ideas based on the analyzed themes.
6. **Output**: Generate a spec/script/premise for a *new* movie.

### 3.3 Agentic Enrichment
- **Worker Agents**:
  - `PlotAnalyzer`: Summarizes plot with focus on themes.
  - `VisualsAnalyzer`: Extracts color palettes, camera styles.
  - `CharacterArchetypeAnalyzer`: Identifies character tropes.
- **Caching**: Results are stored in a local SQLite/JSON structure to speed up future lookups.

## 4. Architecture

### 4.1 Frontend (React + Vite)
- **Shared Package**: `Aura` (Voice, Window, Agent Manager).
- **Screens**:
  - `MovieSearchScreen`
  - `MovieSelectionScreen`
  - `AuraAnalysisScreen`
  - `BrainstormScreen` (reuses generic Aura flow)

### 4.2 Backend (Python/FastAPI)
- **API Endpoints**:
  - `/api/movies/search`: Proxy to TMDB.
  - `/api/movies/enrich`: Trigger agentic enrichment.
  - `/api/analyze-themes`: theme analysis.
  - `/api/chat/movie-reflection`: Movie-specific chat context.

## 5. Aura Integration
- **Voice**: Standard Aura voice interface.
- **Agent Manager**:
  - Handles the conversation loop.
  - **Context**: Injected with Movie Data instead of Series Episodes.

## 6. Implementation Plans Required
1. **Aura Extraction**: (Current Task) - Decouple Aura from GibiGibi.
2. **Movie Backend Setup**: Setup FastAPI + TMDB Client + SQLite Cache.
3. **Movie Frontend Setup**: Scaffold React App + Aura Integration.
