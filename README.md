# GEOTTAGER
---
This "zero config" geotagger, is a webgis that reads the GPS lon/lat info from a photo and display it on a map. If coordinates are missing the user can add the right place by clicking on the map. The dashboard lets the admin to manage users (viewer, editor, admin), import and export rthe SQLite database, load extenzal services (such as OGC WMS...).
---
# Open-Source WebGIS Dashboard & Spatial Data Management System

An interactive, lightweight, zero-configuration WebGIS application designed for geographic data acquisition, spatial editing, topology control, multi-format GIS database export/import, and role-based user management.

Developed as a modular open-source solution, this dashboard runs seamlessly on Windows Server (Microsoft IIS via PHP/FastCGI), Apache, Nginx, or local PHP environments with zero database setup required.

## Key Features

- Multi-Geometry Acquisition & Interactive Map Drawing (Point, LineString, Polygon)
- Graphic Customization & Styling (SVG marker shapes, size, stroke/fill colors, width, line styles, opacity)
- Topology Control & Vertex Snapping (No-Overlap, Adjacency verification, Magnetic snapping, Global audit)
- EXIF GPS Geolocation & Manual Map Selection
- Web GIS Services & QGIS XML Connections Import/Export (WMS, WFS, XYZ, ArcGIS REST)
- Multi-Format Spatial Database Export & Import (SQLite, OGC GeoPackage, ESRI Shapefile, GeoJSON, CSV)
- User Authentication, Self-Registration & Role-Based Access Control (Admin, Survey Operator, Guest Viewer)

## Quick Start & Installation

1. Extract the  folder into your web server document root.
2. Ensure write permissions on  and  directories.
3. Navigate to  in your browser.

## Default Credentials

- Admin: admin / admin123
- Survey Operator: operatore / editor123
- Guest Viewer: ospite / viewer123

## License

Licensed under the MIT License.

## Citation & Acknowledgment

Developed with co-creation assistance from Gemini Notebook (Google).
