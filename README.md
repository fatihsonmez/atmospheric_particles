# atmospheric_particles — Snow, Snowfall & Particle Background Effects for Flutter

[![pub package](https://img.shields.io/pub/v/atmospheric_particles.svg)](https://pub.dev/packages/atmospheric_particles)
[![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](https://opensource.org/license/BSD-3-Clause)

A lightweight, highly customizable Flutter package for **falling snow**, **snowfall**, **floating particles** and other **animated backgrounds**. Wrap any widget with `AtmosphericParticles` to add a winter snow effect to your app, a Christmas or holiday theme to a banner, or drifting dust, embers and sparkles behind a login screen, onboarding page or card.

Works on Android, iOS, web, macOS, Windows and Linux with no dependencies except Flutter.

<p float="left">
<img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExaXZ5aWZtbTdwd21oY3ZnZ2UydWhlZXZvdXdmbXlkZGo1M283YmVnMSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/eLGnnTMU3MKREaAkXD/giphy.gif" height="600" alt="Flutter particle animation background demo" />
<img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExOG4wYTM1aTI4ZW5hM3VheTB4MGQ4Y2Zmc2Z5a2lxbnlhaGhnb2thcCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/1JgEFkYsCLK3mdtbR2/giphy.gif" height="600" alt="Flutter atmospheric particles effect with fade" />
</p>

## Quick Start: Falling Snow Effect in Flutter

Want snow in your app this winter? This is all you need:

```dart
AtmosphericParticles(
  particleColor: Colors.white.withValues(alpha: 0.8),
  particleCount: 150,
  minParticleRadius: 1,
  maxParticleRadius: 3,
  minVerticalVelocity: 20,   // positive = falls down
  maxVerticalVelocity: 60,
  minHorizontalVelocity: -15, // gentle sideways drift
  maxHorizontalVelocity: 15,
  child: const Center(child: Text('Happy Holidays!')),
)
```

Put it over a dark background (for example a night-blue `Container` or `Scaffold`) and the snowflakes fall, drift, and wrap around the edges forever. More winter recipes are in [Snow & Winter Presets](#snow--winter-presets) below.

## Features

* **Snow & Winter Effects:** Gentle snowfall, a heavy blizzard or a Christmas banner, with only a few parameters. See the [presets](#snow--winter-presets).
* **Highly Customizable:** Control particle color, size, count, and speed.
* **Directional Control:** Set minimum and maximum velocities for both horizontal and vertical axes.
* **Directional Fade:** Apply a fade effect from the top, bottom, left, or right.
* **Lightweight:** Particles are drawn in batches, so even thousands of them stay at 60 fps.
* **Accessible:** The animation stops when the platform asks to reduce motion.
* **Easy to Use:** Get started immediately with beautiful default parameters.

## Getting Started

### 1. Installation

Requires Flutter 3.27 or later.

Add the package to your `pubspec.yaml` file:

```yaml
dependencies:
  atmospheric_particles: ^1.1.1
```

Or, run this command in your terminal:

```bash
flutter pub add atmospheric_particles
```

### 2. Import

Import the package into your Dart file:

```dart
import 'package:atmospheric_particles/atmospheric_particles.dart';
```

## Usage

The `AtmosphericParticles` widget can be wrapped around any widget. By default it fills the space its parent gives it. Inside a `Column`, `Row` or scroll view, where that space is unbounded, it takes the size of its `child` instead.

### Basic Example

This will create a particle field using the beautiful default parameters.

```dart
SizedBox(
  height: 200,
  width: double.infinity,
  child: AtmosphericParticles(
    child: Center(
      child: Text(
        'Hello Particles!',
        style: TextStyle(fontSize: 24, color: Colors.white),
      ),
    ),
  ),
)
```

### Advanced Customization Example

You can customize nearly every aspect of the particle field.

```dart
// ... inside your build method
SizedBox(
  height: 100,
  width: double.infinity,
  child: AtmosphericParticles(
    particleColor: Colors.blue,
    minParticleRadius: 2,
    maxParticleRadius: 4,
    particleCount: 100,
    fadeDirection: FadeDirection.bottom,
    minVerticalVelocity: -30,
    maxVerticalVelocity: -10,
    minHorizontalVelocity: -30,
    maxHorizontalVelocity: -10,
    child: const Center(child: Text('Customized Particles')),
  ),
)
```

## Snow & Winter Presets

Copy-paste recipes for seasonal and holiday themes. Positive `VerticalVelocity` values make particles fall down; negative values make them rise.

### Gentle Snowfall

Soft, slow snow for a calm winter background.

```dart
AtmosphericParticles(
  particleColor: Colors.white.withValues(alpha: 0.7),
  particleCount: 120,
  minParticleRadius: 1,
  maxParticleRadius: 2.5,
  minVerticalVelocity: 15,
  maxVerticalVelocity: 40,
  minHorizontalVelocity: -10,
  maxHorizontalVelocity: 10,
  child: yourWidget,
)
```

### Blizzard / Snowstorm

Lots of fast snow blown sideways by the wind.

```dart
AtmosphericParticles(
  particleColor: Colors.white.withValues(alpha: 0.9),
  particleCount: 600,
  minParticleRadius: 1,
  maxParticleRadius: 3,
  minVerticalVelocity: 120,
  maxVerticalVelocity: 250,
  minHorizontalVelocity: 80,
  maxHorizontalVelocity: 160,
  child: yourWidget,
)
```

### Christmas / Holiday Banner

Snow falling over a header that fades out toward the bottom, so the content below stays readable.

```dart
SizedBox(
  height: 180,
  width: double.infinity,
  child: ColoredBox(
    color: const Color(0xFF0B1E3F), // night blue
    child: AtmosphericParticles(
      particleColor: Colors.white,
      particleCount: 100,
      minParticleRadius: 1,
      maxParticleRadius: 3,
      minVerticalVelocity: 25,
      maxVerticalVelocity: 60,
      minHorizontalVelocity: -15,
      maxHorizontalVelocity: 15,
      fadeDirection: FadeDirection.bottom,
      childAlignment: Alignment.center,
      child: const Text(
        'Merry Christmas!',
        style: TextStyle(fontSize: 28, color: Colors.white),
      ),
    ),
  ),
)
```

### Snow in Front of Your Content

Set `particlesInFront: true` to let snow fall over images, cards or the whole screen.

```dart
AtmosphericParticles(
  particlesInFront: true,
  particleColor: Colors.white.withValues(alpha: 0.8),
  minVerticalVelocity: 20,
  maxVerticalVelocity: 60,
  minHorizontalVelocity: -15,
  maxHorizontalVelocity: 15,
  child: Image.asset('assets/winter_cabin.jpg', fit: BoxFit.cover),
)
```

### More Effects

The same widget does more than snow:

| Effect | `particleColor` | Vertical velocity | Horizontal velocity |
| :--- | :--- | :--- | :--- |
| Rising embers / fire sparks | orange, `Color(0xFFFF8A00)` | `-120` to `-40` | `-20` to `20` |
| Fireflies / floating dust | soft yellow with alpha | `-10` to `10` | `-10` to `10` |
| Bubbles | light blue with alpha, larger radius | `-60` to `-20` | `-5` to `5` |
| Starfield / space drift | white, small radius | `0` to `0` | `-30` to `-10` |

## Widget Properties (API)

| Property | Type | Description |
| :--- | :--- | :--- |
| **`child`** | `Widget` | The widget to display on top of (or behind) the particle field. |
| **`childAlignment`** | `AlignmentGeometry` | How the `child` is aligned within the stack. Defaults to `Alignment.topCenter`. |
| **`fadeDirection`** | `FadeDirection` | The direction of the opacity gradient. Can be `FadeDirection.top`, `bottom`, `left`, `right`, or `none`. Defaults to `FadeDirection.none`. |
| **`particleColor`** | `Color` | The color of the particles. Alpha is respected — pass a color with opacity to make all particles semi-transparent. Defaults to deep purple (`Color(0xFF673AB7)`). |
| **`particleCount`** | `int` | The total number of particles to render. `0` shows none and stops the animation. Defaults to `200`. |
| **`minParticleRadius`** | `double` | The minimum radius of each particle. Must be greater than `0`. Defaults to `2`. |
| **`maxParticleRadius`** | `double` | The maximum radius of each particle. Defaults to `2`. |
| **`minVerticalVelocity`** | `double` | The minimum vertical speed in pixels per second. Negative values move upward. Defaults to `-100`. |
| **`maxVerticalVelocity`** | `double` | The maximum vertical speed in pixels per second. Negative values move upward. Defaults to `-20`. |
| **`minHorizontalVelocity`** | `double` | The minimum horizontal speed in pixels per second. Negative values move left. Defaults to `10`. |
| **`maxHorizontalVelocity`** | `double` | The maximum horizontal speed in pixels per second. Negative values move left. Defaults to `30`. |
| **`width`** | `double` | Width of the particle canvas. Defaults to `double.infinity` (fills available width, or the `child`'s width if the width is unbounded). |
| **`height`** | `double` | Height of the particle canvas. Defaults to `double.infinity` (fills available height, or the `child`'s height if the height is unbounded). |
| **`particlesInFront`** | `bool` | Whether the particles should be rendered in front of the child widget. Defaults to `false`. |

## Keywords

Flutter snow effect, snowfall animation, falling snow widget, winter theme, Christmas animation, holiday background, particle background, animated background, particle system, floating particles, atmospheric effects.

## Additional Information

### Have Suggestions or Find a Bug?

If you have any suggestions or encounter a bug, we'd love to hear from you!

  * **Visit the GitHub Repository:** For the source code, to see existing issues, or to learn more about the project: [atmospheric\_particles on GitHub](https://github.com/fatihsonmez/atmospheric_particles)
  * **Open an Issue on GitHub:** This is the preferred method for tracking bugs and feature requests.
  * Email me at fatih.sonmez@bosphorusiss.com

### License

This package is licensed under the [The 3-Clause BSD License](https://opensource.org/license/BSD-3-Clause).
