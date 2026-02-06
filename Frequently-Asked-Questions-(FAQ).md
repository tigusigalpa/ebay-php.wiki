## Overview

This FAQ covers common questions, issues, and best practices for using the eBay PHP/Laravel SDK. Find answers to installation, authentication, API usage, and troubleshooting questions.

## Installation and Setup

### Q: What are the system requirements?
**A:** The SDK requires:
- **PHP 8.1 or higher**
- **Composer** for dependency management
- **Guzzle HTTP client 7.x**
- **Laravel 9.x, 10.x, 11.x, or 12.x** (optional, for Laravel integration)
- **Extensions**: JSON, cURL, OpenSSL

### Q: How do I install the SDK?
**A:** Use Composer:
```bash
composer require tigusigalpa/ebay-php
```

For Laravel, publish the configuration:
```bash
php artisan vendor:publish --tag=ebay-config
```

### Q: Do I need Laravel to use this SDK?
**A:** No! The SDK works as a standalone PHP library. Laravel integration is optional and provides additional features like facades, service providers, and configuration files.

### Q: How do I upgrade to a new version?
**A:** Use Composer:
```bash
composer update tigusigalpa/ebay-php
```

Always check the [CHANGELOG](https://github.com/tigusigalpa/ebay-php/blob/main/CHANGELOG.md) for breaking changes.

## Authentication

### Q: How do I get eBay API credentials?
**A:** Follow these steps:
1. Register at [eBay Developers Program](https://developer.ebay.com/)
2. Create a new application in your dashboard
3. Get your App ID, Cert ID, Dev ID, and RuName
4. Configure them in your `.env` file or configuration

See [API Credentials Setup](Getting-eBay-API-Credentials) for detailed instructions.

### Q: What's the difference between sandbox and production?
**A:** 
- **Sandbox**: Testing environment, no real transactions, unlimited API calls
- **Production**: Live environment, real transactions, rate limits apply

Always test in sandbox first!

### Q: How do OAuth 2.0 tokens work?
**A:** The OAuth 2.0 flow:
1. Redirect user to eBay for authorization
2. User grants permission
3. eBay redirects back with authorization code
4. Exchange code for access token
5. Use access token for API calls
6. Refresh token when expired (automatic in SDK)

See [OAuth 2.0 Authentication](OAuth-2.0-Authentication) for complete implementation.

### Q: My access token expired. What do I do?
**A:** The SDK automatically refreshes tokens when they expire. Just ensure:
- You have stored the refresh token
- Your refresh token hasn't expired (typically 30 days)
- Your application has the correct scopes

If refresh fails, the user must re-authenticate.

## API Usage

### Q: Should I use Trading API or Commerce API?
**A:** It depends on your needs:

**Use Trading API for:**
- Creating listings
- Order management
- Account information
- Legacy operations

**Use Commerce API for:**
- Inventory management
- Order fulfillment
- Catalog operations
- Modern REST-based applications

See [API Comparison][(09-API-Comparison.md](Trading-API-vs-Commerce-API-Comparison)) for detailed comparison.

### Q: How do I handle rate limits?
**A:** eBay has rate limits per API:
- **Trading API**: 5,000 calls/day (free), 1,000,000/day (store subscription)
- **Commerce API**: 1,000-10,000 calls/hour (varies by endpoint)

Best practices:
- Implement caching
- Use batch operations
- Add delays between requests
- Monitor your usage

### Q: How do I create a listing with variations?
**A:** Use the `AddFixedPriceItem` call with variation data:
```php
$listingData = [
    'Title' => 'Product Title',
    'Variations' => [
        'Variation' => [
            [
                'SKU' => 'RED-LARGE',
                'StartPrice' => 29.99,
                'Quantity' => 10,
                'VariationSpecifics' => [
                    'NameValueList' => [
                        ['Name' => 'Color', 'Value' => 'Red'],
                        ['Name' => 'Size', 'Value' => 'Large'],
                    ],
                ],
            ],
        ],
    ],
];
```

### Q: How do I handle multi-quantity listings?
**A:** Set the `Quantity` field in your listing data:
```php
$listingData = [
    'Title' => 'My Product',
    'StartPrice' => 19.99,
    'Quantity' => 100, // Available quantity
];
```

### Q: Can I list internationally?
**A:** Yes! Specify the site and shipping options:
```php
$listingData = [
    'Site' => 'UK', // Target marketplace
    'ShippingDetails' => [
        'InternationalShippingServiceOption' => [
            'ShippingService' => 'UK_RoyalMail',
            'ShippingServiceCost' => 15.00,
            'ShipToLocation' => 'Worldwide',
        ],
    ],
];
```

## Error Handling

### Q: What does "Invalid application" error mean?
**A:** This usually means:
- Wrong App ID or environment (sandbox vs production)
- Application not approved for production use
- Invalid API credentials

Check your `.env` configuration and ensure you're using the right environment.

### Q: How do I handle "User consent required" error?
**A:** The user needs to complete OAuth authorization:
1. Redirect user to eBay authorization URL
2. User grants permission
3. Handle the callback to get tokens

See [OAuth 2.0 Authentication](05-OAuth-2.0-Authentication.md) for the complete flow.

### Q: What does "Rate limit exceeded" mean?
**A:** You've made too many API calls in a short period. Solutions:
- Implement caching
- Add delays between requests
- Upgrade your API plan
- Use batch operations

### Q: How do I debug API errors?
**A:** Enable debug mode and logging:
```php
// Enable logging
EBAY_LOGGING_ENABLED=true
EBAY_LOG_LEVEL=debug

// In your code
try {
    $response = Ebay::trading()->getOrders();
} catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
    foreach ($e->getErrors() as $error) {
        echo "Error {$error['Code']}: {$error['LongMessage']}\n";
    }
}
```

## Laravel Integration

### Q: How do I use the SDK with Laravel?
**A:** After installation:
1. Publish configuration: `php artisan vendor:publish --tag=ebay-config`
2. Add credentials to `.env`
3. Use the facade: `Ebay::trading()->getOrders()`

### Q: How do I set up the service provider?
**A:** The SDK uses auto-discovery in Laravel 5.5+. For manual registration:
```php
// config/app.php
'providers' => [
    // ...
    Tigusigalpa\Ebay\EbayServiceProvider::class,
],

'aliases' => [
    // ...
    'Ebay' => Tigusigalpa\Ebay\Facades\Ebay::class,
],
```

### Q: Can I use dependency injection?
**A:** Yes! Type-hint the service:
```php
use Tigusigalpa\Ebay\Services\EbayService;

class MyController extends Controller
{
    public function __construct(private EbayService $ebay) {}
    
    public function getOrders()
    {
        return $this->ebay->trading()->getOrders();
    }
}
```

## Common Issues

### Q: Why am I getting "Class not found" errors?
**A:** Solutions:
1. Run `composer dump-autoload`
2. Check your autoloader configuration
3. Ensure you're using the correct namespace
4. Verify the SDK is properly installed

### Q: My listings are not appearing. What's wrong?
**A:** Common causes:
- Listing hasn't started yet
- Account issues (suspended, restricted)
- Category restrictions
- Missing required fields
- Payment or shipping setup issues

Check the listing response for specific error messages.

### Q: How do I handle different marketplaces?
**A:** Use site enums and marketplace-specific configurations:
```php
use Tigusigalpa\Ebay\Enums\Site;

$site = Site::UK;
echo $site->title(); // "United Kingdom"
echo $site->currency()->code(); // "GBP"
```

### Q: Can I use the SDK for bulk operations?
**A:** Yes, but respect rate limits:
```php
foreach ($products as $product) {
    Ebay::trading()->reviseItem($product);
    usleep(200000); // 0.2 second delay
}
```

## Performance and Best Practices

### Q: How can I improve API performance?
**A:** Tips:
- Use caching for frequently accessed data
- Implement batch operations
- Optimize your HTTP client configuration
- Use appropriate data fields only
- Monitor your API usage

### Q: Should I cache API responses?
**A:** Yes! Cache data that doesn't change often:
- Category trees
- Item specifics
- User information
- Product details

```php
use Illuminate\Support\Facades\Cache;

$categories = Cache::remember('ebay_categories', 86400, function () {
    return Ebay::trading()->getCategories();
});
```

### Q: How do I handle concurrent requests?
**A:** Use queues and jobs:
```php
// Dispatch to queue
ProcessEbayOrder::dispatch($order);

// Job class
class ProcessEbayOrder implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function handle(): void
    {
        // Process order
    }
}
```

## Troubleshooting

### Q: How do I test my integration?
**A:** Testing strategies:
1. Use sandbox environment
2. Create test data
3. Write unit tests
4. Use mock responses
5. Test edge cases

### Q: Where can I find API documentation?
**A:** Resources:
- [eBay API Documentation](https://developer.ebay.com/api-docs/)
- [Trading API Reference](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/)
- [Commerce API Reference](https://developer.ebay.com/api-docs/commerce/)
- [SDK GitHub Repository](https://github.com/tigusigalpa/ebay-php)

### Q: How do I report bugs or request features?
**A:** 
1. Check existing [GitHub Issues](https://github.com/tigusigalpa/ebay-php/issues)
2. Create a new issue with details
3. Include error messages, code examples, and environment info
4. Follow the issue template

### Q: Is there commercial support available?
**A:** The SDK is open-source and community-supported. For enterprise support:
- Check the GitHub repository for support options
- Consider hiring a developer familiar with the SDK
- Contact the author directly for consulting

## Migration

### Q: How do I migrate from another eBay SDK?
**A:** Migration steps:
1. Install the new SDK
2. Update your API credential configuration
3. Replace API calls with new SDK methods
4. Update error handling
5. Test thoroughly in sandbox

### Q: Are there breaking changes between versions?
**A:** Check the [CHANGELOG](https://github.com/tigusigalpa/ebay-php/blob/main/CHANGELOG.md) for:
- Breaking changes
- New features
- Deprecated methods
- Migration instructions

### Q: How do I handle deprecated methods?
**A:** The SDK will log deprecation warnings. Update your code to use the recommended alternatives before the next major version.

## Security

### Q: How do I secure my API credentials?
**A:** Best practices:
- Never hardcode credentials in code
- Use environment variables
- Encrypt sensitive data in storage
- Use HTTPS for all API calls
- Rotate credentials regularly

### Q: Can I use the SDK in production?
**A:** Yes! The SDK is production-ready with:
- Comprehensive error handling
- Automatic token refresh
- Rate limiting support
- Security best practices
- Extensive testing

### Q: How do I handle sensitive user data?
**A:** Follow data protection best practices:
- Encrypt stored tokens
- Use secure connections
- Implement proper access controls
- Follow GDPR/CCPA requirements
- Minimize data collection

## Still Have Questions?

If your question isn't answered here:

1. **Check the documentation**: Browse the [wiki pages](Home)
2. **Search existing issues**: [GitHub Issues](https://github.com/tigusigalpa/ebay-php/issues)
3. **Ask the community**: Create a new issue with your question
4. **Check eBay documentation**: [eBay Developer Center](https://developer.ebay.com/)

## Quick Reference

### Common Commands
```bash
# Test connection
php artisan ebay:ping

# Sync orders
php artisan ebay:sync-orders

# Validate tokens
php artisan ebay:validate-tokens
```

### Environment Variables
```env
EBAY_ENVIRONMENT=sandbox
EBAY_SANDBOX_APP_ID=your-app-id
EBAY_SANDBOX_CERT_ID=your-cert-id
EBAY_SANDBOX_DEV_ID=your-dev-id
EBAY_SANDBOX_RUNAME=your-runame
```

### Basic Usage
```php
use Tigusigalpa\Ebay\Facades\Ebay;

// Get orders
$orders = Ebay::trading()->getOrders();

// Create listing
$response = Ebay::trading()->addFixedPriceItem($data);

// Get inventory
$items = Ebay::commerce()->getInventoryItems();
```

---

**Last Updated**: January 2024  
**Version**: Compatible with eBay PHP/Laravel SDK v1.x+  
**Maintainer**: [Igor Sazonov](https://github.com/tigusigalpa)
