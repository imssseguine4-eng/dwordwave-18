# GreenSoul Blog - Static Website

This is a fully static, responsive blog created with pure HTML and CSS. It's designed to be lightweight, fast, and easy to deploy on any static hosting service.

## Project Details

- **Blog Name:** GreenSoul Blog
- **Theme:** A clean, modern design focused on readability.
- **Technology:** HTML5, CSS3 (Flexbox & Grid)
- **Dependencies:** None (No JavaScript, frameworks, or external libraries except Google Fonts)

## File Structure

- `index.html`: The main homepage.
- `offers.html`: Page detailing supermarket offer categories.
- `about.html`: Information about the GreenSoul Blog.
- `contact.html`: Contact information.
- `styles.css`: A single stylesheet for the entire website.
- `/[category]/`: Each supermarket (e.g., `checkers`, `shoprite`) has its own directory containing 5 article pages. This keeps the project organized.

## How to Deploy

This website is ready for deployment on any of the following free hosting platforms:

1.  **Netlify:**
    - Sign up for a free account.
    - Drag and drop the entire project folder into the Netlify dashboard.
    - Your site will be live in seconds.

2.  **Vercel:**
    - Sign up for a free account.
    - Connect your Git repository (GitHub, GitLab, etc.).
    - Vercel will automatically detect it's a static site and deploy it.

3.  **GitHub Pages / GitLab Pages:**
    - Create a new repository on GitHub or GitLab.
    - Push all the files to the repository.
    - In the repository settings, enable "Pages" and select the main branch as the source.

4.  **Surge.sh:**
    - Install Surge via npm: `npm install --global surge`
    - Navigate to the project directory in your terminal.
    - Run the command `surge`.
    - Follow the prompts to publish your site.

5.  **Cloudflare Pages:**
    - Sign up for a free Cloudflare account.
    - Connect your Git repository.
    - Follow the setup instructions for a static site.

The site is built to be SEO-friendly and mobile-first, ensuring a great experience for all users.
