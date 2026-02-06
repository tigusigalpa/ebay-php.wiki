## Overview

The eBay Commerce API is eBay's modern RESTful API that provides access to catalog, inventory, fulfillment, and other e-commerce capabilities. It uses JSON for requests and responses, follows REST principles, and is designed for modern application development.

## When to Use Commerce API

### Use Commerce API for:
- **Inventory management** (Create, update, delete inventory items)
- **Order fulfillment** (Get fulfillment orders, update shipping)
- **Catalog operations** (Browse categories, get product details)
- **Translation services** (Translate titles and descriptions)
- **Taxonomy and item aspects** (Get category-specific requirements)
- **Multi-channel inventory** (Sync across platforms)

### Use Trading API instead for:
- **Creating listings** (AddItem, AddFixedPriceItem)
- **Order management** (GetOrders, GetOrderDetails)
- **Account information** (GetAccount, GetMyeBaySelling)

## API Architecture

### RESTful Design

```http
GET https://api.ebay.com/sell/inventory/v1/inventory_item
POST https://api.ebay.com/sell/inventory/v1/inventory_item
PUT https://api.ebay.com/sell/inventory/v1/inventory_item/{sku}

GET https://api.ebay.com/sell/fulfillment/v1/order
POST https://api.ebay.com/sell/fulfillment/v1/order/{orderId}/shipping_fulfillment
```

### JSON Request/Response Format

```json
// Request Example
{
  "availability": {
    "shipToLocationAvailability": {
      "quantity": 10
    }
  },
  "condition": "NEW",
  "product": {
    "title": "Wireless Headphones",
    "description": "Premium quality wireless headphones",
    "aspects": {
      "Brand": ["PremiumAudio"],
      "Model": ["WH-1000XM5"],
      "Color": ["Black"]
    },
    "imageUrls": [
      "https://example.com/image1.jpg"
    ]
  },
  "price": {
    "value": "149.99",
    "currency": "USD"
  }
}

// Response Example
{
  "sku": "WH-1000XM5-BLK",
  "availability": {
    "shipToLocationAvailability": {
      "quantity": 10
    }
  },
  "condition": "NEW",
  "product": {
    "title": "Wireless Headphones",
    "ean": ["4567890123456"],
    "imageUrls": [
      "https://example.com/image1.jpg"
    ]
  },
  "price": {
    "value": "149.99",
    "currency": "USD"
  }
}
```

### SDK Implementation

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

// Create inventory item
$inventoryItem = [
    'availability' => [
        'shipToLocationAvailability' => [
            'quantity' => 10
        ]
    ],
    'condition' => 'NEW',
    'product' => [
        'title' => 'Wireless Headphones',
        'description' => 'Premium quality wireless headphones',
        'aspects' => [
            'Brand' => ['PremiumAudio'],
            'Model' => ['WH-1000XM5'],
            'Color' => ['Black']
        ],
        'imageUrls' => [
            'https://example.com/image1.jpg'
        ]
    ],
    'price' => [
        'value' => '149.99',
        'currency' => 'USD'
    ]
];

$response = Ebay::commerce()->createOrReplaceInventoryItem('WH-1000XM5-BLK', $inventoryItem);
```

## Core Commerce API Operations

### 1. Inventory Management

#### Create or Replace Inventory Item

```php
<?php
$sku = 'PREMIUM-WH-1000XM5-BLK';
$inventoryData = [
    'availability' => [
        'shipToLocationAvailability' => [
            'quantity' => 25,
            'distributionCenters' => [
                [
                    'locationId' => 'US_CENTER',
                    'quantity' => 15
                ],
                [
                    'locationId' => 'EU_CENTER', 
                    'quantity' => 10
                ]
            ]
        ]
    ],
    'condition' => 'NEW',
    'product' => [
        'title' => 'Premium Wireless Headphones - Noise Cancelling',
        'description' => 'Experience premium sound quality with active noise cancellation. Features include 30-hour battery life, comfortable padding, and superior sound isolation.',
        'brand' => 'PremiumAudio',
        'mpn' => 'WH-1000XM5-BLK',
        'aspects' => [
            'Brand' => ['PremiumAudio'],
            'Model' => ['WH-1000XM5'],
            'Color' => ['Black'],
            'Connectivity' => ['Wireless', 'Bluetooth'],
            'Features' => ['Noise Cancelling', 'Foldable', 'Voice Assistant']
        ],
        'imageUrls' => [
            'https://example.com/headphones-1.jpg',
            'https://example.com/headphones-2.jpg',
            'https://example.com/headphones-3.jpg'
        ],
        'productDetailsUrl' => 'https://example.com/product/wh-1000xm5'
    ],
    'price' => [
        'value' => '299.99',
        'currency' => 'USD'
    ],
    'shippingWeight' => [
        'value' => '0.5',
        'unit' => 'KG'
    ]
];

try {
    $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $inventoryData);
    echo "Inventory item created/updated successfully!\n";
    echo "SKU: " . $response['sku'] . "\n";
    echo "Quantity: " . $response['availability']['shipToLocationAvailability']['quantity'] . "\n";
} catch (\Exception $e) {
    echo "Failed to create inventory item: " . $e->getMessage() . "\n";
}
```

#### Get Inventory Item

```php
<?php
$sku = 'PREMIUM-WH-1000XM5-BLK';

try {
    $item = Ebay::commerce()->getInventoryItem($sku);
    
    echo "SKU: " . $item['sku'] . "\n";
    echo "Title: " . $item['product']['title'] . "\n";
    echo "Price: $" . $item['price']['value'] . "\n";
    echo "Quantity: " . $item['availability']['shipToLocationAvailability']['quantity'] . "\n";
    echo "Condition: " . $item['condition'] . "\n";
    
    // Display aspects
    if (isset($item['product']['aspects'])) {
        echo "Product Details:\n";
        foreach ($item['product']['aspects'] as $name => $values) {
            echo "  " . $name . ": " . implode(', ', $values) . "\n";
        }
    }
    
} catch (\Exception $e) {
    echo "Failed to get inventory item: " . $e->getMessage() . "\n";
}
```

#### Get Inventory Items (Bulk)

```php
<?php
// Get all inventory items
$inventoryItems = Ebay::commerce()->getInventoryItems([
    'limit' => 100,
    'offset' => 0
]);

foreach ($inventoryItems['inventoryItems'] as $item) {
    echo "SKU: " . $item['sku'] . "\n";
    echo "Title: " . $item['product']['title'] . "\n";
    echo "Quantity: " . $item['availability']['shipToLocationAvailability']['quantity'] . "\n";
    echo "---\n";
}

// Filter by specific criteria
$filteredItems = Ebay::commerce()->getInventoryItems([
    'limit' => 50,
    'filter' => 'condition:{NEW}'
]);
```

#### Delete Inventory Item

```php
<?php
$sku = 'OLD-PRODUCT-123';

try {
    Ebay::commerce()->deleteInventoryItem($sku);
    echo "Inventory item deleted successfully!\n";
} catch (\Exception $e) {
    echo "Failed to delete inventory item: " . $e->getMessage() . "\n";
}
```

### 2. Order Fulfillment

#### Get Fulfillment Orders

```php
<?php
// Get all fulfillment orders
$orders = Ebay::commerce()->getFulfillmentOrders([
    'limit' => 50,
    'filter' => 'orderfulfillmentstatus:{NOT_STARTED|IN_PROGRESS}'
]);

foreach ($orders['orders'] as $order) {
    echo "Order ID: " . $order['orderId'] . "\n";
    echo "Customer: " . $order['buyerInfo']['buyerFirstName'] . " " . $order['buyerInfo']['buyerLastName'] . "\n";
    echo "Status: " . $order['orderFulfillmentStatus'] . "\n";
    echo "Total: $" . $order['pricingSummary']['total']['value'] . "\n";
    
    // Process line items
    foreach ($order['lineItems'] as $item) {
        echo "  Item: " . $item['title'] . "\n";
        echo "  Quantity: " . $item['quantity'] . "\n";
        echo "  SKU: " . $item['sku'] . "\n";
    }
    echo "---\n";
}
```

#### Create Shipping Fulfillment

```php
<?php
$orderId = '12345678';
$lineItemId = '987654321';

$fulfillmentData = [
    'lineItems' => [
        [
            'lineItemId' => $lineItemId,
            'quantity' => 1
        ]
    ],
    'shippedDate' => now()->toISOString(),
    'shippingCarrierCode' => 'USPS',
    'trackingNumber' => '9400111101234567890123',
    'shippingMethod' => 'USPS_PRIORITY'
];

try {
    $fulfillment = Ebay::commerce()->createShippingFulfillment($orderId, $fulfillmentData);
    echo "Shipping fulfillment created successfully!\n";
    echo "Fulfillment ID: " . $fulfillment['fulfillmentId'] . "\n";
} catch (\Exception $e) {
    echo "Failed to create shipping fulfillment: " . $e->getMessage() . "\n";
}
```

### 3. Catalog and Taxonomy

#### Get Item Aspects for Category

```php
<?php
$categoryId = '175673'; // Video Games category
$marketplaceId = 'EBAY_US';

try {
    $aspects = Ebay::commerce()->getItemAspectsForCategory($marketplaceId, $categoryId);
    
    foreach ($aspects['aspects'] as $aspect) {
        echo "Aspect Name: " . $aspect['localizedAspectName'] . "\n";
        echo "Required: " . ($aspect['required'] ? 'Yes' : 'No') . "\n";
        echo "DataType: " . $aspect['dataType'] . "\n";
        
        if (isset($aspect['aspectValues'])) {
            echo "Possible Values:\n";
            foreach ($aspect['aspectValues'] as $value) {
                echo "  - " . $value['localizedValue'] . "\n";
            }
        }
        echo "---\n";
    }
} catch (\Exception $e) {
    echo "Failed to get item aspects: " . $e->getMessage() . "\n";
}
```

#### Browse Category Tree

```php
<?php
$marketplaceId = 'EBAY_US';

try {
    // Get default category tree
    $categoryTree = Ebay::commerce()->getCategoryTree($marketplaceId);
    echo "Category Tree ID: " . $categoryTree['categoryTreeId'] . "\n";
    echo "Root Category: " . $categoryTree['rootCategoryNode']['category']['categoryId'] . "\n";
    
    // Get specific category subtree
    $subtree = Ebay::commerce()->getCategorySubtree($marketplaceId, '175673');
    
    foreach ($subtree['categoryNode']['childCategoryTreeNodes'] as $childNode) {
        echo "Subcategory: " . $childNode['category']['categoryId'] . "\n";
        echo "Name: " . $childNode['category']['categoryName'] . "\n";
        echo "Leaf: " . ($childNode['category']['leafCategoryTreeNode'] ? 'Yes' : 'No') . "\n";
    }
    
} catch (\Exception $e) {
    echo "Failed to browse categories: " . $e->getMessage() . "\n";
}
```

### 4. Translation Services

#### Translate Item Information

```php
<?php
// Translate product title
$titleTranslation = Ebay::commerce()->translate(
    text: 'Premium Wireless Headphones with Noise Cancellation',
    fromLanguage: 'en',
    toLanguage: 'de',
    context: 'ITEM_TITLE'
);

echo "Original: Premium Wireless Headphones with Noise Cancellation\n";
echo "German: " . $titleTranslation['translation'] . "\n";

// Translate item description
$descriptionTranslation = Ebay::commerce()->translate(
    text: 'Experience premium sound quality with active noise cancellation. Features include 30-hour battery life.',
    fromLanguage: 'en',
    toLanguage: 'fr',
    context: 'ITEM_DESCRIPTION'
);

echo "French Description: " . $descriptionTranslation['translation'] . "\n";
```

#### Batch Translation

```php
<?php
$textsToTranslate = [
    [
        'text' => 'Brand New Wireless Headphones',
        'context' => 'ITEM_TITLE'
    ],
    [
        'text' => 'High-quality audio with noise cancellation',
        'context' => 'ITEM_DESCRIPTION'
    ],
    [
        'text' => '30-day money back guarantee',
        'context' => 'ITEM_DESCRIPTION'
    ]
];

foreach ($textsToTranslate as $textData) {
    $translation = Ebay::commerce()->translate(
        text: $textData['text'],
        fromLanguage: 'en',
        toLanguage: 'es',
        context: $textData['context']
    );
    
    echo "Original: " . $textData['text'] . "\n";
    echo "Spanish: " . $translation['translation'] . "\n";
    echo "---\n";
}
```

## Error Handling

### REST API Error Format

```php
<?php
try {
    $response = Ebay::commerce()->getInventoryItem('INVALID-SKU');
} catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
    echo "HTTP Status: " . $e->getHttpCode() . "\n";
    echo "Error Code: " . $e->getErrorCode() . "\n";
    echo "Message: " . $e->getMessage() . "\n";
    
    // REST API errors often include detailed error objects
    $errorResponse = $e->getResponse();
    if (isset($errorResponse['errors'])) {
        foreach ($errorResponse['errors'] as $error) {
            echo "Error ID: " . $error['errorId'] . "\n";
            echo "Domain: " . $error['domain'] . "\n";
            echo "Long Message: " . $error['longMessage'] . "\n";
        }
    }
}
```

### Common REST API Errors

| HTTP Status | Error Code | Description | Common Cause |
|-------------|------------|-------------|--------------|
| 400 | 25402 | Invalid request body | Malformed JSON or missing required fields |
| 404 | 25003 | Resource not found | Invalid SKU or order ID |
| 409 | 25401 | Conflict | Duplicate SKU or version conflict |
| 422 | 25405 | Unprocessable entity | Invalid data values |

## Best Practices

### 1. Efficient Inventory Management

```php
<?php
// Use bulk operations for multiple items
function bulkUpdateInventory(array $updates): array
{
    $results = [];
    
    foreach ($updates as $sku => $data) {
        try {
            $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $data);
            $results[$sku] = ['success' => true, 'data' => $response];
        } catch (\Exception $e) {
            $results[$sku] = ['success' => false, 'error' => $e->getMessage()];
        }
        
        // Respect rate limits
        usleep(100000); // 0.1 second delay
    }
    
    return $results;
}

// Usage
$updates = [
    'SKU-001' => ['availability' => ['shipToLocationAvailability' => ['quantity' => 50]]],
    'SKU-002' => ['availability' => ['shipToLocationAvailability' => ['quantity' => 25]]],
    'SKU-003' => ['price' => ['value' => '99.99', 'currency' => 'USD']],
];

$results = bulkUpdateInventory($updates);
```

### 2. Pagination Handling

```php
<?php
function getAllInventoryItems(): array
{
    $allItems = [];
    $limit = 100;
    $offset = 0;
    
    do {
        $response = Ebay::commerce()->getInventoryItems([
            'limit' => $limit,
            'offset' => $offset
        ]);
        
        $allItems = array_merge($allItems, $response['inventoryItems']);
        $offset += $limit;
        
        // Check if there are more items
        $hasMore = isset($response['total']) && ($offset < $response['total']);
        
    } while ($hasMore);
    
    return $allItems;
}

$inventory = getAllInventoryItems();
echo "Total inventory items: " . count($inventory) . "\n";
```

### 3. Data Validation

```php
<?php
function validateInventoryItem(array $data): array
{
    $errors = [];
    
    // Validate required fields
    if (!isset($data['product']['title']) || strlen($data['product']['title']) > 80) {
        $errors[] = 'Title must be between 1 and 80 characters';
    }
    
    if (!isset($data['price']['value']) || $data['price']['value'] <= 0) {
        $errors[] = 'Price must be greater than 0';
    }
    
    if (!isset($data['availability']['shipToLocationAvailability']['quantity']) || 
        $data['availability']['shipToLocationAvailability']['quantity'] < 0) {
        $errors[] = 'Quantity must be 0 or greater';
    }
    
    // Validate condition
    $validConditions = ['NEW', 'LIKE_NEW', 'VERY_GOOD', 'GOOD', 'ACCEPTABLE'];
    if (isset($data['condition']) && !in_array($data['condition'], $validConditions)) {
        $errors[] = 'Invalid condition value';
    }
    
    return $errors;
}

$validationErrors = validateInventoryItem($inventoryData);
if (!empty($validationErrors)) {
    throw new \InvalidArgumentException('Validation failed: ' . implode(', ', $validationErrors));
}
```

## Rate Limits and Performance

### Understanding REST API Limits

- **Inventory API**: 1,000 calls per hour per application
- **Fulfillment API**: 1,000 calls per hour per application
- **Catalog API**: 5,000 calls per hour per application
- **Translation API**: 10,000 calls per hour per application

### Implementing Exponential Backoff

```php
<?php
class EbayCommerceRateLimiter
{
    private $lastCalls = [];
    private $rateLimits = [
        'inventory' => ['calls' => 1000, 'period' => 3600], // 1000 calls per hour
        'fulfillment' => ['calls' => 1000, 'period' => 3600],
        'catalog' => ['calls' => 5000, 'period' => 3600],
        'translation' => ['calls' => 10000, 'period' => 3600],
    ];
    
    public function waitForSlot(string $apiType): void
    {
        $now = time();
        $limits = $this->rateLimits[$apiType] ?? $this->rateLimits['inventory'];
        
        // Clean old calls
        $this->lastCalls[$apiType] = array_filter(
            $this->lastCalls[$apiType] ?? [],
            fn($time) => $now - $time < $limits['period']
        );
        
        // Check if we're at the limit
        if (count($this->lastCalls[$apiType]) >= $limits['calls']) {
            $oldestCall = min($this->lastCalls[$apiType]);
            $waitTime = $limits['period'] - ($now - $oldestCall);
            
            if ($waitTime > 0) {
                echo "Rate limit reached, waiting {$waitTime} seconds...\n";
                sleep($waitTime);
            }
        }
        
        // Record this call
        $this->lastCalls[$apiType][] = $now;
    }
}

// Usage
$rateLimiter = new EbayCommerceRateLimiter();

$rateLimiter->waitForSlot('inventory');
$response = Ebay::commerce()->getInventoryItems();
```

## Next Steps

After mastering Commerce API basics:

1. [Compare Trading vs Commerce APIs](09-API-Comparison.md)
2. [Implement error handling](09-Exception-Handling.md)
3. [Build inventory management systems](15-Commerce-Inventory-API.md)
4. [Create fulfillment workflows](16-Order-Fulfillment.md)

## Additional Resources

- [Commerce API Documentation](https://developer.ebay.com/api-docs/commerce/static/overview.html)
- [Inventory Management Guide](https://developer.ebay.com/api-docs/sell/inventory/static/overview.html)
- [Fulfillment API Guide](https://developer.ebay.com/api-docs/sell/fulfillment/static/overview.html)
