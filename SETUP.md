# Vercel Deployment Setup Guide

This guide explains how to deploy your OpenAI Chat App to Vercel and how serverless functions work with the OpenAI API.

## Quick Deploy to Vercel

### Option 1: Deploy from CLI

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy from your project directory:
```bash
vercel
```

4. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - What's your project's name? **openai-chat-app** (or your preferred name)
   - In which directory is your code located? **./**
   - Want to override the settings? **N**

5. Add your environment variable:
```bash
vercel env add OPENAI_API_KEY
```
   - Choose the environment: **Production, Preview, and Development**
   - Paste your OpenAI API key

6. Redeploy to apply environment variables:
```bash
vercel --prod
```

Your app will be live at `https://your-project-name.vercel.app`

## How Vercel Serverless Functions Work with OpenAI API

### Architecture Overview

```
User Browser
    ↓
Next.js Frontend (Static/SSR)
    ↓
API Route (/api/chat) → Vercel Serverless Function
    ↓
OpenAI API (chat.completions.create)
    ↓
Response back to user
```

### What Are Vercel Serverless Functions?

Vercel automatically converts Next.js API routes into serverless functions. When you create a file in `app/api/`, Vercel:

1. **Bundles the code** - Packages your API route and dependencies
2. **Deploys as a function** - Creates an isolated serverless function
3. **Runs on-demand** - Function executes only when a request is made
4. **Scales automatically** - Handles traffic spikes without configuration
5. **Shuts down after execution** - No idle costs

### How Our Chat API Works

**File: `app/api/chat/route.ts`**

```typescript
// This becomes a serverless function on Vercel
export async function POST(req: NextRequest) {
  // 1. Function starts (cold start or warm)
  const { messages } = await req.json();

  // 2. OpenAI client is initialized (uses env var)
  const openai = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY,
  });

  // 3. Makes request to OpenAI API
  const completion = await openai.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: messages,
  });

  // 4. Returns response
  return NextResponse.json({ message: completion.choices[0].message });

  // 5. Function shuts down after response is sent
}
```

### Key Characteristics

#### Cold Starts vs Warm Starts

- **Cold Start**: First request or after inactivity (100-500ms delay)
  - Function container needs to be initialized
  - Dependencies are loaded
  - OpenAI client is created

- **Warm Start**: Subsequent requests (faster)
  - Container is already running
  - Code is already loaded
  - Only execution time matters

#### Execution Limits

On Vercel's Hobby (free) plan:
- **Execution time**: 10 seconds max
- **Memory**: 1024 MB
- **Payload size**: 4.5 MB request/response

On Pro plan:
- **Execution time**: 60 seconds max (300s on Enterprise)
- **Memory**: Up to 3008 MB
- **Payload size**: 4.5 MB

For our OpenAI chat app, these limits are more than sufficient since typical responses come back in 1-5 seconds.

#### Environment Variables

Environment variables (like `OPENAI_API_KEY`) are:
- Encrypted at rest
- Injected at runtime into the serverless function
- Never exposed to the client-side code
- Different per environment (Production/Preview/Development)

### Cost Considerations

**Vercel Costs:**
- Hobby plan: Free (100GB bandwidth, unlimited functions)
- Pro plan: $20/month (1TB bandwidth included)

**OpenAI API Costs:**
- GPT-3.5-turbo: ~$0.002 per 1K tokens (very cheap)
- GPT-4: ~$0.03-0.06 per 1K tokens (more expensive)

The serverless model is cost-effective because:
- No idle server costs
- Pay only for actual execution time
- Automatic scaling means no over-provisioning

### Security Best Practices

1. **Never expose API keys in client-side code**
   - ✅ API keys stay in serverless functions (server-side)
   - ❌ Don't put them in environment variables that start with `NEXT_PUBLIC_`

2. **Use environment variables**
   - Store secrets in Vercel's environment variables
   - Never commit `.env` files to git

3. **Add rate limiting** (optional, for production):
```typescript
// Example: Add to route.ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, "10 s"),
});
```

4. **Validate inputs**
   - Already implemented in `app/api/chat/route.ts`
   - Checks if messages array exists

## Monitoring Your Deployment

### Viewing Logs

1. Go to your project dashboard on Vercel
2. Click on a deployment
3. Click **"Functions"** tab
4. Select `/api/chat` to see invocation logs

### Checking Usage

- **Vercel Dashboard**: Monitor bandwidth and function executions
- **OpenAI Dashboard**: Track API usage and costs at [platform.openai.com](https://platform.openai.com/usage)

## Troubleshooting

### Common Issues

**"Error: OpenAI API error"**
- Check if `OPENAI_API_KEY` is set correctly in Vercel
- Verify the API key is valid at OpenAI dashboard
- Check if you have credits remaining in your OpenAI account

**"Function execution timed out"**
- OpenAI response took too long (rare)
- Check OpenAI API status
- Consider upgrading Vercel plan for longer timeouts

**"Cold start delays"**
- Normal behavior for serverless functions
- First request may be slower
- Subsequent requests will be faster
- Consider Pro plan for better performance

## Advanced Configuration

### Custom Domain

1. Go to your project settings in Vercel
2. Click **"Domains"**
3. Add your custom domain
4. Update DNS records as instructed

### Preview Deployments

Vercel automatically creates preview deployments for:
- Every git push to a branch
- Every pull request

Each preview gets its own URL: `https://openai-chat-app-git-branch-username.vercel.app`

### Edge Functions (Optional)

For even faster cold starts, you can convert to Edge Functions:

```typescript
// app/api/chat/route.ts
export const runtime = 'edge'; // Add this line

// Rest of your code...
```

Edge functions run on Vercel's Edge Network (closer to users) but have some limitations:
- Not all Node.js APIs available
- Works with OpenAI API via fetch

## Next Steps

- Set up error tracking (e.g., Sentry)
- Add analytics (e.g., Vercel Analytics)
- Implement rate limiting for production
- Add user authentication if needed
- Monitor OpenAI costs and set usage limits

## Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Next.js API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Vercel Serverless Functions](https://vercel.com/docs/functions/serverless-functions)
