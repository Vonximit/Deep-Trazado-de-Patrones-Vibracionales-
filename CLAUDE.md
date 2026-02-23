# CLAUDE.md - AI Assistant Guide for Deep Trazado de Patrones Vibracionales

## Project Overview

**Deep Trazado de Patrones Vibracionales** is a single-page educational web application for visualizing neurological vibrational patterns associated with 18 psychiatric and psychological conditions. It simulates EEG/EMG signals, maps therapeutic frequencies, and displays emotional state correlations through an interactive cyberpunk-styled UI.

This is **not** a medical diagnostic tool. All data is simulated for educational and research purposes.

## Repository Structure

```
Deep-Trazado-de-Patrones-Vibracionales-/
├── index.html      # Entire application (HTML + CSS + JS, ~1780 lines)
├── Readme.md       # Project documentation (Spanish)
└── CLAUDE.md       # This file
```

This is a **monolithic single-file application**. All HTML structure (~80 lines), CSS styling (~600 lines), and JavaScript logic (~1100 lines) are contained within `index.html`.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic document structure |
| CSS3 | Styling, animations, responsive layout (embedded in `<style>`) |
| JavaScript ES6+ | Application logic, DOM manipulation (embedded in `<script>`) |
| Chart.js (CDN) | Real-time EEG, frequency spectrum, and emotion charts |
| Font Awesome 6.4.0 (CDN) | UI iconography |

**No build tools, package managers, bundlers, linters, or test frameworks are configured.**

## How to Run

Open `index.html` directly in a modern browser (Chrome, Firefox, Safari, Edge):

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Requires JavaScript enabled and internet access for CDN dependencies (Chart.js, Font Awesome).

## Architecture

### Application Lifecycle

1. `window.addEventListener('load', ...)` triggers initialization
2. Loading overlay displays for 1500ms
3. Tutorial overlay shown to new users
4. `initCharts()` creates three Chart.js instances (EEG line, frequency radar, emotion bar)
5. `setInterval` loops run continuously: EEG simulation (50ms), frequency display (300ms)

### Core Functions

| Function | Purpose |
|---|---|
| `deepTrazadoPatronesVibracionales()` | Returns the master data object containing all 18 diagnostic patterns |
| `updateVisualization()` | Updates all UI panels, charts, and visual elements when a diagnosis is selected |
| `simulateEEG()` | Generates real-time EEG waveform data based on selected diagnosis |
| `initCharts()` | Initializes the three Chart.js chart instances |
| `printReport()` | Opens a new window with a formatted printable report |

### State Management

Global variables manage application state (no framework/library):

- `currentFrequency` - Active frequency value
- `currentDiagnosis` - Currently selected diagnosis key
- `therapyActive` - Boolean therapy toggle state
- `diagnosisHistory` - Array of recently viewed diagnoses
- `eegChart`, `frequencyChart`, `emotionChart` - Chart.js instances

### Data Model

Each of the 18 diagnostic patterns contains:

```javascript
{
  "frecuencia_dominante": "21Hz",       // Dominant neural frequency
  "zona": "plexo solar",                // Affected neuroanatomical zone
  "activador": "sobrecarga anticipatoria", // Primary trigger
  "terapia_freq": "10Hz (Alfa)",        // Recommended therapeutic frequency
  "armonico": "42Hz",                   // Harmonic resonance
  "emocion_dominante": "miedo difuso",  // Dominant emotion
  "eeg": "...",                         // EEG pattern description
  "emg": "...",                         // EMG pattern description
  "neurotransmisores": "...",           // Neurotransmitter status
  "severidad": "...",                   // Severity level
  "duracion_tratamiento": "..."         // Recommended treatment duration
}
```

### Supported Diagnoses (18)

| Category | Conditions |
|---|---|
| Anxiety Disorders | Generalized Anxiety, Social Phobia, OCD |
| Mood Disorders | Major Depression, Bipolar Disorder |
| Psychotic Disorders | Psychosis, Schizophrenia |
| Neurodevelopmental | ADHD, Autism Spectrum |
| Trauma-Related | PTSD, Dissociation |
| Personality Disorders | Borderline, Narcissism |
| Addictive Disorders | Addiction, Eating Disorders |
| Other | Burnout, Insomnia, Impostor Syndrome |

## Code Conventions

### Language

- All UI text, variable names, comments, and data values are in **Spanish**
- Commit messages and documentation may use English or Spanish

### Naming

- **JavaScript functions**: camelCase (`updateVisualization`, `simulateEEG`)
- **Data object keys**: snake_case (`frecuencia_dominante`, `terapia_freq`)
- **DOM element IDs**: camelCase (`diagnosisSelect`, `freqValue`, `crownPoint`)
- **CSS classes**: kebab-case (`control-panel`, `info-card`, `energy-point`)
- **CSS custom properties**: kebab-case with semantic prefixes (`--quantum-blue`, `--dark-space`, `--panel-bg`)

### CSS Design System

Custom properties define the color palette:

```css
--quantum-blue: #0ff0fc
--hologram-green: #00ff9d
--debug-purple: #bd00ff
--neural-orange: #ff7700
--dark-space: #0a0e17
--brain-pink: #ff00aa
--warning-yellow: #ffdd00
--success-green: #00ff80
```

The visual theme is a dark/neon cyberpunk aesthetic with glowing effects and gradient backgrounds.

### Responsive Breakpoint

Single breakpoint at `max-width: 1100px` switches from two-column grid to single-column layout.

### Accessibility

- ARIA labels on interactive elements (`aria-label`, `aria-labelledby`)
- `.sr-only` class for screen-reader-only content
- `<noscript>` fallback message
- Semantic HTML structure

## Development Guidelines

### Making Changes

Since this is a single-file application:

1. All edits happen in `index.html`
2. CSS is in the `<style>` block (lines ~9-624)
3. HTML markup is in the `<body>` (lines ~626-800)
4. JavaScript is in the `<script>` block (lines ~800-1780)
5. No build step required - refresh the browser to see changes

### Adding a New Diagnosis

1. Add a new `<option>` to the `#diagnosisSelect` dropdown in the HTML
2. Add a corresponding entry in the object returned by `deepTrazadoPatronesVibracionales()` with all required fields
3. Add frequency mapping data in the `frequencyData` object
4. Add emotion mapping data in the `emotionData` object
5. Test by selecting the new diagnosis from the dropdown

### Performance Considerations

- Two `setInterval` loops run continuously (50ms and 300ms) for EEG and frequency animations
- Chart.js instances update frequently; be cautious adding more real-time charts
- All data is hardcoded in memory (no lazy loading)

### Testing

No automated tests exist. Manual testing checklist:

- Verify all 18 diagnoses load correctly from the dropdown
- Confirm EEG chart animates for each diagnosis
- Test therapy start/stop functionality
- Check print report generation
- Verify responsive layout at < 1100px width
- Test with JavaScript disabled (noscript message should appear)

## Deployment

The application can be deployed as a static file to:

- **GitHub Pages** - serve directly from repository
- **Any static web server** - Apache, Nginx, S3, etc.
- **Local file** - `file://` protocol works (CDN resources need internet)

No build, compilation, or server-side processing required.

## External Dependencies (CDN)

| Library | URL | Version |
|---|---|---|
| Chart.js | `https://cdn.jsdelivr.net/npm/chart.js` | latest |
| Font Awesome | `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css` | 6.4.0 |

These load at runtime via CDN. No offline fallback is configured.
