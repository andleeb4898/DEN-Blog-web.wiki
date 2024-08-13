# MERN Stack Blog Website Wiki

## Introduction

Welcome to the wiki for the MERN Stack Blog Website. This guide provides detailed information about the project, including setup, usage, and contributions.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Installation and Setup](#installation-and-setup)
3. [Frontend Details](#frontend-details)
4. [Backend Details](#backend-details)
5. [User Authentication](#user-authentication)
6. [API Documentation](#api-documentation)
7. [Troubleshooting](#troubleshooting)
8. [Contributing](#contributing)
9. [License](#license)

## Project Overview

This blog website allows users to manage their blog posts with full CRUD functionalities. It includes a responsive frontend developed with React and a robust backend built using Node.js and Express. MongoDB is used for data storage.

## Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB

### Backend Setup

1. Clone the repository and navigate to the backend directory.
2. Install dependencies using `npm install`.
3. Configure your `.env` file.
4. Start the server with `npm start`.

### Frontend Setup

1. Navigate to the frontend directory.
2. Install dependencies using `npm install`.
3. Start the development server with `npm start`.

## Frontend Details

- Built with React.js.
- Utilizes components for various parts of the UI including blog posts, user authentication, and profile management.
- Styled with CSS or Bootstrap for a responsive and attractive design.

## Backend Details

- Developed with Node.js and Express.
- Uses MongoDB for data storage.
- Implements RESTful API endpoints for managing blog posts and user authentication.

## User Authentication

- **Register:** Users can create a new account.
- **Login:** Users authenticate using their credentials to receive a JWT token.
- **Logout:** Users can end their session, which invalidates their token.

## API Documentation

### User Endpoints

- **POST /api/users/register:** Register a new user.
- **POST /api/users/login:** Login and receive a JWT token.

### Blog Post Endpoints

- **GET /api/posts:** Retrieve all posts.
- **GET /api/posts/:id:** Retrieve a specific post by ID.
- **POST /api/posts:** Create a new post.
- **PUT /api/posts/:id:** Update a post by ID.
- **DELETE /api/posts/:id:** Delete a post by ID.

## Troubleshooting

- **Common Issues:** List of common problems and their solutions.
- **Error Logs:** How to check and interpret error logs.
