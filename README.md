# Puiseux-Newton-Riemann Visualizations

## Overview
Publication-quality figures for the mathematical report:
*"From Puiseux Series to Newton Polygons and Riemann Surfaces:
A Unified Framework for Reducibility of ODEs near x=0"*

Generated: 2025-11-13

## Color Palette

### Natural Vintage (Warm)
- Light Blue: #acd2d6
- Sage Green: #91a5a1
- Cream: #fff8db
- Gold: #e6b451
- Dark Green: #5e6e54

### Contrast Palette (Cool)
- Dark Teal: #1F3A3D
- Navy: #2C3E50
- Medium Blue: #4B8DA3
- Light Cyan: #A8DADC
- Pale White: #F1FAEE

## Figure Inventory

### Section 1: Introduction
- **fig1a_solvability_map**: (α,β) plane heatmap showing Puiseux step p = gcd_Q{2-α, 1-β}
- **fig1b_powerline_bundle**: Three affine lines demonstrating exponent alignment

### Section 3: Newton Polygon
- **figNP1_newton_polygon_general**: General construction with three points and lower hull
- **figNP2_newton_polygon_mother**: Specific example for 9x^(4/3)y'' + 6x^(1/3)y' + y = 0

### Section 4: Riemann Surfaces
- **fig_riemann_lift**: Conceptual lifting from multi-valued to single-valued functions
- **fig_threeleaf_structure**: 3D three-sheeted Riemann surface for x^(1/3)
- **fig_monodromy_path**: Monodromy visualization showing 1, 2, 3 loops

## File Formats
All figures provided in both:
- PDF (vector graphics, recommended for LaTeX)
- PNG (raster graphics, 300 DPI)

## Usage in LaTeX
```latex
\includegraphics[width=0.8\textwidth]{Visualization/section1/fig1a_solvability_map.pdf}
```

## Technical Details
- Resolution: 300 DPI
- Font: Times New Roman (serif)
- Grid: Enabled with 30% alpha
- Aspect ratios: Optimized for A4 paper

## Contact
For questions or modifications, refer to the generating script:
`Puiseux-Newton-Riemann Visualizations.py`
