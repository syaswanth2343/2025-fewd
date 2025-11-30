# Email Configuration Guide

The Handloom Marketplace sends order confirmation emails directly without redirecting to mail clients. Choose one email service provider below.

## Quick Setup (Choose One)

### Option A: Resend (Recommended - Easiest)

1. Go to [Resend](https://resend.com) and sign up (free tier available)
2. Create an API key in the dashboard
3. Add to your `.env` file:
   ```
   VITE_RESEND_API_KEY=re_your_api_key_here
   ```
4. Done! Emails will be sent automatically on order checkout

**Pros:** 
- Very easy setup
- Free tier with good limits
- Excellent deliverability
- Modern API

### Option B: Mailgun (Production-Ready)

1. Go to [Mailgun](https://www.mailgun.com) and sign up
2. Verify your domain (or use their sandbox domain for testing)
3. Get API key from settings
4. Add to your `.env` file:
   ```
   VITE_MAILGUN_API_KEY=your_api_key
   VITE_MAILGUN_DOMAIN=your_domain.mailgun.org
   ```
5. Done! Emails will be sent automatically

**Pros:**
- Reliable production service
- Good free tier
- Detailed analytics
- Easy API

## Step 1: Generate API Key

### For Resend:
1. Visit https://resend.com
2. Sign up for free
3. Go to API Keys
4. Create new key (copy it)

### For Mailgun:
1. Visit https://mailgun.com
2. Sign up for free
3. Add and verify your domain (or use sandbox)
4. Go to Settings → API Security
5. Copy your API key

## Step 2: Add to Environment

Create or edit `.env` in your project root:

```bash
# For Resend
VITE_RESEND_API_KEY=re_your_key_here

# OR for Mailgun
VITE_MAILGUN_API_KEY=your_key
VITE_MAILGUN_DOMAIN=your_domain.mailgun.org
```

## Step 3: Test

1. Start your dev server: `npm run dev`
2. Navigate to the marketplace and add a product to cart
3. Complete checkout
4. Check your email inbox for the order confirmation

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No email received | Check spam/junk folder, verify email address in checkout |
| "Email service not configured" | Ensure VITE_RESEND_API_KEY or VITE_MAILGUN_API_KEY is set in `.env` |
| Invalid API key error | Verify the API key is correct and not expired |
| 403/401 errors | Check that credentials are properly set and have correct permissions |

## Testing Without Email Service

If you don't set up an email service yet, the app will still work but won't send emails. The order will be placed successfully and you'll see a message with the order number.

## Email Template Customization

The email template is in `src/lib/email.ts`. Edit the `htmlContent` or `textContent` variables to customize how emails look.

## Production Deployment

When deploying:

1. **Add environment variables to your hosting platform:**
   - Vercel: Settings → Environment Variables
   - Netlify: Site Settings → Build & Deploy → Environment
   - Other: Follow their documentation

2. **Use production credentials:**
   - Resend: Use production API key
   - Mailgun: Use production domain (not sandbox)

3. **Test thoroughly** before going live

## Still Need SMTP/Edge Functions?

If you prefer traditional SMTP:
- See `supabase/functions/send-order-email/index.ts`
- Deploy with: `supabase functions deploy send-order-email`
- Configure SMTP environment variables in Supabase dashboard

