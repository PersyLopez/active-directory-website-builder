# Active Directory Website Builder

A platform for building and publishing small business websites with templates.

## Features

- Website templates for various business types
- User authentication and account management
- Site publishing and hosting
- Stripe payment integration
- Admin dashboard
- Template management

## Setup

```bash
# Install dependencies
npm install

# Set up environment variables
cp env.example .env

# Start server
npm start
```

## Environment Variables

See `env.example` for required environment variables.

## Project Structure

- `server.js` - Express server
- `public/` - Public files and templates
- `app/` - React application
- `var/` - Stripe events storage

