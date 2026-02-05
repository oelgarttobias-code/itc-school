# ITC Sprint - Promo Website

This is the static landing page for ITC Sprint, offering poker training courses.

## Features
- **Responsive Design**: Adapts to mobile and desktop.
- **Contact Form**: Integrated with Web3Forms for email submissions to `oelgarttobias@gmail.com` and Telegram.
- **Custom Thank You Page**: Redirects users to `thank-you.html` after submission.
- **Clean Footer**: Removal of unwanted template content.

## Deployment Instructions

### Option 1: Vercel (Recommended)
1.  Push this folder to a GitHub repository.
2.  Log in to [Vercel](https://vercel.com).
3.  Click **Add New...** -> **Project**.
4.  Import your GitHub repository.
5.  Click **Deploy**.

Vercel will automatically detect the static project and deploy it.

### Option 2: Manual Upload (Netlify/Vercel)
You can also drag and drop the `school Vercle` folder directly into the deployment area of your hosting provider's dashboard.

## Configuration
- **Email Form**: The specific Access Key for Web3Forms is hardcoded in `index.html`.
- **Redirects**: Handled via JavaScript to ensure correct paths on any domain.
