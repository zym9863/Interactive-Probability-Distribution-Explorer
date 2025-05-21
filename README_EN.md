# Interactive Probability Distribution Explorer | 概率分布交互式探索器

English | [简体中文](./README.md)

An interactive probability distribution visualization tool built with Vue 3, TypeScript, and Chart.js, helping users intuitively understand and explore the characteristics of various probability distributions.

## Features

- **Multiple Probability Distributions**: Currently supports Normal and Poisson distributions, expandable to more distribution types
- **Real-time Parameter Adjustment**: Intuitively adjust distribution parameters via sliders and see distribution changes in real-time
- **Probability Calculation**: Calculate probability values within specified intervals
- **Visualization Charts**: High-quality distribution charts drawn using Chart.js
- **Responsive Design**: Adapts to devices with different screen sizes

## Technology Stack

- **Frontend Framework**: Vue 3
- **Development Language**: TypeScript
- **Build Tool**: Vite
- **Chart Library**: Chart.js
- **Styling**: CSS variables and custom design system

## Quick Start

### Install Dependencies

```bash
npm install
```

### Development Mode

```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── components/              # Components directory
│   ├── DistributionSelector.vue  # Distribution selector
│   ├── ParameterAdjuster.vue     # Parameter adjuster
│   ├── DistributionChart.vue     # Distribution chart
│   └── ProbabilityCalculator.vue # Probability calculator
├── App.vue                  # Main application component
├── main.ts                  # Application entry
└── style.css                # Global styles
```

## Supported Probability Distributions

1. **Normal Distribution**
   - Parameters: Mean (μ), Standard Deviation (σ)
   - Characteristics: Bell-shaped curve, symmetric distribution

2. **Poisson Distribution**
   - Parameters: λ (average number of events per unit time/space)
   - Characteristics: Describes the probability of the number of random events occurring in a unit of time

## Future Plans

- Add more probability distribution types (such as Binomial, Exponential, etc.)
- Add detailed explanations of distribution characteristics
- Support numerical input for distribution parameters
- Add multi-distribution comparison functionality
- Add data export functionality

## License

MIT
