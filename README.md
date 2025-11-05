# Inter of the Day — League of Legends Stats Tracker
Full-stack League of Legends analytics tool that fetches live ranked match data via the Riot API to identify players with the highest deaths in Master+ tiers. Built with React, Express, AWS EC2 &amp; Vercel. Created for fun and improvement — not harassment.

Built for learning, analytics, and fun — never harassment or toxicity.

This project processes live match data via the Riot Games API, aggregates deaths across recent games, and highlights the “Inter of the Day” based on 24-hour performance.

## Live Demo

🔗 https://inter-of-the-day-client.vercel.app/

## Project Features

⚔️ Tracks ranked matches in Master, Grandmaster, and Challenger

🌍 Region currently set to Middle East (expandable)

📊 Ranks players by total deaths within the last 24 hours

⚡ Real-time data fetch from Riot API

🚀 Cloud-hosted full-stack app

## Tech Stack (Project)
<p align="left">
  <!-- Frontend -->
  <a href="https://reactjs.org/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="40" height="40"/>
  </a>
  <a href="https://vercel.com/" target="_blank" rel="noreferrer">
    <img src="https://www.svgrepo.com/show/327408/logo-vercel.svg" alt="vercel" width="40" height="40"/>
  </a>

  <!-- Backend -->
  <a href="https://nodejs.org" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" alt="nodejs" width="40" height="40"/>
  </a>
  <a href="https://expressjs.com" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original.svg" alt="express" width="40" height="40"/>
  </a>

  <!-- API -->
  <a href="https://developer.riotgames.com/" target="_blank" rel="noreferrer">
    <img src="https://s3-us-west-1.amazonaws.com/riot-developer-portal/img/riot-logo.png" alt="riot api" width="40" height="40"/>
  </a>

  <!-- Hosting -->
  <a href="https://aws.amazon.com/ec2/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="aws" width="40" height="40"/>
  </a>

  <!-- Tools / Lang -->
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/>
  </a>
  <a href="https://www.w3.org/html/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="html5" width="40" height="40"/>
  </a>
</p>


## How the Pieces Fit

- Frontend (React + Vercel) — A responsive, single-page web interface built with React. It dynamically displays the daily leaderboard and player statistics. The frontend is hosted on Vercel, ensuring fast global delivery through its content delivery network (CDN).

- Backend (Node.js + Express on AWS EC2) — Handles all data processing and communication with the Riot Games API. It retrieves and aggregates match data, calculates player death statistics, and exposes secure API endpoints to serve the frontend.

- Data & API Layer — Live match data is fetched directly from the Riot Games API, filtered for Master, Grandmaster, and Challenger tiers within the Middle East region.

- Languages & Tooling — Developed entirely in JavaScript, with secure management of API keys through environment variables.
