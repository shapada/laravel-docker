# Laravel Docker

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
  - [Directory Structure](#directory-structure)
  - [Development Environment](#development-environment)
  - [Production Environment](#production-environment)
- [Getting Started](#getting-started)
  - [Clone the Repository](#clone-the-repository)
  - [Setting Up the Development Environment](#setting-up-the-development-environment)
- [Usage](#usage)

## Overview

A modular Docker setup for Laravel that simplifies development and ensures a smooth path to production. It encapsulates modern Docker best practices—like multi-stage builds and environment-specific configurations—to provide a robust, predictable foundation for any Laravel project.

## Project Structure

The project is organized as a typical Laravel application, with the addition of a `docker` directory containing the Docker configurations and scripts. These are separated by environments and services. There are two main Docker Compose projects in the root directory:

- **compose.dev.yaml**: Orchestrates the development environment.
- **compose.prod.yaml**: Orchestrates the production environment.

### Directory Structure

    ```
    project-root/ 
    ├── app/ # Laravel app folder
    ├── ...  # Other Laravel files and directories 
    ├── docker/ 
    │   ├── common/ # Shared configurations
    │   ├── development/ # Development-specific configurations 
    │   ├── production/ # Production-specific configurations
    ├── compose.dev.yaml # Docker Compose for development 
    ├── compose.prod.yaml # Docker Compose for production 
    └── .env.example # Example environment configuration
    ```

### Production Environment

The production environment is configured using the `compose.prod.yaml` file. It is optimized for performance and security, using multi-stage builds and runtime-only dependencies. It uses a shared PHP-FPM multi-stage build with the target `production`.

- **Optimized Images**: Multi-stage builds ensure minimal image size and enhanced security.
- **Pre-Built Assets**: Assets are compiled during the build process, ensuring the container is ready to serve content immediately upon deployment.
- **Health Checks**: Built-in health checks monitor service statuses and ensure smooth operation.
- **Security Best Practices**: Minimizes the attack surface by excluding unnecessary packages and users.
- **Docker Compose for Production**: Tailored for deploying Laravel applications with Nginx, PHP-FPM, Redis, and PostgreSQL.

This environment is designed for easy deployment to any Docker-compatible hosting platform.

### Development Environment

The development environment is configured using the `compose.dev.yaml` file and is built on top of the production version. This ensures the development environment is as close to production as possible while still supporting tools like Xdebug and writable permissions.

Key features include:

- **Close Parity with Production**: Mirrors the production environment to minimize deployment issues.
- **Development Tools**: Includes Xdebug for debugging and writable permissions for mounted volumes.
- **Hot Reloading**: Volume mounts enable real-time updates to the codebase without rebuilding containers.
- **Services**: PHP-FPM, Nginx, Redis, PostgreSQL, and Node.js (via NVM).
- **Custom Dockerfiles**: Extends shared configurations to include development-specific tools.

## Getting Started

Follow these steps to set up and run the Laravel Docker:

### Prerequisites

Ensure you have Docker and Docker Compose installed. You can verify by running:

    ```bash
    docker --version
    docker compose version
    ```

### Clone the Repository

    ```bash
    git clone https://github.com/rw4lll/laravel-docker-examples.git
    cd laravel-docker-examples
    ```

### Setting Up the Development Environment

    1. Copy the .env.example file to .env and adjust any necessary environment variables:

    ```bash
    cp .env.example .env
    ```

    Hint: adjust the `UID` and `GID` variables in the `.env` file to match your user ID and group ID. You can find these by running `id -u` and `id -g` in the terminal.

2. Start the Docker Compose Services:

    ```bash
    docker compose -f compose.dev.yaml up -d
    ```

3. Install Laravel Dependencies:

    ```bash
    docker compose -f compose.dev.yaml exec workspace bash
    composer install
    npm install
    npm run dev
    ```

4. Run Migrations:

    ```bash
    docker compose -f compose.dev.yaml exec workspace php artisan migrate
    ```

5. Access the Application:

Open your browser and navigate to [http://localhost](http://localhost).

## Usage

Here are some common commands and tips for using the development environment:

### Accessing the Workspace Container

The workspace sidecar container includes Composer, Node.js, NPM, and other tools necessary for Laravel development (e.g. assets building).

    ```bash
    docker compose -f compose.dev.yaml exec workspace bash
    ```

### Run Artisan Commands

    ```bash
    docker compose -f compose.dev.yaml exec workspace php artisan migrate
    ```

### Rebuild Containers

    ```bash
    docker compose -f compose.dev.yaml up -d --build
    ```

### Stop Containers

    ```bash
    docker compose -f compose.dev.yaml down
    ```

### View Logs

    ```bash
    docker compose -f compose.dev.yaml logs -f
    ```

    For specific services:

    ```bash
    docker compose -f compose.dev.yaml logs -f web
    ```
