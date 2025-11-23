ALX Project – 0x03 Setup (Next.js + Tailwind CSS)

This project is part of the ALX Frontend Specialization.
It introduces the setup and configuration of a Next.js application, including Tailwind CSS, Google Fonts, routing, reusable components, and custom error pages.

🚀 Project Overview

The goal of this project is to build a foundational Next.js app with:

✔ TailwindCSS styling
✔ Google Fonts integration
✔ Imperative routing with useRouter
✔ Reusable Button component
✔ Global Layout (Header + Footer)
✔ Organized interfaces directory
✔ Custom 404 error page

This structure will serve as the base for upcoming mini-apps inside this project.

🛠 Tech Stack

Next.js 13+

React

Tailwind CSS

TypeScript

React Icons

📂 Project Structure
alx-project-0x03/
│
├── components/
│   ├── common/
│   │   └── Button.tsx
│   └── layouts/
│       └── Layout.tsx
│
├── interface/
│   └── index.ts
│
├── pages/
│   ├── index.tsx
│   ├── 404.tsx
│   ├── _app.tsx
│   └── api/
│
├── public/
│
├── styles/
│   └── globals.css
│
├── package.json
└── README.md

📌 Features Implemented
1️⃣ Project Setup with Tailwind CSS

The project was initialized using:

npx create-next-app@latest


Tailwind CSS is configured out of the box, and global styles are located in:

styles/globals.css

2️⃣ Google Fonts Integration (Montserrat)

globals.css includes:

@import url('https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap');

@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  font-family: "Montserrat", sans-serif;
  font-optical-sizing: auto;
}

3️⃣ Landing Page With Imperative Routing

Uses useRouter to navigate to other pages:

const routeToNextPage = ({ pageRoute }: PageRouteProps) => {
  router.push(pageRoute, undefined, { shallow: false });
};


Each button triggers navigation:

<Button 
  action={() => routeToNextPage({ pageRoute: '/generate-text-ai' })}
  buttonLabel="Generate Text"
  buttonBackgroundColor="blue"
/>

4️⃣ Reusable Button Component

Stored in:

components/common/Button.tsx


Accepts props:

action

buttonLabel

buttonBackgroundColor

5️⃣ Global Layout Wrapper

Layout component wraps the app via _app.tsx:

components/layouts/Layout.tsx

6️⃣ Centralized TypeScript Interfaces

All interfaces are moved to:

interface/index.ts


Examples:

export interface PageRouteProps {
  pageRoute: string;
}

export interface ButtonProps {
  action: () => void;
  buttonLabel: string;
  buttonBackgroundColor: string;
}

export interface LayoutProps {
  children: React.ReactNode;
}

7️⃣ Custom 404 Page

Created at:

pages/404.tsx


Beautiful UI using Tailwind + react-icons.

▶️ How to Run the Project
Install dependencies
npm install

Start the dev server
npm run dev


Visit:

http://localhost:3000

📬 Author

Nkeiru Lois
ALX Software Engineering Program

