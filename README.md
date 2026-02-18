# Automatic Screenshot Stitcher

A standalone image stitching application that automatically aligns and stitches overlapping screenshots together into large panoramic images.

## Overview

Define a capture region using a snipping tool interface, then press Space to capture that region repeatedly as you scroll or move content beneath it. The app automatically stitches overlapping images together using computer vision.

## Features

- **Snipping Tool Interface**: Click and drag to define your capture region with a persistent red outline
- **Global Hotkey**: Press Space to capture even when interacting with other windows
- **Auto-Capture Mode**: Toggle automatic continuous capture at configurable intervals (perfect for scrolling content)
- **Sharpness Filter**: Automatically reject blurry frames to ensure high-quality stitching
- **Multi-Monitor Support**: Works seamlessly across multiple displays
- **Automatic Stitching**: Uses advanced computer vision (ORB feature detection) to automatically align and stitch captures
- **Auto Background Detection**: Automatically detects and uses the background color from your content
- **Color Picker Tool**: Pick any color from your stitched result to use as the background
- **Real-Time Preview**: See your stitched result update in real-time as you add captures
- **Overlap Detection**: Automatically finds overlapping regions and aligns them precisely
- **Quality Feedback**: Shows match quality, feature counts, and success rates
- **Alternative Draggable Window**: Optional semi-transparent draggable capture window
- **Export**: Save your stitched result as PNG or JPEG

## Use Cases

- Creating large maps from smaller screenshots
- Stitching together scrollable documents
- Building panoramas from overlapping photos
- Capturing large web pages or applications
- Any content that's too large to capture in one screenshot

## Installation

### Option 1: Download Executable (Easiest)

1. Go to [Releases](../../releases)
2. Download the latest `AutoScreenshotStitcher-v*.zip`
3. Extract the ZIP file
4. Run `AutoScreenshotStitcher.exe`

No Python installation required!

## Usage

### Quick Start

1. **Launch the app**:
   - Run `AutoScreenshotStitcher.exe`

2. **Define capture region**:
   - Click "Select Area to Capture"
   - A fullscreen overlay will appear (works across all monitors)
   - Click and drag to define a red rectangle over your content
   - Release to set the region

3. **Capture the region**:
   - A persistent red outline shows your capture region
   - **Press Space to capture** (works even when you're interacting with other windows!)
   - The outline temporarily hides during capture to avoid being in the screenshot

4. **Use Auto-Capture Mode** (optional but recommended for scrolling):
   - Press **Space once** to START auto-capture mode
   - The app will continuously capture at 150ms intervals (~7 times per second)
   - Scroll your content smoothly under the capture region
   - Blurry frames are automatically rejected
   - Press **Space again** to STOP auto-capture
   - Perfect for quickly capturing scrolling content without manual timing!

5. **Take more captures manually** (if not using auto-capture):
   - Click in the window/content you want to capture
   - Scroll or move content under the red outline
   - Press **Space** again to capture the same region
   - Ensure 20-40% overlap with previous captures
   - The app automatically stitches overlapping images

6. **Redefine region** (optional):
   - Click "Select Area to Capture" again to select a new region
   - Or keep using the same region for consistent captures

7. **Save your result**:
   - Click "Save Result" (or press **Ctrl+S**)
   - Choose where to save your stitched image

### Alternative: Draggable Window Method

If you prefer a movable capture window:
1. Click "Alternative: Draggable Window"
2. A semi-transparent red window will appear
3. Drag it over the area you want to capture
4. Resize if needed
5. Press **Space** to capture
6. Move and repeat

### Background Color

The app automatically detects the background color from the corners of your first capture. This ensures empty areas match your content.

**To manually change the background color**:
1. Click "🎨 Pick Color from Preview"
2. Click on any part of your stitched image preview
3. That color will be used as the new background

**To reset to auto-detection**:
- Click the "Auto-Detect" button

### Keyboard Shortcuts

- **Space**: Capture the current region (global hotkey - works even when you're in another window!)
- **Ctrl+S**: Save stitched result
- **Ctrl+R**: Reset and start over
- **Escape**: Cancel selection mode or close windows

**Note**: Space key is suppressed from other applications while the capture region is active, so pressing Space won't scroll windows or trigger game actions.

### Tips for Best Results

1. **Use Auto-Capture Mode for Scrolling**
   - Press Space once to start auto-capture
   - Scroll smoothly at a steady pace
   - Blurry frames are automatically rejected
   - Press Space again to stop when done
   - Much faster and easier than manual capture!

2. **Adjust Sharpness Filter** (in Settings)
   - Default (100): Good for most scenarios
   - Lenient (50-80): For lower quality content
   - Strict (150-200): For high-quality captures only
   - Disabled (0): Accept all frames including blurry ones

3. **Overlap is Key**
   - Make sure each new capture overlaps with at least one previous capture by 20-40%
   - More overlap = better alignment

4. **Keep It Steady**
   - Try to keep the capture window the same size
   - Avoid rapid changes in scale

5. **Distinct Features Help**
   - Areas with text, edges, and patterns stitch better
   - Blank or very uniform areas may fail to match

6. **Check the Stats**
   - Watch the feature count and quality percentage
   - If a stitch fails, try again with more overlap

7. **Work Systematically**
   - Plan your capture pattern (like reading a book: left-to-right, top-to-bottom)
   - This helps ensure good overlap

## How It Works

1. **Region Selection**: Click and drag to define a capture region using the snipping tool interface
2. **Persistent Outline**: A red outline stays visible to show exactly what will be captured
3. **Global Capture**: Press Space anytime (even while using other apps) to capture
4. **Auto-Capture Mode**: Toggle continuous capture at configurable intervals (default 150ms)
5. **Sharpness Filter**: Automatically reject blurry frames using Laplacian variance detection
6. **Auto-Hide**: The outline temporarily hides during capture to avoid being in the screenshot
7. **Screen Capture**: Takes a screenshot of the defined region
8. **Feature Detection**: Finds distinctive points in the image using ORB (Oriented FAST and Rotated BRIEF)
9. **Feature Matching**: Matches features between the new capture and existing stitched image
10. **Transform Calculation**: Calculates the pure translation (X/Y offset) needed to align images
11. **First-Write-Wins Blending**: Places new content where there are gaps, preserves existing content
12. **Background Color**: Empty areas are filled with the auto-detected or user-selected background color

## Technical Details

### Feature Detection
- **Algorithm**: ORB (faster) or SIFT (more accurate)
- **Features per image**: 2000 (configurable)
- **Match threshold**: 0.75 (Lowe's ratio test, configurable)

### Sharpness Filter
- **Method**: Laplacian variance
- **Default threshold**: 100.0
- **Range**: 0 (disabled) to 1000+ (very strict)
- **Effect**: Automatically rejects blurry frames

### Auto-Capture Mode
- **Default interval**: 150ms (~7 captures/second)
- **Range**: 50ms to 1000ms
- **Toggle**: Press Space to start/stop
- **Works with**: Sharpness filter (blurry frames auto-rejected)

### Stitching Requirements
- **Minimum matches**: 30 feature matches required
- **Minimum inlier ratio**: 70% of matches must be geometrically consistent
- **RANSAC threshold**: 2.0 pixels

### Performance
- **Capture**: ~50ms (includes window hide/show delay)
- **Stitching**: Typically 0.5-2 seconds per frame
- **Memory**: Scales with final image size

## Troubleshooting

### "Stitch failed - Not enough overlap detected"
- **Cause**: The new capture doesn't overlap enough with previous captures
- **Solution**: Move the capture window back and try again with more overlap

### "Stitch failed - Low match quality"
- **Cause**: The overlapping region lacks distinctive features (too uniform/blank)
- **Solution**: Try to include more texture or detail in the overlap region

### Capture window isn't visible
- Make sure it's not hidden behind other windows
- Click "Show Capture Window" again to bring it to front
- Check if it's on another monitor

### Stitched image looks misaligned
- This can happen if captures are taken too far apart
- Reset (Ctrl+R) and start over with smaller steps and more overlap

### Frames are being rejected as blurry
- **Cause**: Sharpness filter is enabled and detecting motion blur or out-of-focus content
- **Solution**: 
  - Scroll more slowly
  - Adjust sharpness threshold in Settings (lower = more lenient)
  - Set to 0 to disable the filter

### Configuration

All settings can be adjusted in the Settings dialog or by editing `stitcher_config.json`. See [CONFIG.md](CONFIG.md) for detailed configuration options including:
- Sharpness filter tuning
- Auto-capture interval adjustment
- Feature detection parameters
- Stitching quality thresholds


## Credits

Developed by Lloyd McInnes
