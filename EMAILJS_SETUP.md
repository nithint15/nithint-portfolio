# EmailJS Setup Guide

This guide will help you set up EmailJS so that the contact form on your portfolio sends emails directly to your inbox.

## Step 1: Create an EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click "Sign Up" to create a free account
3. Verify your email address

## Step 2: Add an Email Service

1. Go to the "Email Services" section in your dashboard
2. Click "Add New Service"
3. Choose your email provider (Gmail recommended for gmail.com addresses)
4. Connect your email account by signing in with Google
5. Copy the **Service ID** (you'll need this later)

## Step 3: Create an Email Template

1. Go to the "Email Templates" section
2. Click "Create New Template"
3. Use this template structure:

```
Subject: Portfolio Contact - {{subject}}

From: {{from_name}} ({{from_email}})

Message:
{{message}}
```

4. Set the "To Email" field to your email: `nithint015@gmail.com`
5. Click "Save"
6. Copy the **Template ID** (you'll need this later)

## Step 4: Get Your Public Key

1. Go to "Account" > "General"
2. Find your **Public Key** and copy it

## Step 5: Update script.js

Open `script.js` and replace these placeholders:

1. **Line 84**: Replace `YOUR_PUBLIC_KEY` with your Public Key
   ```javascript
   emailjs.init("YOUR_PUBLIC_KEY");
   ```
   Example: `emailjs.init("abcdefghijklmnop");`

2. **Line 116**: Replace `YOUR_SERVICE_ID` with your Service ID and `YOUR_TEMPLATE_ID` with your Template ID
   ```javascript
   emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
   ```
   Example: `emailjs.send('service_abc123', 'template_xyz789', templateParams)`

## Step 6: Test the Form

1. Open your portfolio in a web browser
2. Go to the Contact section
3. Fill out the form and submit
4. Check your email inbox for the message

## Troubleshooting

- **Form not sending**: Check the browser console (F12) for error messages
- **Not receiving emails**: Check spam folder, verify Service ID and Template ID
- **Invalid credentials**: Make sure you copied the IDs correctly (no spaces or quotes)

## Free Plan Limits

EmailJS free plan includes:
- 200 emails per month
- All basic features
- Perfect for personal portfolios

For more emails, consider upgrading to a paid plan.

## Support

If you encounter issues:
- Check the EmailJS documentation: [https://www.emailjs.com/docs/](https://www.emailjs.com/docs/)
- Contact EmailJS support
- Email me at: nithint015@gmail.com

