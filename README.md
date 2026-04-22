TANK BLITZ — 3D Arena Combat
TANK BLITZ is a high-performance, browser-based 3D tank combat game. Built with Three.js, it features a third-person perspective where players navigate a customized arena to engage and destroy multiple enemy units. The project demonstrates the integration of hardware-accelerated 3D graphics, procedural audio generation, and autonomous AI behavior within a web environment.

Technical Architecture
3D Rendering & Graphics
Engine: Built using the Three.js library and WebGLRenderer for high-fidelity 3D rendering.

Lighting & Shadows: Utilizes a combination of Ambient, Directional, and Point lights with PCFSoftShadowMap for realistic environment shadows.

Visual Effects: Features a custom particle system for explosions, real-time muzzle flashes, and a THREE.Fog implementation for atmospheric depth.

Procedural Modeling: All game entities—including the player and enemy tanks—are constructed programmatically using primitive geometries.

Control Systems & Physics
Decoupled Turret Aiming: Implements the Pointer Lock API to allow mouse-based turret rotation independent of the tank's chassis movement.

Movement: A tank-drive system controlled via WASD or Arrow Keys.

Collision Detection: Real-time bounding box and distance-based collision detection for arena walls, obstacles, and projectile hits.

Procedural Audio
Web Audio API: Generates all sound effects (shooting, hits, and explosions) in real-time.

Oscillators: Uses sawtooth and square wave oscillators to synthesize mechanical and combat sounds without external audio files.

Enemy AI
State Machine: Opponents transition between Wander and Aggro states based on player proximity.

Automated Combat: AI units calculate lead targets and independently rotate their turrets to track and fire at the player.

Features
Dynamic HUD: Real-time tracking of health, score, and kills for the player and all active enemies.

Kill Feed: A scrolling notification system that logs combat events.

Responsive Environments: A custom-built arena featuring strategic obstacles and destructible elements.

Game State Management: Dedicated screens for game start, victory, and defeat scenarios.

Installation & Usage
Clone the repository or save the index.html file.

Open index.html in any modern web browser that supports WebGL 2.0.

Controls:

WASD / Arrows: Move Tank

Mouse: Aim Turret

Left Click / Space: Fire Cannon

R: Restart Game

Technologies Used
Core: JavaScript (ES6+), HTML5, CSS3

Graphics: Three.js (WebGL)

Audio: Web Audio API

Input: Pointer Lock API
