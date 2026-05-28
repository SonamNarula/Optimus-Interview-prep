# TRACKIFY — ALL INTERVIEW QUESTIONS
### Every possible question they can ask about this project
 
---
 
# BASIC LEVEL — They'll definitely ask these
 
---
 
**Q: What is Trackify? Explain it simply.**
 
A: Trackify is a student productivity dashboard. Students can log their daily study hours, tasks, and DSA progress — and Trackify shows all of it as visual charts so they can track patterns, identify weak areas, and stay consistent.
 
---
 
**Q: Why did you build Trackify? What problem does it solve?**
 
A: Students — especially those preparing for placements — study a lot but have no clear picture of whether they're actually progressing. They don't know which topics they're ignoring, whether their consistency is improving, or where their time is really going. Trackify solves that by making progress visible.
 
---
 
**Q: What tech stack did you use and why?**
 
A: React with TypeScript for the frontend — React because it's component-based and easy to manage UI state, TypeScript because it catches type errors at compile time which saved me from several bugs. Vite as the build tool because it's much faster than Create React App. Chart.js for visualizations because it covers all standard chart types out of the box. Tailwind CSS for styling because utility classes make responsive design fast.
 
---
 
**Q: What charts did you build? Explain each one.**
 
A: Three main charts:
 
- **Line chart** — study hours over time. Shows weekly trend. You can immediately see if someone is studying more or less over time.
- **Bar chart** — task completion rate per week. Shows how many tasks were completed vs. total tasks set. Easy to compare weeks.
- **Doughnut chart** — DSA topic distribution. Shows what percentage of time went to arrays, trees, graphs etc. Helps identify neglected topics.
Rule I followed: line for trends, bar for comparisons, pie/doughnut for proportions.
 
---
 
**Q: Where does the data come from in Trackify?**
 
A: Currently the data comes from a local JSON file — it's either pre-seeded sample data or manually entered. There's no backend or database right now, so data doesn't persist across sessions. That's a known limitation I'd fix by adding a Node.js backend with PostgreSQL.
 
---
 
**Q: Is Trackify deployed? Where?**
 
A: Yes, it's live at trackify.wasmer.app. I deployed it on Wasmer — I was experimenting with their platform. If I were deploying it today I'd use Vercel, which I used for CodeFusion, because it's better suited for React apps — automatic deployments, global CDN, zero config.
 
---
 
# TECHNICAL LEVEL — They'll dig here
 
---
 
**Q: What is Vite? Why did you use it instead of Create React App?**
 
A: Vite is a build tool. The key difference: CRA uses Webpack which bundles everything upfront — cold start can take 15–30 seconds on medium projects. Vite uses native ES modules in the browser during development, so it only loads what's needed — cold start is around 300ms regardless of project size. Hot Module Replacement (when you save a file and it updates instantly) is also much faster in Vite. For development speed, Vite is significantly better.
 
---
 
**Q: What is TypeScript? Why use it over JavaScript?**
 
A: TypeScript adds static types to JavaScript. You define what type a variable should be — string, number, object — and TypeScript tells you at compile time if something is wrong, before the code even runs.
 
Real example from Trackify: my JSON data had `hoursStudied` as a string because JSON.parse doesn't auto-convert types. My calculation was doing `"4" + 2 = "42"` instead of `4 + 2 = 6`. TypeScript flagged `string + number` immediately. In plain JavaScript, that would've been a silent bug showing wrong data on the chart.
 
---
 
**Q: What is useMemo? Why did you use it in Trackify?**
 
A: `useMemo` caches the result of a calculation and only recalculates it when specific values change.
 
In Trackify, I process the raw records into weekly averages — filtering by date, grouping by week, calculating averages. Without `useMemo`, this runs on every single render, even when the data hasn't changed — like when an unrelated part of the UI updates. With `useMemo`, it only recalculates when the data or date range actually changes. For larger datasets this matters a lot.
 
```javascript
const weeklyAverages = useMemo(() => {
  return calculateWeeklyAverages(data, dateRange);
}, [data, dateRange]);
```
 
---
 
**Q: What is useRef? How did you use it?**
 
A: `useRef` gives you a reference to a DOM element or a value that persists across renders without triggering re-renders.
 
I used it in Trackify to hold the Chart.js instance. Chart.js lives on a canvas DOM element — I needed to access and destroy it before recreating it. If I'd stored it in `useState`, updating it would cause an extra re-render. `useRef` stores it silently.
 
```javascript
const chartInstanceRef = useRef(null);
// Store chart instance without triggering re-render
```
 
---
 
**Q: What is useEffect? How did you use it in Trackify?**
 
A: `useEffect` runs side effects after a render — things like fetching data, setting up subscriptions, or in my case, creating Chart.js instances.
 
In Trackify I used it to create and destroy Chart.js instances:
 
```javascript
useEffect(() => {
  // Create chart when component mounts or data changes
  chartInstanceRef.current = new Chart(canvasRef.current, config);
  
  return () => {
    // Destroy chart on unmount or before re-creating
    chartInstanceRef.current?.destroy();
  };
}, [chartData]);
```
 
The cleanup function (the return) is critical — without it you get a "canvas already in use" error.
 
---
 
**Q: What was the hardest bug you faced in Trackify?**
 
A: Chart.js lifecycle conflict with React's rendering cycle.
 
When a user changed the date filter, React re-rendered the chart component. Chart.js tried to create a new chart on the canvas — but there was already one there. It threw: `Canvas is already in use. Chart must be destroyed before reuse.`
 
My first fix was wrong — I called `chart.destroy()` inside the render function, which caused an infinite loop because destroying triggers a re-render.
 
Correct fix: use `useEffect` with a cleanup function that destroys the old chart instance before creating a new one. Use `useRef` to hold the instance. That way the cleanup happens at the right time in React's lifecycle, not during render.
 
---
 
**Q: What is React Context? Why did you use it?**
 
A: React Context lets you share data across components without passing props through every level manually — called "prop drilling."
 
In Trackify, the selected date range and the student data needed to be accessible by multiple chart components that are spread across the component tree. Instead of passing them as props through 3–4 levels, I put them in a Context so any component can access them directly.
 
I chose Context over Redux because Trackify is a small, single-page app. Redux would've been overkill — too much boilerplate for the size of this project.
 
---
 
**Q: What is Tailwind CSS? Why use it?**
 
A: Tailwind is a utility-first CSS framework. Instead of writing custom CSS classes, you apply small utility classes directly in JSX — like `flex`, `gap-4`, `text-center`, `rounded-lg`.
 
Why I used it: it's fast for responsive design. Making something work on mobile and desktop just means adding classes like `sm:grid-cols-1 md:grid-cols-2`. No switching between files, no naming CSS classes. For a solo developer it cuts styling time significantly.
 
---
 
# ARCHITECTURE LEVEL — Senior engineers ask this
 
---
 
**Q: Explain Trackify's architecture from data to chart.**
 
A:
1. **Data layer** — Raw JSON records. Each record has date, hours studied, tasks completed, DSA topics, placement status.
2. **State layer** — React Context holds the raw data and the active filter (date range).
3. **Processing layer** — Pure TypeScript functions take raw records, filter by date, group by week, compute averages and rates. Wrapped in `useMemo` so they don't run unnecessarily.
4. **Visualization layer** — Each chart component receives processed data as props, renders using Chart.js on a canvas element.
5. **Layout layer** — Tailwind CSS grid, responsive on mobile and desktop.
---
 
**Q: What would you change if 10,000 students used Trackify?**
 
A: The current architecture breaks at scale because there's no backend and no user separation — everyone sees the same data.
 
Changes needed:
- **Backend** — Node.js + Express with REST APIs
- **Database** — PostgreSQL. Table for students, table for daily logs. Index on student_id and date for fast queries.
- **Authentication** — JWT-based login so each student sees only their own data
- **Caching** — Redis to cache weekly summaries so we're not recalculating for every dashboard load
- **Frontend** — Replace local JSON reads with API calls. Everything else stays the same.
What breaks first at scale: unindexed database queries. A full table scan on millions of rows is slow. Fix: proper indexes from day one.
 
---
 
**Q: Why Chart.js and not Recharts or D3?**
 
A: 
- **Chart.js** — Good for standard charts (line, bar, pie). Simple to set up. But it doesn't integrate naturally with React — you have to manage the canvas lifecycle manually, which caused the bug I described.
- **Recharts** — Built specifically for React. No lifecycle issues because it renders as React components. If I started Trackify today I'd use Recharts for standard charts.
- **D3** — Maximum flexibility, can build any custom visualization. But steep learning curve and lots of boilerplate. Overkill for standard dashboard charts. I used D3 in the NASA hackathon where we needed a custom scatter plot — that was the right call there.
---
 
**Q: How did you make Trackify responsive?**
 
A: Tailwind's responsive prefixes. Every layout class has a breakpoint — `grid-cols-1` on mobile, `md:grid-cols-2` on tablet, `lg:grid-cols-3` on desktop. Charts themselves use `width: 100%` so they resize with their container. I also tested on Chrome DevTools device simulator for common screen sizes.
 
---
 
# IMPROVEMENT LEVEL — Shows maturity
 
---
 
**Q: What are the current limitations of Trackify?**
 
A:
1. No backend — data doesn't persist, not user-specific
2. Manual data entry — tedious, people won't use it daily
3. No authentication — everyone sees the same demo data
4. Chart.js instead of Recharts — caused lifecycle bugs, harder to maintain
5. No export feature — students can't share their progress report
---
 
**Q: What would you add to Trackify next?**
 
A: In order of priority:
1. **Backend + database** — so data actually saves and is per-user
2. **Quick daily entry form** — 30 seconds to log the day, not a full form
3. **Export to PDF** — so students can share progress with mentors
4. **Streak notifications** — alert when someone breaks a study streak
5. **Comparison view** — how am I doing vs. last month
---
 
**Q: What was your biggest learning from building Trackify?**
 
A: Two things.
 
Technically: React and Chart.js don't naturally work together because Chart.js is imperative (you tell it exactly what to do) and React is declarative (you describe what the UI should look like). Learning to bridge them through useRef and useEffect cleanup taught me a lot about React's rendering lifecycle that I wouldn't have learned from tutorials.
 
In terms of product thinking: I realized that the interesting problem in a dashboard isn't building it — it's deciding what to measure. Picking the wrong metric gives you a beautiful chart that tells you nothing useful. That pushed me toward analytics — understanding what data actually means, not just how to display it.
 
---
 
# RAPID FIRE
 
```
Q: Full form of SPA?         A: Single Page Application
Q: What is a component?      A: Reusable, independent piece of UI with its own logic
Q: Props vs State?           A: Props = data passed in (read-only). State = internal data (can change)
Q: What triggers re-render?  A: State change or props change
Q: Chart.js renders on?      A: HTML Canvas element
Q: Recharts renders on?      A: SVG
Q: What is hot reload?       A: UI updates instantly on save without full page refresh
Q: What is prop drilling?    A: Passing props through many levels unnecessarily
Q: Fix for prop drilling?    A: React Context or state management library
Q: What is a hook?           A: Function that lets you use React features in functional components
Q: Is Trackify deployed?     A: Yes — trackify.wasmer.app
```
 
---
 
*Trackify complete Q&A | Focus on the hardest bug answer and the architecture answer — those two come up every time.*
 

