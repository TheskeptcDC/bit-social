# bit-social
The Social Media Platform with a Bitcoin-Powered Tip Jar
⚡ Project Summary
Sats-Social is a proof-of-concept social media application that integrates Bitcoin's Lightning Network to enable seamless, instant micropayments. Users can "like" posts by sending a single satoshi to the content creator, monetizing their creative output in a frictionless way. This project demonstrates how to build a Lightning-enabled web application from the ground up using local, developer-friendly tools.

🎯 Problem
The creator economy is booming, but monetization remains a challenge. Centralized platforms take a large cut of earnings, and traditional payment methods like credit cards are ill-suited for micro-transactions. This creates a high barrier to entry for both creators and fans who want to support them.

💡 Solution
Sats-Social solves this by using the Lightning Network, a Layer 2 solution for Bitcoin that allows for near-instant, low-cost payments. Instead of just a "like," a user can click a "Sats" button to send a small, predefined amount of Bitcoin (e.g., 1 satoshi) directly to the creator's wallet. This provides a direct, censorship-resistant, and high-volume monetization channel for creators, while giving fans a meaningful way to show their support.

⚙️ Architectural Overview
The project is built on a three-tier architecture, designed for rapid prototyping and local development using the Polar application.

1. Network Layer (The "Sandbox")
This layer is managed entirely by Polar, a one-click Bitcoin Lightning network creator. It provides a local, isolated testing environment, which is crucial for a hackathon setting.

Bitcoin Core Node: A regtest Bitcoin Core node provides a private blockchain, allowing us to mine blocks on demand to confirm on-chain transactions.

LND Nodes: We use multiple LND (Lightning Network Daemon) nodes to represent individual users. For this prototype, we have at least two nodes: a "liker" node and a "creator" node.

Lightning Channels: Polar enables us to visually create a payment channel between our LND nodes. This channel is the foundation for all peer-to-peer satoshi payments within the app.

2. Application Backend
The backend is the bridge between the user interface and the Lightning Network. It is responsible for handling all the business logic and payments.

API Endpoints: The backend exposes a REST API for the frontend (e.g., POST /post, POST /sats/{postId}).

Database: A simple database (e.g., a local file-based database or a containerized database like Postgres) stores user data, posts, and satoshi balances.

LND Integration: The backend uses the gRPC API of the LND nodes (exposed by Polar) to:

Create a new Lightning invoice on the creator's LND node.

Pay that invoice from the liker's LND node.

Confirm the payment and update the satoshi balances in the database.

3. Frontend
The frontend is a lightweight web application that provides the user interface.

User Interface: A simple, modern UI built with HTML, CSS, and JavaScript displays posts and a "Sats" button.

Interactions: The frontend's primary role is to communicate with the backend. When a user clicks "Sats," the browser sends a request to the backend's API, which then orchestrates the Lightning payment. The frontend does not handle any cryptographic or payment-related logic directly.

🚀 How to Run the Project
Install Docker and Polar: Ensure you have Docker running on your system. Download and install the Polar application from lightningpolar.com.

Create a Network: Open Polar and create a new network with at least one Bitcoin Core node and two LND nodes. Name the nodes something descriptive like alice (the liker) and bob (the creator).

Fund the Nodes: Use Polar's built-in functionality to deposit some funds from the Bitcoin Core node to both alice and bob. Mine blocks to confirm these transactions.

Open a Channel: Open a channel between your alice and bob LND nodes.

Run the Backend: Clone the project repository and start the backend server. The server will connect to your Polar LND nodes using the connection details provided in the Polar UI.

Run the Frontend: Open the index.html file in your browser to view the frontend.

🗺️ Future Features
Real-time Updates: Use WebSockets to show new sats coming in without requiring a page refresh.

User Authentication: Implement a proper user system where each user has their own LND node.

Channels & Group Payments: Allow payments to be split between multiple creators in a group or channel.

On-chain Fallback: Implement a method for users to send sats on-chain if a Lightning channel is not available.
