# Portfolio Project Requirements

## 1. Project Overview
A personal portfolio website for Nhlanhla Veli Makofane, a Computer Engineer specializing in Hardware & Software Architecture, and Tech Innovation. The web application serves to showcase their professional background, engineering projects, technical skills, and provide a direct contact interface for potential clients and employers.

## 2. Core Functional Requirements
- **Responsive Design**: The application must be fully mobile-friendly, seamlessly scaling from small smartphone displays to large desktop screens without horizontal overflow or overlapping elements.
- **Theme Toggling**: Users must be able to seamlessly switch between Light Mode and Dark Mode via a button in the navigation bar. The application UI, text, and interactive elements must adapt their color schemes accordingly.
- **Navigation**:
  - A sticky top navigation bar that remains easily accessible as the user scrolls.
  - A mobile-friendly dropdown/slide-in menu triggered by an animated hamburger icon for smaller screens.
  - Smooth anchor scrolling behavior to internal sections (Home, About, Projects, Skills, Contact).
- **Interactive Project Showcase**:
  - A visual grid listing featured engineering projects (e.g., Hospital Smart System, Home Security System, etc.).
  - Interactive project cards that, when clicked, open a comprehensive Modal/Dialog layer, temporarily disabling background scrolling.
  - The modal must segment project details into understandable sections: Overview, Problem Statement, System Architecture, Technologies Used, Key Features, and Future Improvements.
- **Connect & Call-To-Action**:
  - High-visibility shortcuts to download the most recent CV.
  - Readily available channels for direct contact (Email, Phone number, Location).
  - A dedicated "Book a Session" card integrating a direct WhatsApp message functionality.

## 3. Technology Stack & Dependencies
- **Frontend Framework**: React (v18+)
- **Build Tool ecosystem**: Vite
- **Styling Architecture**: Tailwind CSS
- **Animation Library**: Framer Motion (critical for scroll-trigged appearance, animated dialogs, and dynamic styling rules)
- **Routing**: Single-page smooth scroll anchor routing natively handled via modern HTML/CSS functionality.

## 4. Design & Aesthetic Constraints
- **Micro-interactions**: Incorporate subtle scale, shadow, and color transitions on hover (using Tailwind combinations like `hover:scale-105` and `group-hover`).
- **Glassmorphism**: Utilize background blur/backdrop filters (`backdrop-blur-xl`, `bg-white/5`) coupled with semi-transparent borders for high-end digital styling.
- **Typography & Hierarchies**: Implement heavy, uppercase display fonts for section headers and clean, light sans-serif fonts for descriptions and body texts. Let gradients and drop shadows add emphasis to main headers.
- **Tap Targets Componentry**: For mobile, navigation links and buttons must be sufficiently large and spaced appropriately, preventing accidental miss-clicks.

## 5. Content Architecture (Sections)
1. **Hero Component**: Viewport-height landing display highlighting identity, engineering designation, and core competencies with entry-delayed animations.
2. **About Section**: Professional narrative addressing early achievements (e.g., Science Fair implementations) and their overarching goals targeting South African tech progression.
3. **Projects Framework**: A repository of advanced hardware-to-software integrations mapped individually.
4. **Skills Matrix**: A categorical dashboard of proficiencies containing software (Python, C++, HTML/CSS, SQL), embedded platforms (Arduino IDE, ESP 32), Simulation (Multisim, MATLAB), Networking (Cisco), and Cloud (Azure).
5. **Contact Grid**: Display panels highlighting operational availability alongside interactive contact elements.

## 6. Setup, Execution & Maintenance (How to Run/Update)
### Starting the Development Server
To run the software locally and view the web application in your browser:
1. Open your terminal and navigate to the project directory.
2. Run `npm install` to ensure all necessary dependencies (React, Vite, Tailwind CSS, Framer Motion) are installed.
3. Run `npm run dev` to start the development server.
4. Your terminal will display a local address (usually `http://localhost:5173/`). Ctrl+Click it or copy-paste it into your web browser to view the site.

### Updating the Website
The website is modularized into React components, making it fast and easy to update:
- **Text & General Content**: Open the corresponding `.jsx` file inside the `src/components/` folder (e.g., `About.jsx` for the About section, `Hero.jsx` for the main title) and locate the text you wish to replace.
- **Adding or Editing Projects**: To update the portfolio showcase, open `src/components/Projects.jsx`. Locate the `projectsData` array near the top of the file. You can edit existing project text or add a new block (with `title`, `image`, `overview`, etc.) and the application will completely automatically build a new card and modal for it.
- **Styling**: Modifications to colors, spacing, and sizing can be made directly in the markup by altering the Tailwind CSS utility classes inside the `className` attributes. 
- **Live Preview**: As long as `npm run dev` is running in your terminal, any file you save will trigger a Hot-Reload, meaning the browser will instantly refresh to display your edits.

### Building for Production
When updates are finalized and you are ready to deploy the site to a live hosting service (like custom servers, Hostinger, Netlify, or Vercel):
1. Stop the local dev server (using `Ctrl + C` in the terminal).
2. Run `npm run build`.
3. Vite will bundle the application into an optimized, minified sequence of static files placed in an automatically generated `dist` folder.
4. Upload all contents of the `dist` folder to your chosen hosting provider.
