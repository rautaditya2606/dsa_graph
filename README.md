# Graph Visualizer

An interactive graph visualization tool similar to VisuAlgo.com, built with HTML, Tailwind CSS, JavaScript, and D3.js.

## Features

### Graph Operations
- **Add Nodes**: Click on empty space in the canvas to add nodes
- **Add Edges**: Select two nodes to create an edge between them
- **Edge Weights**: Assign weights to edges when creating them
- **Directed/Undirected**: Toggle between directed and undirected graphs
- **Delete Mode**: Remove nodes and edges by clicking on them
- **Clear Graph**: Remove all nodes and edges

### Algorithms
- **BFS (Breadth-First Search)**: Level-by-level traversal visualization
- **DFS (Depth-First Search)**: Path traversal visualization  
- **Dijkstra's Algorithm**: Shortest path calculation with step-by-step distance updates

### Visualization
- **Force-Directed Layout**: Automatic node positioning using D3.js physics simulation
- **Interactive Nodes**: Drag nodes to reposition them
- **Color Coding**: 
  - Blue: Normal nodes
  - Green: Visited nodes
  - Orange: Current node being processed
  - Red: Selected nodes
- **Edge Arrows**: Visual indicators for directed edges
- **Weight Labels**: Edge weights displayed on edges

### Animation Controls
- **Play**: Start automatic step-by-step animation
- **Pause**: Pause the current animation
- **Next Step**: Manually advance to the next algorithm step
- **Reset**: Clear all algorithm visualizations

## Usage

1. **Creating a Graph**:
   - Click on empty space to add nodes
   - Click on two nodes to create an edge between them
   - Enter a weight when prompted (default is 1)

2. **Running Algorithms**:
   - Select a starting node by clicking on it
   - Click the algorithm button (BFS, DFS, or Dijkstra)
   - Use animation controls to step through the algorithm

3. **Graph Management**:
   - Toggle between directed/undirected graphs
   - Use Delete Mode to remove nodes/edges
   - Clear the entire graph when needed

## Technical Implementation

- **Graph Representation**: Adjacency list using JavaScript Map
- **Visualization**: D3.js force simulation for automatic layout
- **Algorithms**: Implemented in pure JavaScript with step-by-step visualization
- **UI Framework**: Tailwind CSS for responsive design
- **Animation**: Custom animation system with play/pause/step controls

## File Structure

- `index.html`: Complete single-file application
- `README.md`: This documentation file

## Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript features
- SVG rendering
- CSS Grid and Flexbox

## Getting Started

Simply open `index.html` in any modern web browser. No additional setup or dependencies required - all libraries are loaded from CDN.
