# 3D Web Application - Coca-Cola Product Showcase

A web-based interactive 3D product viewer built for a Mobile Web 3D Applications module. The app displays X3D models of Coca-Cola, Sprite, and Fanta with camera controls, texture/lighting toggles, and animations, alongside a dynamic image gallery and video content.

## Live Demo

🔗 **[View the 3D models demo on GitHub Pages](https://jeroomeehh.github.io/3D-Web-Application-using-X3D-X3DOM/Demo/)**

The demo (see the [`Demo/`](Demo/) folder) is a standalone, static showcase of the X3D/X3DOM product models — Coca-Cola, Sprite, and Fanta — with interactive camera controls, letting you explore the 3D rendering without needing the full PHP/SQLite backend running.

## What I Built

- Designed and implemented a custom **PHP MVC architecture** from scratch (Controller → Model → View), routing requests through a single `index.php` front controller.
- Built a **SQLite database layer** (via PDO) to store and serve product and page content dynamically, rather than hardcoding text into the HTML.
- Integrated **X3DOM** to render interactive 3D models (created in 3ds Max, exported via VRML97/X3D) directly in the browser, with custom JavaScript controls for camera angles, wireframe/texture/lighting modes, and play/loop/stop animations.
- Built an **AJAX-driven front end** with jQuery to fetch JSON data from the PHP backend and populate page content without reloading.
- Implemented a single-page-style navigation experience (home / about / models) with Bootstrap for responsive layout and FancyBox for an image lightbox gallery.

## Skills Demonstrated

- **Backend development**: PHP (OOP, custom MVC pattern), PDO/SQLite database design and querying
- **Frontend development**: HTML5, CSS3, Bootstrap, JavaScript, jQuery
- **3D web technologies**: X3D/X3DOM for in-browser 3D model rendering and interaction
- **3D content creation**: 3ds Max modeling, rendering (Arnold), and VRML97/X3D export pipeline
- **API design**: Lightweight internal JSON API endpoints for content retrieval
- **UI/UX**: Responsive design, dynamic content loading, interactive controls

## Tech Stack

`PHP` · `SQLite` · `JavaScript` · `jQuery` · `X3DOM` · `Bootstrap` · `FancyBox` · `3ds Max`
