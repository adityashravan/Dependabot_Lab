# Dependabot Test Project

This is a simple Node.js project created to test GitHub Dependabot features.

## Project Overview

This project uses intentionally outdated dependencies to demonstrate how Dependabot detects and suggests updates for:
- `express` (4.17.1) - An outdated version
- `lodash` (4.17.20) - An outdated version
- `axios` (0.21.1) - An outdated version with known vulnerabilities
- `eslint` (7.32.0) - An outdated dev dependency

## How to Use This Project

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the application:
   ```bash
   npm start
   ```

3. Test the endpoints:
   - `http://localhost:3000/` - Returns a shuffled array
   - `http://localhost:3000/fetch` - Fetches data from GitHub API

## Dependabot Configuration

The `.github/dependabot.yml` file is configured to:
- Check for npm package updates daily
- Create pull requests for outdated dependencies
- Group updates by dependency type (development/production)
- Limit open PRs to 5 at a time
