# 3D Graphics Visualization

A 3D graphics rendering project that uses HTML5 Canvas and JavaScript to display rotating 3D shapes. This project implements perspective projection and 3D transformations to visualize various geometric objects.

## Features

- **Real-time 3D Rendering**: Displays rotating 3D models in real-time using HTML5 Canvas
- **Multiple 3D Shapes**: 12+ different geometric shapes to explore
- **3D Transformations**: Implements rotation, translation, and perspective projection
- **Interactive Visualization**: Watch shapes rotate in 3D space with smooth animation

## Available Shapes

### Basic Shapes
- **Cube** - A 3D rectangular box with 8 vertices and 6 faces
- **Pyramid** - A square-based pyramid with 5 vertices and 6 faces
- **Tetrahedron** - The simplest 3D shape with 4 vertices and 4 faces
- **Octahedron** - A double pyramid with 6 vertices and 8 faces

### Complex Polyhedra
- **Icosahedron** - A 20-faced shape with 12 vertices
- **Cupola** - A hybrid shape combining cube and pyramid elements
- **Diamond** - A gem-like shape with 10 vertices and 16 faces

### Decorative Shapes
- **Star** - A 10-pointed star shape with 16 vertices
- **Torus** - A donut-shaped object with 24 vertices
- **Sphere** - An approximate spherical shape with 22 vertices

### Complex Models
- **Penguin** - A complex 3D penguin model imported from an OBJ file

## Example Renders

### Cube
![Cube](images/cube.png)

### Penguin
![Penguin](images/penguin.png)

### Icosahedron
![Icosahedron](images/icosahdron.png)

## Getting Started

### Prerequisites
- Node.js and npm/pnpm
- A modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. Clone or download this project
2. Navigate to the project directory:
```bash
cd /path/to/3d_graphics
```

3. Install dependencies (optional for basic usage):
```bash
pnpm install
```

### Running the Project

Start the development server:
```bash
pnpm run dev
```

Then open your browser and navigate to:
```
http://localhost:8000
```

The default shape is the pyramid. You'll see it rotating in 3D space!

## Switching Between Shapes

To view different shapes, edit the import statement in `app.js`:

```javascript
// Change this line to load different shapes
import { vs, faces } from "./cube.js";
```

Example imports:
```javascript
import { vs, faces } from "./cube.js";
import { vs, faces } from "./pyramid.js";
import { vs, faces } from "./tetrahedron.js";
import { vs, faces } from "./octahedron.js";
import { vs, faces } from "./icosahedron.js";
import { vs, faces } from "./diamond.js";
import { vs, faces } from "./star.js";
import { vs, faces } from "./cupola.js";
import { vs, faces } from "./torus.js";
import { vs, faces } from "./sphere.js";
import { vs, faces } from "./penguin.js";
```

## Project Structure

```
.
├── app.js              # Main application logic and rendering engine
├── index.html          # HTML entry point
├── package.json        # Project configuration
├── cube.js             # Cube shape coordinates and faces
├── pyramid.js          # Pyramid shape coordinates and faces
├── tetrahedron.js      # Tetrahedron shape
├── octahedron.js       # Octahedron shape
├── icosahedron.js      # Icosahedron shape
├── diamond.js          # Diamond shape
├── star.js             # Star shape
├── cupola.js           # Cupola shape
├── torus.js            # Torus shape
├── sphere.js           # Sphere shape
├── penguin.js          # Penguin model (from https://github.com/Max-Kawula/penger-obj)
├── images/             # Screenshot images of the shapes
└── README.md           # This file
```

## How It Works

### 3D Coordinate System
Each shape is defined by:
- **vertices (vs)**: Array of 3D points with {x, y, z} coordinates
- **faces**: Array of face definitions, where each face is an array of vertex indices

### Rendering Pipeline
1. **Translation**: Moves vertices along the Z-axis
2. **Rotation**: Rotates vertices around the XZ plane
3. **Projection**: Converts 3D coordinates to 2D using perspective projection
4. **Screenspace**: Maps projected coordinates to canvas dimensions
5. **Rendering**: Draws lines connecting vertices to display edges

### Key Functions
- `rotate_xz(point, angle)` - Rotates a point around the XZ plane
- `translate_z(point, dz)` - Translates a point along the Z-axis
- `project(point)` - Applies perspective projection to convert 3D to 2D
- `screen(point)` - Maps projected coordinates to screen space
- `line(p1, p2)` - Draws a line between two 2D points

## Customization

### Change Canvas Size
Edit `app.js`:
```javascript
game.width = 1000;  // Change width
game.height = 1000; // Change height
```

### Change Colors
```javascript
const BACKGROUND = "#101010";  // Background color
const FOREGROUND = "#50FF50";  // Shape color
```

### Adjust Rotation Speed
Edit the FPS or angle increment in `app.js`:
```javascript
const FPS = 60;
angle += Math.PI * dt;  // Change Math.PI multiplier for different speeds
```

### Change Initial Distance
```javascript
let dz = 1;  // Initial Z-distance from camera
```

## Creating Custom Shapes

To create a new shape:

1. Create a new JavaScript file (e.g., `myshape.js`)
2. Define vertices as an array of {x, y, z} objects
3. Define faces as an array of vertex indices
4. Export both `vs` and `faces`:

```javascript
export const vs = [
  { x: 0.1, y: 0.2, z: 0.3 },
  { x: -0.1, y: -0.2, z: 0.3 },
  // ... more vertices
];

export const faces = [
  [0, 1, 2],  // Triangle connecting vertices 0, 1, 2
  [1, 2, 3],  // Another face
  // ... more faces
];
```

5. Import it in `app.js`:
```javascript
import { vs, faces } from "./myshape.js";
```

## Technologies Used

- **HTML5 Canvas**: For 2D graphics rendering
- **Vanilla JavaScript**: Pure JS, no external libraries
- **ES6 Modules**: Modern JavaScript module system

## Performance Notes

- Canvas rendering is single-threaded
- Smooth 60 FPS animation on modern browsers
- Performance depends on vertex and face count
- The penguin model is the most complex with 324+ vertices

## Browser Compatibility

- Chrome/Chromium 60+
- Firefox 55+
- Safari 10.1+
- Edge 79+

## Known Issues

- Complex shapes (penguin) may have visual artifacts due to face ordering
- No hidden surface removal (all edges are drawn)
- No lighting or shading (wireframe only)

## Future Enhancements

- [ ] Add hidden surface removal (backface culling)
- [ ] Implement lighting and shading
- [ ] Add mouse controls for rotation
- [ ] Add texture mapping
- [ ] Implement depth sorting for better visual rendering
- [ ] Add more complex models from OBJ files

## Credits

- Penguin model sourced from [Max Kawula's Penguin OBJ](https://github.com/Max-Kawula/penger-obj)

## License

This project is open source and available under the MIT License.

## Author

Created as a JavaScript 3D graphics learning project.
