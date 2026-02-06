# Installation and Setup

## System Requirements

- **PHP**: 8.1 or higher
- **Composer**: Latest stable version
- **Laravel**: 9.x, 10.x, 11.x, or 12.x (optional)
- **Guzzle**: 7.x HTTP client
- **Extensions**: JSON, cURL, OpenSSL

## Installation via Composer

### Basic Installation

```bash
composer require tigusigalpa/ebay-php
```

### Laravel Integration

If you're using Laravel, the package will auto-discover the service provider:

```bash
# Publish the configuration file
php artisan vendor:publish --tag=ebay-config

# The config file will be created at config/ebay.php
```

## Configuration

### Environment Variables

Add the following to your `.env` file:

```env
# Environment (sandbox or production)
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

# Default Marketplace
EBAY_DEFAULT_SITE=US
```

### Standalone PHP Setup

For non-Laravel projects, create the client manually:

```php
<?php
require_once 'vendor/autoload.php';

use Tigusigalpa\Ebay\Ebay;
use Tigusigalpa\Ebay\Enums\Site;

$ebay = new Ebay([
    'environment' => 'sandbox',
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
    'site' => Site::US,
]);
```

## Laravel Configuration

### Published Config File

The published `config/ebay.php` file contains:

```php
<?php
return [
    'environment' => env('EBAY_ENVIRONMENT', 'sandbox'),
    
    'sandbox' => [
        'app_id' => env('EBAY_SANDBOX_APP_ID'),
        'cert_id' => env('EBAY_SANDBOX_CERT_ID'),
        'dev_id' => env('EBAY_SANDBOX_DEV_ID'),
        'runame' => env('EBAY_SANDBOX_RUNAME'),
    ],
    
    'production' => [
        'app_id' => env('EBAY_PRODUCTION_APP_ID'),
        'cert_id' => env('EBAY_PRODUCTION_CERT_ID'),
        'dev_id' => env('EBAY_PRODUCTION_DEV_ID'),
        'runame' => env('EBAY_PRODUCTION_RUNAME'),
    ],
    
    'default_site' => env('EBAY_DEFAULT_SITE', 'US'),
    
    'cache' => [
        'enabled' => env('EBAY_CACHE_ENABLED', false),
        'ttl' => env('EBAY_CACHE_TTL', 3600),
    ],
    
    'logging' => [
        'enabled' => env('EBAY_LOGGING_ENABLED', false),
        'level' => env('EBAY_LOG_LEVEL', 'info'),
    ],
];
```

## Verification

### Test Your Installation

Create a simple test to verify everything is working:

```php
<?php
// Laravel Route example
use Tigusigalpa\Ebay\Facades\Ebay;

Route::get('/test-ebay', function () {
    try {
        $ping = Ebay::ping();
        return response()->json(['status' => 'success', 'message' => $ping]);
    } catch (\Exception $e) {
        return response()->json(['status' => 'error', 'message' => $e->getMessage()]);
    }
});
```

### Standalone PHP Test

```php
<?php
require_once 'vendor/autoload.php';

use Tigusigalpa\Ebay\Ebay;

$ebay = new Ebay([
    'environment' => 'sandbox',
    'sandbox' => [
        'app_id' => 'your-sandbox-app-id',
        'cert_id' => 'your-sandbox-cert-id',
        'dev_id' => 'your-sandbox-dev-id',
        'runame' => 'your-sandbox-runame',
    ],
]);

try {
    $ping = $ebay->ping();
    echo "Installation successful: " . $ping['message'];
} catch (\Exception $e) {
    echo "Installation failed: " . $e->getMessage();
}
```

## Common Issues

### Missing Extensions

Ensure required PHP extensions are installed:

```bash
# Ubuntu/Debian
sudo apt-get install php-json php-curl php-openssl

# CentOS/RHEL
sudo yum install php-json php-curl php-openssl

# Windows (php.ini)
extension=json
extension=curl
extension=openssl
```

### Composer Autoloader

If you encounter class not found errors:

```bash
# Regenerate autoloader
composer dump-autoload

# Update dependencies
composer update
```

### Laravel Service Provider

If the service provider doesn't auto-register:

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

## Next Steps

After successful installation:

1. [Get your eBay API credentials](03-API-Credentials-Setup.md)
2. [Set up OAuth 2.0 authentication](05-OAuth-2.0-Authentication.md)
3. [Follow the quick start guide](04-Quick-Start-Guide.md)

## Support

If you encounter issues during installation:

- Check the [FAQ](35-FAQ.md)
- Review [common errors](36-Common-Error-Scenarios.md)
- [Open an issue](https://github.com/tigusigalpa/ebay-php/issues)
