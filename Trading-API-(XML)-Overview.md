## Overview

The eBay Trading API is eBay's original API that uses XML-based requests and responses. It provides comprehensive functionality for managing listings, orders, inventory, and account operations. Despite being older, it remains essential for many eBay operations not yet available in the newer REST APIs.

## When to Use Trading API

### Use Trading API for:
- **Creating and managing listings** (AddItem, AddFixedPriceItem, ReviseItem)
- **Order management** (GetOrders, GetOrderDetails)
- **Category browsing** (GetCategories, GetCategorySpecifics)
- **Account information** (GetAccount, GetMyeBaySelling)
- **Relisting and ending items** (RelistItem, EndItem)
- **Feedback management** (LeaveFeedback, GetFeedback)

### Use Commerce API instead for:
- **Modern inventory management**
- **Fulfillment operations**
- **Catalog and taxonomy operations**
- **Translation services**

## API Architecture

### Request/Response Format

```xml
<!-- Request Example -->
<?xml version="1.0" encoding="utf-8"?>
<GetOrdersRequest xmlns="urn:ebay:apis:eBLBaseComponents">
  <RequesterCredentials>
    <eBayAuthToken>YOUR_AUTH_TOKEN</eBayAuthToken>
  </RequesterCredentials>
  <CreateTimeFrom>2024-01-01T00:00:00.000Z</CreateTimeFrom>
  <CreateTimeTo>2024-01-31T23:59:59.999Z</CreateTimeFrom>
  <OrderStatus>Active</OrderStatus>
</GetOrdersRequest>

<!-- Response Example -->
<?xml version="1.0" encoding="utf-8"?>
<GetOrdersResponse xmlns="urn:ebay:apis:eBLBaseComponents">
  <Timestamp>2024-01-15T10:30:45.000Z</Timestamp>
  <Ack>Success</Ack>
  <Version>967</Version>
  <OrderArray>
    <Order>
      <OrderID>123456789</OrderID>
      <OrderStatus>Active</OrderStatus>
      <!-- ... more order data ... -->
    </Order>
  </OrderArray>
</GetOrdersResponse>
```

### SDK Implementation

The SDK handles XML serialization/deserialization automatically:

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

// Simple API call - SDK handles XML internally
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => '2024-01-01T00:00:00.000Z',
    'CreateTimeTo' => '2024-01-31T23:59:59.999Z',
    'OrderStatus' => 'Active',
]);

// Access response data as array
foreach ($orders['OrderArray']['Order'] as $order) {
    echo "Order ID: " . $order['OrderID'] . "\n";
}
```

## Core Trading API Operations

### 1. Order Management

#### GetOrders

Retrieves orders based on various criteria:

```php
<?php
// Basic order retrieval
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => now()->subDays(30)->toIso8601String(),
    'CreateTimeTo' => now()->toIso8601String(),
    'OrderStatus' => 'Active',
]);

// Advanced filtering
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => '2024-01-01T00:00:00.000Z',
    'CreateTimeTo' => '2024-01-31T23:59:59.999Z',
    'OrderStatus' => 'All', // Active, Completed, All
    'ListingType' => 'FixedPriceItem', // Auction, FixedPriceItem, All
    'PaginationResult' => [
        'TotalNumberOfPages' => 1,
        'TotalNumberOfEntries' => 100,
    ],
    'Pagination' => [
        'EntriesPerPage' => 100,
        'PageNumber' => 1,
    ],
]);
```

#### GetOrderDetails

Get detailed information for a specific order:

```php
<?php
$orderDetails = Ebay::trading()->getOrderDetails([
    'OrderID' => '123456789',
    'FieldSelector' => 'OrderID,OrderStatus,BuyerUserID,Total', // Optional field selection
]);
```

### 2. Item Management

#### AddFixedPriceItem

Create a new fixed-price listing:

```php
<?php
$listingData = [
    'Title' => 'Professional Wireless Headphones',
    'Description' => '<h1>Premium Quality Wireless Headphones</h1><p>Features: Noise cancellation, 30-hour battery life, premium sound quality.</p>',
    'PrimaryCategory' => ['CategoryID' => '175673'], // Video Games & Consoles
    'StartPrice' => 149.99,
    'Quantity' => 10,
    'Currency' => 'USD',
    'Country' => 'US',
    'Location' => 'New York, NY',
    'DispatchTimeMax' => 3,
    'ListingDuration' => 'Days_30',
    'PaymentMethods' => 'PayPal',
    'PayPalEmailAddress' => 'seller@example.com',
    
    // Shipping details
    'ShippingDetails' => [
        'ShippingType' => 'Flat',
        'ShippingServiceOptions' => [
            [
                'ShippingService' => 'USPSPriority',
                'ShippingServiceCost' => 9.99,
                'ShippingServicePriority' => 1,
            ],
        ],
    ],
    
    // Return policy
    'ReturnPolicy' => [
        'ReturnsAcceptedOption' => 'ReturnsAccepted',
        'RefundOption' => 'MoneyBack',
        'ReturnWithinOption' => 'Days_30',
        'ShippingCostPaidByOption' => 'Buyer',
        'RestockingFeeValue' => 'NoRestockingFee',
    ],
    
    // Item specifics
    'ItemSpecifics' => [
        'NameValueList' => [
            ['Name' => 'Brand', 'Value' => 'PremiumAudio'],
            ['Name' => 'Model', 'Value' => 'WH-1000XM5'],
            ['Name' => 'Color', 'Value' => 'Black'],
            ['Name' => 'Connectivity', 'Value' => 'Wireless'],
        ],
    ],
];

$response = Ebay::trading()->addFixedPriceItem($listingData);

if ($response['Ack'] === 'Success') {
    echo "Listing created successfully!\n";
    echo "Item ID: " . $response['ItemID'] . "\n";
    echo "View URL: " . $response['ListingDetails']['ViewItemURL'] . "\n";
} else {
    echo "Listing failed: " . $response['Errors']['LongMessage'] . "\n";
}
```

#### ReviseItem

Update an existing listing:

```php
<?php
$revisionData = [
    'ItemID' => '123456789',
    'Title' => 'Updated: Professional Wireless Headphones - New Price!',
    'StartPrice' => 129.99, // Price reduction
    'Description' => '<h1>Updated Description</h1><p>Now with improved features!</p>',
];

$response = Ebay::trading()->reviseItem($revisionData);

if ($response['Ack'] === 'Success') {
    echo "Item updated successfully!\n";
} else {
    echo "Update failed: " . $response['Errors']['LongMessage'] . "\n";
}
```

#### EndItem

End a listing early:

```php
<?php
$response = Ebay::trading()->endItem([
    'ItemID' => '123456789',
    'EndingReason' => 'NotAvailable', // NotAvailable, LostOrBroken, Other
]);

if ($response['Ack'] === 'Success') {
    echo "Item ended successfully!\n";
}
```

### 3. Category Management

#### GetCategories

Browse category hierarchy:

```php
<?php
// Get top-level categories
$categories = Ebay::trading()->getCategories([
    'CategorySiteID' => 0, // 0 = US site
    'LevelLimit' => 1, // Only top-level categories
]);

// Get full category tree
$fullCategories = Ebay::trading()->getCategories([
    'CategorySiteID' => 0,
    'LevelLimit' => 4, // Up to 4 levels deep
]);

foreach ($categories['CategoryArray']['Category'] as $category) {
    echo "Category ID: " . $category['CategoryID'] . "\n";
    echo "Name: " . $category['CategoryName'] . "\n";
    echo "Level: " . $category['CategoryLevel'] . "\n";
    
    if (isset($category['CategoryParentID'])) {
        echo "Parent ID: " . $category['CategoryParentID'][0] . "\n";
    }
    echo "---\n";
}
```

#### GetCategorySpecifics

Get required and recommended item specifics for a category:

```php
<?php
$specifics = Ebay::trading()->getCategorySpecifics([
    'CategoryID' => '175673', // Video Games
    'MaxValuesPerName' => 10,
]);

foreach ($specifics['Recommendations']['NameRecommendation'] as $specific) {
    echo "Name: " . specific['Name'] . "\n";
    echo "Required: " . (specific['MinValues'] > 0 ? 'Yes' : 'No') . "\n";
    
    if (isset($specific['ValueRecommendation'])) {
        echo "Suggested values:\n";
        foreach (specific['ValueRecommendation'] as $value) {
            echo "  - " . $value['Value'] . "\n";
        }
    }
    echo "---\n";
}
```

### 4. Account Management

#### GetAccount

Get account information and balances:

```php
<?php
$accountInfo = Ebay::trading()->getAccount([
    'AccountHistorySelection' => 'LastInvoice', // LastInvoice, SpecifiedInvoice, BetweenDates
    'InvoiceDate' => '2024-01-15T00:00:00.000Z',
]);

echo "Account ID: " . $accountInfo['AccountID'] . "\n";
echo "Account Status: " . $accountInfo['AccountStatus'] . "\n";
echo "Current Balance: $" . $accountInfo['CurrentBalance']['#text'] . "\n";
```

#### GetMyeBaySelling

Get comprehensive selling information:

```php
<?php
$sellingInfo = Ebay::trading()->getMyeBaySelling([
    'ActiveList' => [
        'Include' => true,
        'ListingType' => 'FixedPriceItem',
        'Pagination' => [
            'EntriesPerPage' => 100,
            'PageNumber' => 1,
        ],
    ],
    'SoldList' => [
        'Include' => true,
        'DurationInDays' => 30,
    ],
    'UnsoldList' => [
        'Include' => true,
        'DurationInDays' => 30,
    ],
]);

// Process active listings
if (isset($sellingInfo['ActiveList']['ItemArray']['Item'])) {
    foreach ($sellingInfo['ActiveList']['ItemArray']['Item'] as $item) {
        echo "Item ID: " . $item['ItemID'] . "\n";
        echo "Title: " . $item['Title'] . "\n";
        echo "Price: $" . $item['SellingStatus']['CurrentPrice']['#text'] . "\n";
        echo "Quantity: " . $item['Quantity'] . "\n";
        echo "---\n";
    }
}
```

## Error Handling

### Error Response Structure

```php
<?php
try {
    $response = Ebay::trading()->addFixedPriceItem($listingData);
} catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
    echo "API Error: " . $e->getMessage() . "\n";
    
    // Get detailed error information
    foreach ($e->getErrors() as $error) {
        echo "Error Code: " . $error['Code'] . "\n";
        echo "Severity: " . $error['SeverityCode'] . "\n";
        echo "Message: " . $error['LongMessage'] . "\n";
        
        if (isset($error['ErrorParameters'])) {
            echo "Parameters: " . implode(', ', $error['ErrorParameters']) . "\n";
        }
    }
}
```

### Common Error Codes

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| 21917084 | Invalid category | Category ID doesn't exist or not allowed |
| 21916549 | Item specifics missing | Required item specifics not provided |
| 21919153 | Invalid price | Price below minimum or above maximum |
| 21918883 | Duplicate listing | Same item already listed |
| 519 | Authentication failed | Invalid or expired auth token |

## Best Practices

### 1. Request Optimization

```php
<?php
// Use field selection to reduce response size
$orderDetails = Ebay::trading()->getOrderDetails([
    'OrderID' => '123456789',
    'FieldSelector' => 'OrderID,OrderStatus,Total,PaymentHoldStatus',
]);

// Use pagination for large result sets
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => '2024-01-01T00:00:00.000Z',
    'Pagination' => [
        'EntriesPerPage' => 100,
        'PageNumber' => 1,
    ],
]);
```

### 2. Batch Operations

```php
<?php
// Process multiple items efficiently
$itemIds = ['123456789', '987654321', '456789123'];
$items = [];

foreach ($itemIds as $itemId) {
    try {
        $item = Ebay::trading()->getItem(['ItemID' => $itemId]);
        $items[] = $item;
        
        // Add small delay to respect rate limits
        usleep(100000); // 0.1 second
        
    } catch (\Exception $e) {
        echo "Failed to get item {$itemId}: " . $e->getMessage() . "\n";
    }
}
```

### 3. Data Validation

```php
<?php
// Validate data before API calls
function validateListingData(array $data): array
{
    $errors = [];
    
    if (empty($data['Title']) || strlen($data['Title']) > 80) {
        $errors[] = 'Title must be between 1 and 80 characters';
    }
    
    if (!isset($data['StartPrice']) || $data['StartPrice'] <= 0) {
        $errors[] = 'Start price must be greater than 0';
    }
    
    if (!isset($data['Quantity']) || $data['Quantity'] <= 0) {
        $errors[] = 'Quantity must be greater than 0';
    }
    
    return $errors;
}

$validationErrors = validateListingData($listingData);
if (!empty($validationErrors)) {
    throw new \InvalidArgumentException('Validation failed: ' . implode(', ', $validationErrors));
}
```

## Rate Limits and Throttling

### Understanding Rate Limits

- **Free accounts**: 5,000 API calls per day
- **Store subscribers**: 1,000,000 API calls per day
- **Enterprise**: Custom limits

### Implementing Rate Limiting

```php
<?php
// Simple rate limiting implementation
class EbayRateLimiter
{
    private $lastCallTime = 0;
    private $minInterval = 200; // 200ms between calls (5 calls per second)
    
    public function waitIfNeeded(): void
    {
        $now = microtime(true);
        $timeSinceLastCall = ($now - $this->lastCallTime) * 1000;
        
        if ($timeSinceLastCall < $this->minInterval) {
            $sleepTime = $this->minInterval - $timeSinceLastCall;
            usleep($sleepTime * 1000);
        }
        
        $this->lastCallTime = microtime(true);
    }
}

// Usage
$rateLimiter = new EbayRateLimiter();

foreach ($itemIds as $itemId) {
    $rateLimiter->waitIfNeeded();
    $item = Ebay::trading()->getItem(['ItemID' => $itemId]);
}
```

## Next Steps

After mastering Trading API basics:

1. [Learn Commerce API features](Commerce-API-(REST)-Overview)
2. [Compare API approaches](Trading-API-vs-Commerce-API-Comparison)
3. [Implement error handling](09-Exception-Handling.md)
4. [Build real-world applications](30-E-commerce-Platform-Integration.md)

## Additional Resources

- [eBay Trading API Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/index.html)
- [API Call Limits](https://developer.ebay.com/support/api-call-limits)
- [Error Messages Reference](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/Errors/errormessages.htm)
