This guide will get you up and running with the eBay PHP/Laravel SDK in under 10 minutes. You'll make your first API call and understand the basic workflow.

## Prerequisites

- [Completed installation](02-Installation-and-Setup.md)
- [Obtained API credentials](03-API-Credentials-Setup.md)
- Basic understanding of PHP or Laravel

## Step 1: Basic Setup

### Laravel Setup

```php
<?php
// routes/web.php
use Tigusigalpa\Ebay\Facades\Ebay;
use Tigusigalpa\Ebay\Enums\Site;

Route::get('/ebay-test', function () {
    // Test the connection
    try {
        $ping = Ebay::ping();
        return "Connected to eBay: " . $ping['message'];
    } catch (\Exception $e) {
        return "Connection failed: " . $e->getMessage();
    }
});
```

### Standalone PHP Setup

```php
<?php
require_once 'vendor/autoload.php';

use Tigusigalpa\Ebay\Ebay;
use Tigusigalpa\Ebay\Enums\Site;

// Create client
$ebay = new Ebay([
    'environment' => 'sandbox',
    'sandbox' => [
        'app_id' => 'your-sandbox-app-id',
        'cert_id' => 'your-sandbox-cert-id',
        'dev_id' => 'your-sandbox-dev-id',
        'runame' => 'your-sandbox-runame',
    ],
    'site' => Site::US,
]);

// Test connection
try {
    $ping = $ebay->ping();
    echo "Connected to eBay: " . $ping['message'];
} catch (\Exception $e) {
    echo "Connection failed: " . $e->getMessage();
}
```

## Step 2: OAuth 2.0 Authentication

### Generate Authorization URL

```php
<?php
// Laravel Controller
use Tigusigalpa\Ebay\Facades\Ebay;

class EbayController extends Controller
{
    public function authorize()
    {
        // Generate authorization URL
        $authUrl = Ebay::getConsentUrl(
            scopes: [
                'https://api.ebay.com/oauth/api_scope',
                'https://api.ebay.com/oauth/api_scope/sell.marketing.readonly',
                'https://api.ebay.com/oauth/api_scope/sell.inventory.readonly',
                'https://api.ebay.com/oauth/api_scope/sell.account.readonly',
                'https://api.ebay.com/oauth/api_scope/sell.fulfillment.readonly',
            ],
            state: 'your-random-state-string',
            locale: 'en-US'
        );

        return redirect($authUrl);
    }

    public function callback(Request $request)
    {
        try {
            // Exchange authorization code for tokens
            $tokens = Ebay::exchangeCodeForToken($request->get('code'));

            // Store tokens (example: in database)
            auth()->user()->update([
                'ebay_access_token' => $tokens['access_token'],
                'ebay_refresh_token' => $tokens['refresh_token'],
                'ebay_token_expires_at' => now()->addSeconds($tokens['expires_in']),
            ]);

            return redirect('/dashboard')->with('success', 'eBay account connected!');
        } catch (\Exception $e) {
            return back()->with('error', 'Authentication failed: ' . $e->getMessage());
        }
    }
}
```

### Set Tokens for API Calls

```php
<?php
// Set tokens before making API calls
$user = auth()->user();

Ebay::setAccessToken($user->ebay_access_token, $user->ebay_token_expires_at);
Ebay::setRefreshToken($user->ebay_refresh_token);

// Tokens will refresh automatically when expired
```

## Step 3: First API Call - Get User Information

```php
<?php
// Get account information
try {
    $accountInfo = Ebay::account()->getAccountInfo();
    
    echo "Welcome, " . $accountInfo['username'] . "!\n";
    echo "Account Type: " . $accountInfo['accountType'] . "\n";
    echo "Registration Date: " . $accountInfo['registrationDate'] . "\n";
} catch (\Exception $e) {
    echo "Failed to get account info: " . $e->getMessage();
}
```

## Step 4: Market Data - No Authentication Required

Some endpoints don't require authentication:

```php
<?php
// Get marketplace data (no auth needed)
try {
    // Get all categories
    $categories = Ebay::trading()->getCategories([
        'CategorySiteID' => 0,
        'LevelLimit' => 2,
    ]);

    echo "Found " . count($categories['CategoryArray']['Category']) . " top-level categories\n";

    // Get site information
    $site = Site::US;
    echo "Marketplace: " . $site->title() . "\n";
    echo "Currency: " . $site->currency()->symbol() . "\n";
    echo "URL: " . $site->url() . "\n";

} catch (\Exception $e) {
    echo "Failed to get market data: " . $e->getMessage();
}
```

## Step 5: Working with Orders

```php
<?php
// Get recent orders
try {
    $orders = Ebay::trading()->getOrders([
        'CreateTimeFrom' => now()->subDays(30)->toIso8601String(),
        'CreateTimeTo' => now()->toIso8601String(),
        'OrderStatus' => 'Active',
    ]);

    foreach ($orders['OrderArray']['Order'] as $order) {
        echo "Order ID: " . $order['OrderID'] . "\n";
        echo "Total: $" . $order['Total']['#text'] . "\n";
        echo "Status: " . $order['OrderStatus'] . "\n";
        echo "Buyer: " . $order['BuyerUserID'] . "\n";
        echo "---\n";
    }

} catch (\Exception $e) {
    echo "Failed to get orders: " . $e->getMessage();
}
```

## Step 6: Create a Simple Listing

```php
<?php
// Create a fixed price item
try {
    $listingData = [
        'Title' => 'Test Product - PHP SDK',
        'Description' => 'This is a test product created using the eBay PHP SDK.',
        'PrimaryCategory' => ['CategoryID' => '175673'], // Video Games
        'StartPrice' => 19.99,
        'Quantity' => 5,
        'Currency' => 'USD',
        'Country' => 'US',
        'Location' => 'New York, NY',
        'DispatchTimeMax' => 3,
        'ListingDuration' => 'Days_7',
        'PaymentMethods' => 'PayPal',
        'PayPalEmailAddress' => 'your-paypal@example.com',
        'ShippingDetails' => [
            'ShippingType' => 'Flat',
            'ShippingServiceOptions' => [
                'ShippingService' => 'USPSPriority',
                'ShippingServiceCost' => 5.00,
            ],
        ],
        'ReturnPolicy' => [
            'ReturnsAcceptedOption' => 'ReturnsAccepted',
            'RefundOption' => 'MoneyBack',
            'ReturnWithinOption' => 'Days_30',
            'ShippingCostPaidByOption' => 'Buyer',
        ],
    ];

    $response = Ebay::trading()->addFixedPriceItem($listingData);
    
    if (isset($response['ItemID'])) {
        echo "Listing created successfully!\n";
        echo "Item ID: " . $response['ItemID'] . "\n";
        echo "View it at: " . $response['ListingDetails']['ViewItemURL'] . "\n";
    } else {
        echo "Failed to create listing\n";
        print_r($response);
    }

} catch (\Exception $e) {
    echo "Failed to create listing: " . $e->getMessage();
}
```

## Step 7: Commerce API Example

```php
<?php
// Use Commerce API for modern features
try {
    // Get inventory items
    $inventory = Ebay::commerce()->getInventoryItems();
    
    foreach ($inventory['inventoryItems'] as $item) {
        echo "SKU: " . $item['sku'] . "\n";
        echo "Quantity: " . $item['availability']['shipToLocationAvailability']['quantity'] . "\n";
        echo "Price: $" . $item['price']['value'] . "\n";
        echo "---\n";
    }

    // Update inventory
    $sku = 'TEST-PRODUCT-001';
    $updateData = [
        'availability' => [
            'shipToLocationAvailability' => [
                'quantity' => 10
            ]
        ]
    ];
    
    $result = Ebay::commerce()->createOrReplaceInventoryItem($sku, $updateData);
    echo "Inventory updated for SKU: " . $sku . "\n";

} catch (\Exception $e) {
    echo "Commerce API error: " . $e->getMessage();
}
```

## Step 8: Error Handling

```php
<?php
use Tigusigalpa\Ebay\Exceptions\{
    EbayApiException,
    AuthenticationException,
    InvalidConfigurationException
};

try {
    $orders = Ebay::trading()->getOrders();
} catch (AuthenticationException $e) {
    // Handle authentication issues
    echo "Authentication failed: " . $e->getMessage();
    echo "Error Code: " . $e->getErrorCode();
    
    // Possibly redirect to re-authentication
    return redirect('/ebay/authorize');
    
} catch (EbayApiException $e) {
    // Handle API-specific errors
    echo "API Error: " . $e->getMessage();
    
    foreach ($e->getErrors() as $error) {
        echo "Error " . $error['code'] . ": " . $error['message'] . "\n";
    }
    
} catch (InvalidConfigurationException $e) {
    // Handle configuration issues
    echo "Configuration error: " . $e->getMessage();
    
} catch (\Exception $e) {
    // Handle other errors
    echo "Unexpected error: " . $e->getMessage();
}
```

## Step 9: Testing Your Setup

### Complete Test Script

```php
<?php
// test-ebay.php
require_once 'vendor/autoload.php';

use Tigusigalpa\Ebay\Ebay;
use Tigusigalpa\Ebay\Enums\Site;

echo "Testing eBay PHP/Laravel SDK\n";
echo "=============================\n\n";

// Test 1: Connection
echo "1. Testing connection...\n";
$ebay = new Ebay([
    'environment' => 'sandbox',
    'sandbox' => [
        'app_id' => 'your-sandbox-app-id',
        'cert_id' => 'your-sandbox-cert-id',
        'dev_id' => 'your-sandbox-dev-id',
        'runame' => 'your-sandbox-runame',
    ],
    'site' => Site::US,
]);

try {
    $ping = $ebay->ping();
    echo "✓ Connection successful: " . $ping['message'] . "\n";
} catch (\Exception $e) {
    echo "✗ Connection failed: " . $e->getMessage() . "\n";
    exit(1);
}

// Test 2: Public API (no auth required)
echo "\n2. Testing public API...\n";
try {
    $categories = $ebay->trading()->getCategories(['LevelLimit' => 1]);
    echo "✓ Retrieved " . count($categories['CategoryArray']['Category']) . " categories\n";
} catch (\Exception $e) {
    echo "✗ Public API failed: " . $e->getMessage() . "\n";
}

// Test 3: Site Enum
echo "\n3. Testing site enums...\n";
try {
    $site = Site::US;
    echo "✓ Site: " . $site->title() . "\n";
    echo "✓ Currency: " . $site->currency()->symbol() . "\n";
    echo "✓ URL: " . $site->url() . "\n";
} catch (\Exception $e) {
    echo "✗ Enum test failed: " . $e->getMessage() . "\n";
}

echo "\nAll basic tests completed!\n";
echo "Next: Set up OAuth authentication for full API access.\n";
```

Run the test:

```bash
php test-ebay.php
```

## Next Steps

Congratulations! You've successfully:

✅ Installed the eBay PHP/Laravel SDK  
✅ Configured API credentials  
✅ Made your first API calls  
✅ Understood basic error handling  
✅ Tested your setup  

Continue your journey:

1. [Learn OAuth 2.0 Authentication](05-OAuth-2.0-Authentication.md)
2. [Explore Trading API operations](07-Trading-API-Overview.md)
3. [Discover Commerce API features](08-Commerce-API-Overview.md)
4. [Build real-world applications](30-E-commerce-Platform-Integration.md)

## Troubleshooting

### Common Issues

**"Invalid application" error**
- Check your App ID and environment settings
- Ensure you're using sandbox credentials for testing

**"User consent required" error**
- Complete the OAuth flow before making authenticated calls
- Check your redirect URI configuration

**Rate limit exceeded**
- Implement caching for frequently accessed data
- Use batch operations when possible

### Get Help

- [FAQ](35-FAQ.md)
- [Common Errors](36-Common-Error-Scenarios.md)
- [GitHub Issues](https://github.com/tigusigalpa/ebay-php/issues)
