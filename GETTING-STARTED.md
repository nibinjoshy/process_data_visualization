# Getting Started Guide

Welcome to the Chemical Plant Monitor! This guide will help you get started quickly.

## 🎯 Quick Start (3 minutes)

### 1. Create Your First PFD

1. **Open the app** in your browser
2. **Drag equipment** from the toolbar onto the canvas
   - Example: Drag a **Feed** tank, **Reactor**, **Separator**, and **Product** tank
3. **Connect them**:
   - Click a gray connector point on the Feed tank
   - Click a connector point on the Reactor
   - Name the stream "Feed Stream"
   - Repeat for other connections
4. **Arrange**: Drag equipment to organize your diagram

### 2. Add Data to a Stream

1. **Click on a stream line** (the blue connection)
2. In the popup modal, click **"Choose File"**
3. Select a CSV file with this format:
   ```csv
   index,temperature,pressure,flowrate,concentration
   0,45.2,2.3,150.5,75.2
   1,46.1,2.4,151.2,75.8
   ```
4. Click **"Upload & Start Plotting"**
5. Watch your data plot in real-time! ✨

### 3. Compare Multiple Streams

1. Click **"View Multi-Stream Comparison"** button (top right)
2. Click on stream lines to select them (they turn green)
3. Choose a metric from dropdown: Temperature, Pressure, Flow Rate, or Concentration
4. Compare trends across streams
5. Use Plotly controls to zoom/pan

### 4. Save Your Work

1. Click **💾 Save PFD** button
2. Downloads a PNG file containing:
   - ✅ Visual diagram
   - ✅ All data for reloading
3. Later: Click **📁 Load PFD** and select the PNG to resume work

---

## 📊 Using Sample Data

### From GitHub Repository

If you've added CSV files to your GitHub repo's `data/` folder:

1. **Get the raw URL**:
   ```
   https://raw.githubusercontent.com/YOUR-USERNAME/REPO-NAME/main/data/stream1.csv
   ```

2. **Option A - Direct paste** (requires fetch API support):
   - Click on a stream
   - Paste the URL in the file input (browser dependent)

3. **Option B - Download then upload**:
   - Visit the raw URL in browser
   - Right-click → Save As → Download CSV
   - Upload the downloaded file to the app

### Local CSV Files

You can use any CSV file that matches the required format:

**Required columns**:
```csv
index,temperature,pressure,flowrate,concentration
```

**Example row**:
```csv
0,45.2,2.3,150.5,75.2
```

---

## 🎨 Equipment Library

| Equipment | Symbol | Use Case |
|-----------|--------|----------|
| **Feed** | Green tank | Process input streams |
| **Product** | Orange tank | Process output streams |
| **Reactor** | Circle | Chemical reactions |
| **Separator** | Half-circle | Phase separation |
| **Tank** | Rectangle | Storage |
| **Heater** | Square | Heat addition |
| **Cooler** | Square | Heat removal |
| **Heat Ex** | Circle | Heat exchange |
| **Pump** | Arrow | Liquid transport |
| **Valve** | Diamond | Flow control |
| **Mixer** | Triangle | Stream mixing |

---

## 🖱️ Keyboard Shortcuts & Controls

### PFD Builder
- **Drag equipment**: Click and drag from toolbar
- **Pan canvas**: Click and drag on empty space
- **Zoom**: Mouse wheel or zoom buttons
- **Delete element**: Click "Delete" button, then click element
- **Delete stream**: Click "Delete" button, then click stream line
- **Select element**: Click on equipment

### Multi-Stream View
- **Select stream**: Click stream line (toggles on/off)
- **Zoom plot**: Mouse wheel on chart
- **Pan plot**: Click and drag on chart
- **Reset view**: Home button in Plotly toolbar

---

## 💡 Tips & Best Practices

### Organizing Your PFD
1. ✅ **Left to right flow**: Place feed on left, product on right
2. ✅ **Label clearly**: Double-click labels to edit equipment names
3. ✅ **Name streams descriptively**: "Hot Feed", "Reactor Outlet", etc.
4. ✅ **Use colors**: Green for feed, orange for products (automatic)

### Data Management
1. ✅ **Consistent time steps**: Ensure your CSV has regular intervals
2. ✅ **Check units**: Temperature (°C), Pressure (bar), Flow (kg/h), Concentration (%)
3. ✅ **Reasonable ranges**: App displays 20-100°C, 1-10 bar, 100-500 kg/h, 0-100%
4. ✅ **Data quality**: Remove NaN/null values before upload

### Performance
1. ✅ **Large datasets**: App handles 10,000+ points efficiently
2. ✅ **Multiple streams**: Compare up to 10 streams simultaneously
3. ✅ **Plotting speed**: 100ms per point (configurable in code)
4. ✅ **Pause plotting**: Use pause button if needed

---

## 🔧 Common Tasks

### Editing a Stream Name
1. Delete the stream
2. Reconnect the equipment
3. Enter a new name

### Moving Multiple Equipment
1. Move equipment one at a time
2. Connected streams update automatically
3. Stream labels follow the connections

### Exporting Data
1. **PFD Image**: Click 💾 Save PFD → PNG with embedded data
2. **Plot Image**: In multi-stream view, click camera icon in Plotly toolbar
3. **Statistics**: Currently view-only (export feature coming soon)

### Resetting Everything
1. Click **"Clear"** button
2. Confirms before clearing all equipment and streams
3. Note: This doesn't clear uploaded CSV data

---

## ❓ FAQ

**Q: Can I use data with different column names?**  
A: No, column names must exactly match: `index,temperature,pressure,flowrate,concentration`

**Q: Can I add more equipment types?**  
A: Yes! Edit the `index.html` file and add to the `elementConfig` object.

**Q: Does data persist between sessions?**  
A: No, it's client-side only. Save your PFD to preserve everything.

**Q: Can I use this offline?**  
A: Yes! Download the `index.html` file and open it locally in a browser.

**Q: What browsers are supported?**  
A: Chrome, Firefox, Edge, Safari (latest versions). Best performance on Chrome.

**Q: Can I change the color scheme?**  
A: Yes! Edit CSS variables in the `<style>` section of `index.html`.

**Q: Is my data secure?**  
A: Yes! Everything runs in your browser. No data is sent to any server.

**Q: Can I automate CSV uploads?**  
A: Currently manual only. API integration would require custom code modifications.

---

## 🐛 Troubleshooting

### Problem: CSV upload fails
**Solution**: 
- Check CSV format exactly matches required columns
- Ensure no empty rows or malformed data
- Verify file encoding is UTF-8

### Problem: Stream won't connect
**Solution**:
- Can't connect equipment to itself
- Check that you're clicking connector points (gray dots)
- Each connection requires two clicks

### Problem: Data plots but looks wrong
**Solution**:
- Verify data ranges are reasonable
- Check for duplicate index values
- Ensure no missing values in CSV

### Problem: Page is slow
**Solution**:
- Reduce CSV data size (decimate to fewer points)
- Close other browser tabs
- Use Chrome for best WebGL performance

---

## 📖 Learning Path

**Beginner** (10 minutes):
1. Create simple PFD with 3 equipment pieces
2. Upload one CSV file
3. View basic plotting

**Intermediate** (30 minutes):
1. Create complex PFD with 8+ equipment
2. Upload data to multiple streams
3. Use multi-stream comparison
4. Save and reload PFD

**Advanced** (1 hour):
1. Customize equipment in code
2. Add custom CSS styling
3. Create template PFDs for reuse
4. Optimize for large datasets

---

## 🎓 Video Tutorials (Coming Soon)

- [ ] Basic PFD creation
- [ ] Uploading CSV data
- [ ] Multi-stream analysis
- [ ] Saving and loading PFDs
- [ ] Advanced customization

---

## 🤝 Need Help?

- 📝 Check the [README.md](README.md) for detailed documentation
- 🚀 See [DEPLOYMENT.md](DEPLOYMENT.md) for hosting instructions
- 🐛 Report issues on GitHub
- 💬 Ask questions in Discussions (if enabled)

---

**Ready to start?** Open the app and create your first PFD! 🚀
