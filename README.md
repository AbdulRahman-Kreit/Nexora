# Nexora — Sales Data Business Analyzer

> **Project Status & Disclaimer:** I architected and developed the entire frontend for this Computer Science graduation project independently. The original backend hosting period has concluded, so live API endpoints are currently offline—please watch the **[Video Walkthrough](http://www.youtube.com/watch?v=MGukNSUWNY0)** to see the full application, interactive charts, and workflows in action.

## Overview

**Nexora** is a Sales Data Business Analyzer built as my Computer Science graduation project. Designed to help businesses transform raw sales records into clear insights, Nexora provides interactive analytics dashboards, visual trend charts, KPI tracking, and structured reporting across overview, customer, return, product, time, and employee metrics.

As the **sole frontend developer**, I engineered the entire client-side architecture, responsive UI system, data visualization views, theme switching, and interactive filters from scratch.

## Key Features

- **Multi-View Analytics:** Dedicated views for Overview, Customer Analysis, Returns Analysis, Products Analysis, Time Analysis, Employee Analysis, Support/FAQ, and Reports.
- **Interactive Filtering & Timeframes:** Filter data by timeframe (Month, Quarter, Year, 2 Years, 5 Years, Custom, or day ranges), category, region, and search queries (such as searching employees).
- **Data Visualizations & Reports:** Dynamic charts, KPI cards, and summarized report generation with copy and export options.
- **Theme & Responsive Design:** Light/dark theme toggle and responsive layout built for desktop and mobile screens.

## Application Modules & Pages

- **Overview:** High-level executive dashboard displaying core revenue KPIs, sales summaries, and top-level performance trends.
- **Customer Analysis:** Tracks customer segmentation, purchasing behavior, retention patterns, and top-spending accounts.
- **Products Analysis:** Breaks down individual product performance, best-selling items, category revenue, and inventory movement.
- **Returns Analysis:** Monitors product return rates, common return reasons, and their financial impact on net sales.
- **Time Analysis:** Visualizes seasonal trends, peak sales periods, and historical performance across customizable date ranges.
- **Employee Analysis:** Evaluates sales representative performance, individual revenue targets, and searchable staff metrics.
- **Reports:** Generates structured, exportable business summaries with quick copy and download options for stakeholders.
- **Support / FAQ:** Built-in help center guiding users through platform workflows, metrics definitions, and troubleshooting.

## Frontend Tech Stack

- **Framework:** Next.js
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Data Visualization:** Chart.js
- **Animations:** Framer Motion
- **Icons:** Font Awesome

## Local Setup

To inspect or run the frontend locally:

```bash
# Clone the repository
git clone [https://github.com/AbdulRahman-Kreit/Nexora.git](https://github.com/AbdulRahman-Kreit/Nexora.git)

# Navigate to the project directory
cd Nexora

# Install dependencies
npm install

# Start the development server
npm run dev