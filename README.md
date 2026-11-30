## About the Project

<p align="center">

<img src="https://github.com/ISBANDURAHUMAN-R/PRANK/actions/workflows/ci.yml/badge.svg" alt="CI">   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">   <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">   <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
graph TD
    subgraph TriggerLayer ["Interaction Layer"]
        UserAction["User Click\n/<br/>Key\nInteraction\n"] --> EventTrigger["Prank\nState<br/>Acti\nvator"]
    end

    subgraph VisualEngine ["CSS3 Animation FX"]
        EventTrigger --> GlitchClass["Inject\nJitter\n&<br/>Glitch\nCSS"]
        GlitchClass --> TransformMatrix["Viewport\nTransform<b\nr/>Shifts"]
        GlitchClass --> ColorInvert["High-Frequency<br/>Co\n\nlor Inversion"]
    end

    subgraph AudioEngine ["Web Audio Synthesis"]
        EventTrigger --> AudioCtx["AudioContext<br/>Init\n\nialization"]
        AudioCtx --> Osc["Oscillator\nWave<br/>\nGenerator"]
        AudioCtx --> Noise["Procedural\nNoise<br/\n>Buffer"]
        Osc & Noise --> GainNode["Gain\nDynamic<br/>Mod\nulator"]
        GainNode --> Speaker["Audio\nOutput<br/>Des\ntination\n"]
    end
```

```mermaid
flowchart LR
    Start["Open\nindex.html<br/>\nin\nBrowser"] --> Load["Load DOM,\nCSS\n&<br/>script.js"]
    Load --> Wait["Wait\nfor\nUser<br/>Interact\nion"]
    Wait --> Trigger["User\nClicks\nor<br/>Presses\nKey"]
    Trigger --> Visual["Apply\nGlitch\n&<br/>Jitter\n\nKeyframes"]
    Trigger --> Audio["Start\nWeb\nAudio<br/>Oscilla\ntor\n& Noise"]
    Visual --> Loop["Continuous\nFX<br/>Un\ntil Page\nClose"]
    Audio --> Loop
```

```mermaid
graph TD
    subgraph TriggerLayer ["Interaction Layer"]
        UserAction["User Click /<br/>Key\nInteraction"] --> EventTrigger["Prank\nState<br/>Activator"]
    end

    subgraph VisualEngine ["CSS3 Animation FX"]
        EventTrigger --> GlitchClass["Inject Jitter\n&<br/>Glitch CSS"]
        GlitchClass --> TransformMatrix["Viewport\nTransform<br/>Shifts"]
        GlitchClass --> ColorInvert["High-Frequency<br/>Co\nlor Inversion"]
    end

    subgraph AudioEngine ["Web Audio Synthesis"]
        EventTrigger --> AudioCtx["AudioContext<br/>Init\nialization"]
        AudioCtx --> Osc["Oscillator\nWave<br/>Generator"]
        AudioCtx --> Noise["Procedural\nNoise<br/>Buffer"]
        Osc & Noise --> GainNode["Gain\nDynamic<br/>Modulator"]
        GainNode --> Speaker["Audio\nOutput<br/>Destination\n"]
    end
```

```mermaid
flowchart LR
    Start["Open\nindex.html<br/>in\nBrowser"] --> Load["Load DOM, CSS\n&<br/>script.js"]
    Load --> Wait["Wait for\nUser<br/>Interaction"]
    Wait --> Trigger["User Clicks\nor<br/>Presses Key"]
    Trigger --> Visual["Apply Glitch\n&<br/>Jitter\nKeyframes"]
    Trigger --> Audio["Start Web\nAudio<br/>Oscillator\n& Noise"]
    Visual --> Loop["Continuous\nFX<br/>Until Page\nClose"]
    Audio --> Loop
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

Project Prank is a client-side interactive web animation and audio experiment. It combines rapid CSS keyframe glitch transformations, viewport jitter animations, and procedural sound synthesis via the Web Audio API to deliver a lighthearted visual prank experience directly in the browser without external assets or dependencies.

## System Architecture

```mermaid
graph TD
    subgraph TriggerLayer ["Interaction Layer"]
        UserAction["User Click /<br/>Key Interaction"] --> EventTrigger["Prank State<br/>Activator"]
    end

    subgraph VisualEngine ["CSS3 Animation FX"]
        EventTrigger --> GlitchClass["Inject Jitter &<br/>Glitch CSS"]
        GlitchClass --> TransformMatrix["Viewport Transform<br/>Shifts"]
        GlitchClass --> ColorInvert["High-Frequency<br/>Color Inversion"]
    end

    subgraph AudioEngine ["Web Audio Synthesis"]
        EventTrigger --> AudioCtx["AudioContext<br/>Initialization"]
        AudioCtx --> Osc["Oscillator Wave<br/>Generator"]
        AudioCtx --> Noise["Procedural Noise<br/>Buffer"]
        Osc & Noise --> GainNode["Gain Dynamic<br/>Modulator"]
        GainNode --> Speaker["Audio Output<br/>Destination"]
    end
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Start["Open index.html<br/>in Browser"] --> Load["Load DOM, CSS &<br/>script.js"]
    Load --> Wait["Wait for User<br/>Interaction"]
    Wait --> Trigger["User Clicks or<br/>Presses Key"]
    Trigger --> Visual["Apply Glitch &<br/>Jitter Keyframes"]
    Trigger --> Audio["Start Web Audio<br/>Oscillator & Noise"]
    Visual --> Loop["Continuous FX<br/>Until Page Close"]
    Audio --> Loop
```

## Clone The Repository

git clone https://github.com/ISBANDURAHUMAN-R/PRANK.git
cd PRANK
```

## Usage

Open `index.html` directly in a web browser, or serve it locally:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser and interact with the page to trigger the visual and audio effects.

## Testing

No automated test suite is configured. Verify functionality manually by opening `index.html` in a modern browser and confirming that visual jitter animations and Web Audio API sound synthesis trigger on user interaction.

## Future Improvements

- Add configurable intensity presets and a safe toggle/stop button.
- Support custom audio waveform selection and mute controls.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, and open a pull request with a clear description of your changes.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

