# Chemical Plant Monitor

A professional web-based application for creating Process Flow Diagrams (PFD) and monitoring chemical plant data in real-time.

## 🚀 Live Demo

Visit: `https://[your-username].github.io/[repository-name]/`

## ✨ Features

### PFD Builder
- **Drag-and-drop equipment library**: Feed, Product, Reactor, Separator, Tank, Heater, Cooler, Heat Exchanger, Pump, Valve, Mixer
- **Stream connections**: Connect equipment with labeled process streams
- **Interactive canvas**: Pan, zoom, and organize your process flow diagram
- **Save & Load**: Single-file save/load with embedded data in PNG format

### Data Monitoring
- **CSV data upload**: Upload time-series data for each stream
- **Live plotting**: Sequential data plotting with pause/resume controls
- **Multi-metric visualization**: Temperature, Pressure, Flow Rate, Concentration
- **Statistical analysis**: Real-time statistics calculation (avg, std, min, max)

### Multi-Stream Comparison
- **Comparative view**: Compare multiple streams side-by-side
- **Normalization**: Optional 0-1 scaling for different units
- **Interactive plots**: Zoom, pan, and download with Plotly
- **Performance optimized**: WebGL rendering, data decimation, efficient algorithms

## 📦 Setup Instructions

### 1. Fork/Clone this Repository

```bash
git clone https://github.com/[your-username]/[repository-name].git
cd [repository-name]
```

### 2. Enable GitHub Pages

1. Go to repository **Settings**
2. Navigate to **Pages** (left sidebar)
3. Under **Source**, select:
   - Branch: `main` (or `master`)
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment
6. Your site will be live at: `https://[your-username].github.io/[repository-name]/`

### 3. Add Sample CSV Data (Optional)

To use sample CSV data from your GitHub repo:

1. **Create a `data/` folder in your repository**
   ```bash
   mkdir data
   ```

2. **Add your CSV files** to the `data/` folder:
   ```
   data/
   ├── stream1.csv
   ├── stream2.csv
   ├── stream3.csv
   └── stream4.csv
   ```

3. **CSV Format Required**:
   ```csv
   index,temperature,pressure,flowrate,concentration
   0,45.2,2.3,150.5,75.2
   1,46.1,2.4,151.2,75.8
   2,44.8,2.3,149.8,74.9
   ...
   ```

4. **Access URLs** will be:
   ```
   https://raw.githubusercontent.com/[your-username]/[repository-name]/main/data/stream1.csv
   https://raw.githubusercontent.com/[your-username]/[repository-name]/main/data/stream2.csv
   ```

5. **Load in the app**:
   - Click on a stream in the PFD
   - In the upload modal, use the GitHub raw URL
   - Or download and upload locally

### 4. Project Structure

```
repository/
├── index.html          # Main application (unified_chemical_plant_monitor.html)
├── README.md           # This file
├── LICENSE             # MIT License
├── data/              # Sample CSV data (optional)
│   ├── stream1.csv
│   ├── stream2.csv
│   └── ...
└── docs/              # Documentation (optional)
    ├── user-guide.md
    └── screenshots/
```

## 📖 User Guide

### Creating a PFD

1. **Add Equipment**: Drag equipment from the toolbar to the canvas
2. **Connect Streams**: 
   - Click on a connector point (gray dots on equipment)
   - Click on another connector point to create a stream
   - Name the stream in the popup dialog
3. **Arrange**: Drag equipment to reposition, use zoom controls
4. **Save**: Click **💾 Save PFD** to download as PNG (with embedded data)

### Loading Data

1. **Click on a stream line** in your PFD
2. **Upload CSV file** or paste GitHub raw URL
3. Format: `index,temperature,pressure,flowrate,concentration`
4. Click **Upload & Start Plotting**

### Multi-Stream View

1. Click **"View Multi-Stream Comparison"** button
2. Click stream lines to select/deselect for comparison
3. Choose metric: Temperature, Pressure, Flow Rate, or Concentration
4. Toggle normalization if needed
5. Use Plotly toolbar to zoom/pan/download

## 🛠️ Technologies

- **HTML5 Canvas & SVG**: For PFD rendering
- **Plotly.js**: Interactive data visualization
- **html2canvas**: PNG export with embedded metadata
- **Vanilla JavaScript**: No framework dependencies
- **CSS Grid & Flexbox**: Responsive layout

## 🔧 Customization

### Adding Custom Equipment

Edit `index.html` and add to the `elementConfig` object:

```javascript
customEquipment: { 
    width: 50, 
    height: 50, 
    label: 'CUSTOM', 
    shape: 'customEquipment' 
}
```

### Changing Theme Colors

Modify CSS variables in the `<style>` section:

```css
/* Primary color */
--primary: #4a9eff;

/* Background colors */
--bg-dark: #0a0a0a;
--bg-panel: #1a1a1a;
```

## 📝 CSV Data Format

Your CSV files must have this exact structure:

```csv
index,temperature,pressure,flowrate,concentration
0,45.2,2.3,150.5,75.2
1,46.1,2.4,151.2,75.8
2,44.8,2.3,149.8,74.9
```

**Required columns** (order must match):
- `index`: Integer row number
- `temperature`: Float (°C)
- `pressure`: Float (bar)
- `flowrate`: Float (kg/h)
- `concentration`: Float (%)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - feel free to use this project for any purpose.

## 🐛 Issues

If you encounter any issues, please open an issue on GitHub with:
- Browser version
- Steps to reproduce
- Expected vs actual behavior
- Console errors (if any)

## 🙏 Acknowledgments

- Built with Claude AI assistance
- Uses industry-standard chemical engineering symbols
- Optimized for performance with large datasets

---

**Note**: This is a client-side application - all data processing happens in your browser. No data is sent to any server.
