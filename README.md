# Bookmark

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app), utilizing [Supabase](https://supabase.com/) for backend services.

## Tech Stack

-   **Frontend**: Next.js, React, TailwindCSS
-   **Backend**: Supabase (Auth, Database)
-   **Dependencies**: Python (OpenCV for image processing), Node.js

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## Problems and Solutions

During the development of this project, we encountered several technical challenges. Here is a breakdown of the problems and how we solved them:

### 1. Image Verification Accuracy (False Negatives)
**Problem:**
The application uses OpenCV to verify cleaned images. Initially, the system was flagging valid, cleaned images as "not cleaned," leading to user frustration. The default threshold values for contour detection were too strict.

**Solution:**
We adjusted the threshold values in `opencv_utils.py` to be more lenient while still maintaining verification integrity. We also improved the contour filtering logic to better distinguish between significant cleaning actions and noise. Debug logging was added to trace the verification process, allowing for precise tuning based on real-world examples.

### 2. UI Element Positioning (Points Under Video/Coin)
**Problem:**
In the rewards section, the points text was not aligning correctly relative to the video and coin elements. On certain screen sizes, the text would float unpredictably or overlap with the media.

**Solution:**
We restructured the component layout using CSS Flexbox and Grid. By wrapping the video/coin and the text in a dedicated container with `flex-direction: column` and `align-items: center`, we ensured the points text always flows naturally below the visual element, regardless of the viewport size.

### 3. Inconsistent Python Dependencies
**Problem:**
The project relies on specific Python libraries (like `opencv-python`) for image processing. However, there was no centralized list of dependencies, leading to "ModuleNotFoundError" issues in different environments.

**Solution:**
We created a `requirements.txt` file listing all necessary Python packages. This ensures a reproducible environment for all developers and simplifies the deployment process.

### 4. Database Integration & Security
**Problem:**
Integrating a scalable backend for user data and authentication without managing complex infrastructure.

**Solution:**
We integrated Supabase to handle authentication and database needs. This allowed for secure user management and real-time data syncing without the overhead of maintaining a custom backend server. Key configuration is handled via environment variables and the `src/lib/supabase` client.

## Learn More

To learn more about Next.js, take a look at the following resources:

-   [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
-   [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
