# Logan Runyan | Project portfolio

[Open the live portfolio](https://ltr5147.github.io/portfolio/) · [Resume (PDF)](https://ltr5147.github.io/portfolio/resume.pdf)

I’m a computer science senior at Carlow University with minors in game development and web design. I built this page so visitors can try three of my Data Structures projects and see what happens when the input changes.

## Longest substring without repeating characters

[Python solution and tests](https://leetcode.com/playground/ZmeXvWJx) · [Interactive demo](https://ltr5147.github.io/portfolio/#work)

I used a Python dictionary to track the most recent position of each character. The challenge was keeping the start of the current substring from moving backward. Try `abba`: the final a is already outside the current window, so the longest length stays at 2. The algorithm takes linear time on average and stores one entry per distinct character. I rewrote the logic in JavaScript with a Map to highlight the first longest match as you type.

## Social network graph

[Python repository](https://github.com/ltr5147/social-network-graph)

I modeled people as objects, indexed them by name in a dictionary, and stored friendships in adjacency lists. A friendship needs to appear on both sides without creating duplicate connections. The demo shows how adding one connection changes two people's friend lists.

## Hospital management system

[Python repository](https://github.com/ltr5147/hospital-management-system)

I implemented a binary tree for reporting relationships and a min-heap for a simulated intake queue. Moving the last patient to the root after a removal can put the wrong patient first. I restored priority by comparing the replacement with its children and moving it down as needed. The browser example shows the service order for three sample patients.

## Running the site

Open `index.html` in a browser with `resume.pdf` in the same folder. The site uses HTML, CSS and vanilla JavaScript, with no build step or external dependencies. The graph and queue examples use sample data; the linked repositories contain the full Python implementations.
