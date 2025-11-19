# Lyder Talk - AI-Powered Speaking Practice

## Project info

Lyder Talk is an AI-powered speaking practice application that helps language learners improve their conversation skills through generated topics, questions, and vocabulary exercises.

## How can I edit this code?

There are several ways of editing your application.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## Features

- **AI-Powered Topic Generation**: Create custom speaking practice topics with AI assistance
- **Smart Category System**: Automatic categorization with 8 topic categories (Business, Travel, Technology, Social, Lifestyle, Education, Entertainment, Daily Life)
- **Advanced Filtering**: Filter sessions by category, search terms, and sorting options
- **Interactive Question System**: Generate relevant questions for each topic with difficulty levels
- **Vocabulary Building**: Learn and practice vocabulary words with IPA pronunciation and examples
- **Community Sharing**: Share your practice sessions with other language learners
- **Progress Tracking**: Monitor your speaking practice progress over time
- **Beautiful UI**: Category-coded cards with icons, gradients, and smooth animations

## Documentation

- **[Testing Edge Functions](docs/TESTING_EDGE_FUNCTIONS_GUIDE.md)**: Guide for testing Supabase edge functions locally
- **[Deployment Guide](docs/DEPLOYMENT_GUIDE.md)**: Comprehensive deployment instructions
- **[Category Features](docs/CATEGORY_FEATURES.md)**: Category system and filtering documentation
- **[Logo Design](docs/LOGO_DESIGN.md)**: Brand identity and logo specifications

## Deployment

This project can be deployed to various platforms such as Vercel, Netlify, or any other static hosting service.

To deploy:

1. Build the project: `npm run build`
2. Upload the `dist` folder to your hosting platform
3. Configure environment variables for Supabase connection

See [docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) for detailed deployment instructions.

## Technologies

This project is built with:

- **Frontend**: React 18, TypeScript, Vite
- **UI Framework**: shadcn/ui, Tailwind CSS, Radix UI
- **Backend**: Supabase (Database & Authentication)
- **State Management**: TanStack Query (React Query)
- **Routing**: React Router
- **Form Handling**: React Hook Form with Zod validation
