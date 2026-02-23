# Portfolio Website

## Project Overview
A modern, responsive portfolio website built with React and Next.js to showcase projects and professional work.

## Tech Stack
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Deployment**: Vercel (recommended)

## Site Structure

### Pages
1. **Home** (`/`)
   - Hero section with introduction
   - Brief bio/tagline
   - Call-to-action (view projects, contact)

2. **Projects** (`/projects`)
   - Grid/list of projects
   - Each project card shows:
     - Project thumbnail/image
     - Title and brief description
     - Tech stack tags
     - Link to project detail page or live demo

3. **Project Detail** (`/projects/[slug]`)
   - Full project description
   - Screenshots/images
   - Technologies used
   - Links (GitHub, live demo, etc.)
   - Challenges and solutions

### Key Components
- `Header` - Navigation bar with logo and menu links
- `Footer` - Social links, copyright, contact info
- `ProjectCard` - Reusable card for project previews
- `Hero` - Landing section with animated introduction
- `TechBadge` - Display technology tags/badges

## Design Considerations
- **Responsive**: Mobile-first approach
- **Performance**: Optimized images (Next.js Image component)
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation
- **Dark Mode**: Optional dark/light theme toggle
- **Animations**: Subtle transitions and scroll animations (Framer Motion optional)

## Content Requirements
- Professional headshot or avatar
- 3-6 featured projects with:
  - High-quality screenshots
  - Detailed descriptions
  - Tech stack information
  - Live links or GitHub repos
- Brief bio (2-3 paragraphs)
- Contact information or links

## File Structure
```
/app
  /layout.tsx          # Root layout
  /page.tsx            # Home page
  /projects
    /page.tsx          # Projects listing
    /[slug]/page.tsx   # Individual project page
/components
  /Header.tsx
  /Footer.tsx
  /ProjectCard.tsx
  /Hero.tsx
/public
  /images
    /projects          # Project screenshots
  /icons
/lib
  /projects.ts         # Project data/API
/styles
  /globals.css
```

## Development Guidelines
- Use TypeScript for type safety
- Create reusable components
- Keep components small and focused
- Store project data in a structured format (JSON, MDX, or headless CMS)
- Optimize images with Next.js Image component
- Follow Next.js best practices for SEO (metadata, sitemap)

## Future Enhancements
- Blog section for articles/posts
- Contact form integration
- Analytics integration
- CMS integration for easier content management
- Project filtering/search functionality
- View counter or project stats
