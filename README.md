# Campus Hub — Academic Project Poster & Interactive Viewer

An international exhibition-grade academic poster (**36 in × 48 in**, **3:4 portrait**, **300 DPI vector**) and responsive GitHub Pages viewer for **Campus Hub**, developed for **Integrated Design Project I (CSE 324 / CSE 308)** at **Green University of Bangladesh** (Fall 2026, Section 242 D4, Group 05).

## Team & Supervision

| Role | Name | ID |
| :--- | :--- | :--- |
| Student | Md. Shahria Khandaker Sohan | `242002135` |
| Student | Rubaia Akter Mim | `242002112` |
| Student | Khairul Islam | `242002118` |
| Course Teacher | Umme Habiba | — |

## Project Summary

**Campus Hub** is a proposed role-based web platform prototype designed to unify university notices, campus events, clubs, lost-and-found posts, study resources, jobs and internships, student portfolios, project showcases, moderated community discussions, and trackable non-financial digital service requests in one responsive environment without replacing official institutional SIS or LMS records.

All poster content is derived strictly from the uploaded project documents:
- `Campus_Hub_Project_Proposal. Group5 (1).pdf` (Overview, Problem Domain, Objectives, Literature Review, Proposed Architecture, Development Phases, Testing, Feasibility, Social Impact, Conclusion, IEEE References)
- `LabReport1_Group5 (1) (1).pdf` (SRS — 13 Functional Modules, User Classes, External Interfaces, Non-Functional Requirements)
- `Table_Create-Group5-.pdf` (SDLC Model Comparison Matrices — Spiral selected with `36` points on Campus Hub criteria)
- `Group 5 242(D4) lab report pdf.pdf` (Data Flow Diagrams — Level 0, Level 1, and Level 2)
- `Group5242(D4)labreportpdf.pdf` (UML Sequence Diagrams for core features)

> **Transparency Note:** Artifacts not present in the uploaded documents (final rendered UI/UX screenshots, UML Use Case Diagram, UML Communication Diagram, and UML Class Diagram) are represented as clearly labeled **placeholders** rather than fabricated diagrams or metrics.

## Repository Structure

```text
.
├── index.html             # Responsive poster viewer (Zoom, Fit, Fullscreen, PDF modal & downloads)
├── styles.css             # Responsive dark exhibition studio UI + 36x48in print rules
├── poster.svg             # Master 36in x 48in (viewBox 0 0 3600 4800) vector poster
├── poster.pdf             # Print-ready 36in x 48in (2592 x 3456 pt) vector PDF export
├── poster-preview.png     # High-resolution 3600 x 4800 (3:4) raster preview
├── assets/
│   └── campus-hub-mark.svg
├── .nojekyll               # Enables clean static serving on GitHub Pages
└── README.md
```

## Website Features

- **Sharp Vector Rendering:** Renders `poster.svg` at any zoom level (`20%` to `400%`) without pixelation.
- **Interactive Navigation:** Zoom In (`+`), Zoom Out (`-`), Fit to Screen (`0`), zoom presets, `Ctrl + Wheel` zoom, and click-and-drag panning.
- **Full-Screen Exhibition Mode:** Dedicated full-screen poster preview.
- **PDF Viewing & Exports:** Built-in PDF modal preview (`poster.pdf`) plus direct download links for `poster.pdf`, `poster.svg`, and `poster-preview.png`.
- **Responsive Design:** Adapts across desktop, tablet, and mobile viewports.

## Local Preview

Open `index.html` directly in any modern browser, or serve locally via any static HTTP server (e.g., `npx serve .` or VS Code Live Server) for full modal PDF/asset behavior across all browsers.

## GitHub Pages Deployment

1. Initialize or verify your Git repository and ensure `index.html`, `styles.css`, `poster.svg`, `poster.pdf`, `poster-preview.png`, `assets/`, `.nojekyll`, and `README.md` are committed.
2. Push to your GitHub repository (e.g., `main` branch).
3. In **Repository Settings → Pages**, set **Source** to **Deploy from a branch** and select `main` / `root`.
4. Your interactive poster studio will be live at `https://<username>.github.io/<repo-name>/`.
