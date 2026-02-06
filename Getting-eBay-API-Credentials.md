## Overview

To use the eBay PHP/Laravel SDK, you need API credentials from the eBay Developers Program. This guide walks you through the entire process of obtaining and configuring your credentials.

## Prerequisites

- **eBay Account**: Valid eBay seller account
- **Business Information**: Company details (for production access)
- **Website URL**: Where your application will be hosted
- **Phone Number**: For verification

## Step 1: Register for eBay Developers Program

### Create Developer Account

1. Visit [eBay Developers Program](https://developer.ebay.com/)
2. Click "Sign Up" or "Sign In" with your eBay account
3. Complete the developer registration form:
   - **Full Name**: Your legal name
   - **Company Name**: Your business name
   - **Email**: Primary contact email
   - **Phone**: Contact phone number
   - **Country/Region**: Your location
   - **Website**: Your application's URL

### Verify Your Account

1. Check your email for verification link
2. Click the verification link
3. You may need to verify your phone number via SMS or call

## Step 2: Create Application Keys

### Navigate to Application Management

1. Log into [eBay Developer Portal](https://developer.ebay.com/)
2. Go to "My Account" → "Application Keys"
3. Click "Add a new application"

### Configure Application

#### Basic Information

- **Application Name**: Descriptive name for your app
- **Application Type**: Select based on your use case:
  - **Client-based**: Traditional web/desktop applications
  - **Self-hosted**: Server-to-server applications
- **Category**: Choose the most appropriate category
- **Description**: Brief description of your application

#### Environment Selection

You'll create credentials for both environments:

##### Sandbox Environment (Free)
- **Purpose**: Testing and development
- **No real transactions**
- **Unlimited API calls**
- **Immediate access**

##### Production Environment (Requires Approval)
- **Purpose**: Live applications
- **Real transactions and money**
- **Rate limits apply**
- **Requires application review**

### Obtain Your Credentials

After creating the application, you'll receive:

#### Sandbox Credentials
```
App ID (Client ID): sandbox-app-id-here
Cert ID (Client Secret): sandbox-cert-id-here
Dev ID: sandbox-dev-id-here
RuName: sandbox-runame-here
```

#### Production Credentials
```
App ID (Client ID): production-app-id-here
Cert ID (Client Secret): production-cert-id-here
Dev ID: production-dev-id-here
RuName: production-runame-here
```

## Step 3: Configure OAuth Redirect URI

### What is RuName?

The **RuName** (Redirect URL Name) is eBay's identifier for your OAuth redirect URI. It's automatically generated when you create your application.

### Set Up Redirect URI

1. In your application dashboard, find your RuName
2. Click "Edit" next to your application
3. Set your redirect URI in the "Redirect URL" field:
   ```
   https://yourdomain.com/ebay/callback
   ```
4. For local development, you can use:
   ```
   http://localhost:8000/ebay/callback
   ```

### Laravel Route Example

```php
// routes/web.php
Route::get('/ebay/callback', [EbayController::class, 'callback']);
```

## Step 4: Production Access Application

### Requirements for Production

To move from sandbox to production, you need to:

1. **Complete Application Details**:
   - Detailed application description
   - Use case explanation
   - Target audience
   - Expected API call volume

2. **Provide Business Information**:
   - Company registration details
   - Contact information
   - Website URL (must be live)

3. **Submit for Review**:
   - eBay team reviews your application
   - Process typically takes 3-7 business days
   - You'll receive email notification

### Tips for Approval

- **Be Specific**: Clearly explain your use case
- **Professional Website**: Ensure your website is complete and professional
- **Accurate Information**: Provide correct business details
- **Reasonable Volume**: Estimate realistic API usage

## Step 5: Configure Environment Variables

### Laravel .env Configuration

```env
# Environment
EBAY_ENVIRONMENT=sandbox

# Sandbox Credentials
EBAY_SANDBOX_APP_ID=your-sandbox-app-id
EBAY_SANDBOX_CERT_ID=your-sandbox-cert-id
EBAY_SANDBOX_DEV_ID=your-sandbox-dev-id
EBAY_SANDBOX_RUNAME=your-sandbox-runame

# Production Credentials
EBAY_PRODUCTION_APP_ID=your-production-app-id
EBAY_PRODUCTION_CERT_ID=your-production-cert-id
EBAY_PRODUCTION_DEV_ID=your-production-dev-id
EBAY_PRODUCTION_RUNAME=your-production-runame

# Default Site
EBAY_DEFAULT_SITE=US
```

### Standalone PHP Configuration

```php
<?php
$config = [
    'environment' => 'sandbox', // or 'production'
    'sandbox' => [
        'app_id' => 'your-sandbox-app-id',
        'cert_id' => 'your-sandbox-cert-id',
        'dev_id' => 'your-sandbox-dev-id',
        'runame' => 'your-sandbox-runame',
    ],
    'production' => [
        'app_id' => 'your-production-app-id',
        'cert_id' => 'your-production-cert-id',
        'dev_id' => 'your-production-dev-id',
        'runame' => 'your-production-runame',
    ],
];
```

## Security Best Practices

### Protect Your Credentials

1. **Never hardcode credentials** in your source code
2. **Use environment variables** for all sensitive data
3. **Restrict API key permissions** to minimum required
4. **Use HTTPS** for all API communications
5. **Rotate credentials** periodically

### Environment-Specific Keys

```bash
# Development
EBAY_ENVIRONMENT=sandbox
EBAY_SANDBOX_APP_ID=dev-sandbox-key

# Staging
EBAY_ENVIRONMENT=sandbox
EBAY_SANDBOX_APP_ID=staging-sandbox-key

# Production
EBAY_ENVIRONMENT=production
EBAY_PRODUCTION_APP_ID=live-production-key
```

## Testing Your Credentials

### Sandbox Test

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

// Test sandbox credentials
try {
    $ping = Ebay::ping();
    echo "Sandbox credentials working: " . $ping['message'];
} catch (\Exception $e) {
    echo "Sandbox test failed: " . $e->getMessage();
}
```

### Production Test

```php
<?php
// Switch to production
config(['ebay.environment' => 'production']);

try {
    $ping = Ebay::ping();
    echo "Production credentials working: " . $ping['message'];
} catch (\Exception $e) {
    echo "Production test failed: " . $e->getMessage();
}
```

## Troubleshooting

### Common Issues

#### Invalid App ID
- **Cause**: Incorrect App ID or environment mismatch
- **Solution**: Verify credentials and environment setting

#### RuName Mismatch
- **Cause**: Redirect URI doesn't match registered RuName
- **Solution**: Update redirect URI in eBay developer portal

#### Production Access Denied
- **Cause**: Application not approved for production
- **Solution**: Complete production application process

#### Rate Limit Exceeded
- **Cause**: Too many API calls
- **Solution**: Implement rate limiting and caching

### Debug Mode

Enable debug logging to troubleshoot:

```env
EBAY_LOGGING_ENABLED=true
EBAY_LOG_LEVEL=debug
```

## Next Steps

After obtaining your credentials:

1. [Set up OAuth 2.0 authentication](05-OAuth-2.0-Authentication.md)
2. [Follow the quick start guide](04-Quick-Start-Guide.md)
3. [Test with sandbox environment](04-Quick-Start-Guide.md#testing-your-setup)

## Additional Resources

- [eBay Developers Program](https://developer.ebay.com/)
- [API Documentation](https://developer.ebay.com/api-docs/)
- [Application Guidelines](https://developer.ebay.com/api-docs/overview/guidelines.html)
- [Support Center](https://developer.ebay.com/support/)
