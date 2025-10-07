# Hello World Next.js App

![App Preview](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?w=1200&h=300&fit=crop&auto=format)

A minimal Next.js 15 application showcasing a "Hello World" message with modern styling and best practices. This starter template is perfect for learning Next.js or as a foundation for building more complex applications.

## Features

- ⚡ **Next.js 15** - Latest version with App Router architecture
- 🎨 **Tailwind CSS** - Modern utility-first styling
- 📘 **TypeScript** - Full type safety
- 🚀 **Cosmic CMS Ready** - Pre-configured for content management
- 🎯 **Production Ready** - Optimized build configuration
- ♿ **Accessible** - Built with accessibility in mind
- 📱 **Responsive** - Works perfectly on all devices

## Clone this Project

Want to create your own version of this project with all the content and structure? Clone this Cosmic bucket and code repository to get started instantly:

[![Clone this Project](https://img.shields.io/badge/Clone%20this%20Project-29abe2?style=for-the-badge&logo=cosmic&logoColor=white)](https://app.cosmicjs.com/projects/new?clone_bucket=68e51335260d9dd939d1c3d8&clone_repository=68e513eb260d9dd939d1c3dc)

## Prompts

This application was built using the following prompts to generate the content structure and code:

### Content Model Prompt

> No content model prompt provided - app built from existing content structure

### Code Generation Prompt

> a hello world nextjs

The app has been tailored to work with your existing Cosmic content structure and includes all the features requested above.

## Technologies Used

- [Next.js 15](https://nextjs.org/) - React framework for production
- [React 18](https://react.dev/) - JavaScript library for building user interfaces
- [TypeScript](https://www.typescriptlang.org/) - Static type checking
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Cosmic](https://www.cosmicjs.com/docs) - Headless CMS for content management

## Getting Started

### Prerequisites

- Node.js 18+ or Bun runtime
- A [Cosmic](https://www.cosmicjs.com) account (free tier available)

### Installation

1. Clone this repository
2. Install dependencies:

```bash
bun install
```

3. Create a `.env.local` file in the root directory and add your Cosmic credentials:

```env
COSMIC_BUCKET_SLUG=your-bucket-slug
COSMIC_READ_KEY=your-read-key
COSMIC_WRITE_KEY=your-write-key
```

4. Run the development server:

```bash
bun run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Cosmic SDK Examples

This application includes a pre-configured Cosmic SDK client. Here are some examples of how to fetch data:

```typescript
// Fetch all objects of a specific type
const response = await cosmic.objects
  .find({ type: 'posts' })
  .props(['id', 'title', 'slug', 'metadata'])
  .depth(1);

const posts = response.objects;

// Fetch a single object by slug
const response = await cosmic.objects.findOne({
  type: 'posts',
  slug: 'hello-world'
}).depth(1);

const post = response.object;
```

## Cosmic CMS Integration

This application is configured to work with [Cosmic](https://www.cosmicjs.com), a headless CMS that makes it easy to manage your content. To start adding content:

1. Sign up for a free account at [cosmicjs.com](https://www.cosmicjs.com)
2. Create a new Bucket or use an existing one
3. Add your Bucket credentials to `.env.local`
4. Create Object Types in your Bucket dashboard
5. Use the Cosmic SDK (pre-configured in `lib/cosmic.ts`) to fetch your content

Learn more in the [Cosmic documentation](https://www.cosmicjs.com/docs).

## Deployment

### Deploy to Vercel

The easiest way to deploy this Next.js app is using [Vercel](https://vercel.com):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Remember to add your environment variables in the Vercel dashboard:
- `COSMIC_BUCKET_SLUG`
- `COSMIC_READ_KEY`
- `COSMIC_WRITE_KEY`

### Deploy to Netlify

You can also deploy to [Netlify](https://www.netlify.com):

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

Add your environment variables in the Netlify dashboard under Site settings > Environment variables.

## Project Structure

```
├── app/
│   ├── layout.tsx          # Root layout with metadata
│   ├── page.tsx            # Home page component
│   └── globals.css         # Global styles and Tailwind directives
├── components/
│   └── CosmicBadge.tsx     # Dismissible "Built with Cosmic" badge
├── lib/
│   └── cosmic.ts           # Cosmic SDK configuration
├── public/
│   └── dashboard-console-capture.js  # Console capture for dashboard debugging
├── .gitignore              # Git ignore rules
├── next.config.js          # Next.js configuration
├── package.json            # Dependencies and scripts
├── tailwind.config.js      # Tailwind CSS configuration
├── tsconfig.json           # TypeScript configuration
└── README.md               # This file
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Cosmic Documentation](https://www.cosmicjs.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)

<!-- README_END -->