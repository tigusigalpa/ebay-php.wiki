## Overview

Creating and managing eBay listings is a core functionality for any eBay integration. This guide covers comprehensive listing operations using the Trading API, including creation, updates, variations, and best practices for successful listings.

## Listing Creation

### AddFixedPriceItem - Create Fixed Price Listings

The most common method for creating listings with fixed prices.

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

class ListingManager
{
    public function createFixedPriceListing(array $productData): array
    {
        $listingData = [
            'Title' => $productData['title'],
            'Description' => $this->formatDescription($productData),
            'PrimaryCategory' => ['CategoryID' => $productData['category_id']],
            'StartPrice' => $productData['price'],
            'Quantity' => $productData['quantity'],
            'Currency' => 'USD',
            'Country' => 'US',
            'Location' => $productData['location'],
            'DispatchTimeMax' => 3,
            'ListingDuration' => 'Days_30',
            'PaymentMethods' => 'PayPal',
            'PayPalEmailAddress' => $productData['paypal_email'],
            
            // Shipping details
            'ShippingDetails' => $this->buildShippingDetails($productData),
            
            // Return policy
            'ReturnPolicy' => $this->buildReturnPolicy(),
            
            // Item specifics
            'ItemSpecifics' => $this->buildItemSpecifics($productData),
            
            // Product identifiers
            'ProductListingDetails' => $this->buildProductDetails($productData),
        ];
        
        try {
            $response = Ebay::trading()->addFixedPriceItem($listingData);
            
            return [
                'success' => true,
                'item_id' => $response['ItemID'],
                'listing_url' => $response['ListingDetails']['ViewItemURL'] ?? null,
                'start_time' => $response['StartTime'] ?? null,
                'end_time' => $response['EndTime'] ?? null,
            ];
            
        } catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
                'error_code' => $e->getErrorCode(),
                'errors' => $e->getErrors(),
            ];
        }
    }
    
    private function formatDescription(array $productData): string
    {
        $description = "<h1>{$productData['title']}</h1>\n\n";
        
        if (!empty($productData['features'])) {
            $description .= "<h2>Features:</h2>\n<ul>\n";
            foreach ($productData['features'] as $feature) {
                $description .= "<li>" . htmlspecialchars($feature) . "</li>\n";
            }
            $description .= "</ul>\n\n";
        }
        
        if (!empty($productData['description'])) {
            $description .= "<h2>Description:</h2>\n";
            $description .= "<p>" . nl2br(htmlspecialchars($productData['description'])) . "</p>\n\n";
        }
        
        if (!empty($productData['images'])) {
            $description .= "<h2>Images:</h2>\n";
            foreach ($productData['images'] as $image) {
                $description .= "<img src=\"{$image}\" alt=\"Product Image\" style=\"max-width: 100%; height: auto;\">\n";
            }
        }
        
        return $description;
    }
    
    private function buildShippingDetails(array $productData): array
    {
        return [
            'ShippingType' => 'Flat',
            'ShippingServiceOptions' => [
                [
                    'ShippingService' => 'USPSPriority',
                    'ShippingServiceCost' => $productData['shipping_cost'] ?? 9.99,
                    'ShippingServicePriority' => 1,
                    'FreeShipping' => ($productData['free_shipping'] ?? false) ? true : false,
                ],
            ],
            'InternationalShippingServiceOption' => $this->buildInternationalShipping($productData),
        ];
    }
    
    private function buildReturnPolicy(): array
    {
        return [
            'ReturnsAcceptedOption' => 'ReturnsAccepted',
            'RefundOption' => 'MoneyBack',
            'ReturnWithinOption' => 'Days_30',
            'ShippingCostPaidByOption' => 'Buyer',
            'RestockingFeeValue' => 'NoRestockingFee',
            'Description' => '30-day money back guarantee. Item must be returned in original condition.',
        ];
    }
    
    private function buildItemSpecifics(array $productData): array
    {
        $specifics = [
            'NameValueList' => [],
        ];
        
        // Add brand if provided
        if (!empty($productData['brand'])) {
            $specifics['NameValueList'][] = [
                'Name' => 'Brand',
                'Value' => $productData['brand'],
            ];
        }
        
        // Add model if provided
        if (!empty($productData['model'])) {
            $specifics['NameValueList'][] = [
                'Name' => 'Model',
                'Value' => $productData['model'],
            ];
        }
        
        // Add condition
        $specifics['NameValueList'][] = [
            'Name' => 'Condition',
            'Value' => $productData['condition'] ?? 'New',
        ];
        
        // Add custom specifics
        if (!empty($productData['specifics'])) {
            foreach ($productData['specifics'] as $name => $value) {
                $specifics['NameValueList'][] = [
                    'Name' => $name,
                    'Value' => $value,
                ];
            }
        }
        
        return $specifics;
    }
    
    private function buildProductDetails(array $productData): array
    {
        $details = [];
        
        if (!empty($productData['isbn'])) {
            $details['ISBN'] = $productData['isbn'];
        }
        
        if (!empty($productData['upc'])) {
            $details['UPC'] = $productData['upc'];
        }
        
        if (!empty($productData['ean'])) {
            $details['EAN'] = $productData['ean'];
        }
        
        if (!empty($productData['mpn'])) {
            $details['MPN'] = $productData['mpn'];
        }
        
        return $details;
    }
}
```

### AddItem - Create Auction Listings

For auction-style listings with bidding.

```php
<?php
public function createAuctionListing(array $productData): array
{
    $listingData = [
        'Title' => $productData['title'],
        'Description' => $this->formatDescription($productData),
        'PrimaryCategory' => ['CategoryID' => $productData['category_id']],
        'StartPrice' => $productData['start_price'], // Starting bid
        'Quantity' => 1, // Auctions are typically single items
        'Currency' => 'USD',
        'Country' => 'US',
        'Location' => $productData['location'],
        'DispatchTimeMax' => 3,
        'ListingDuration' => 'Days_7', // Typical auction duration
        'PaymentMethods' => 'PayPal',
        'PayPalEmailAddress' => $productData['paypal_email'],
        
        // Auction-specific fields
        'ListingType' => 'Chinese', // Auction format
        'ReservePrice' => $productData['reserve_price'] ?? null, // Optional reserve price
        'BuyItNowPrice' => $productData['buy_it_now_price'] ?? null, // Optional Buy It Now
        
        // Common fields
        'ShippingDetails' => $this->buildShippingDetails($productData),
        'ReturnPolicy' => $this->buildReturnPolicy(),
        'ItemSpecifics' => $this->buildItemSpecifics($productData),
    ];
    
    try {
        $response = Ebay::trading()->addItem($listingData);
        
        return [
            'success' => true,
            'item_id' => $response['ItemID'],
            'listing_url' => $response['ListingDetails']['ViewItemURL'] ?? null,
            'start_time' => $response['StartTime'],
            'end_time' => $response['EndTime'],
        ];
        
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error' => $e->getMessage(),
        ];
    }
}
```

## Multi-Variation Listings

### AddFixedPriceItem with Variations

Create listings with multiple variations (size, color, etc.).

```php
<?php
class VariationListingManager
{
    public function createVariationListing(array $productData): array
    {
        $listingData = [
            'Title' => $productData['title'],
            'Description' => $this->formatDescription($productData),
            'PrimaryCategory' => ['CategoryID' => $productData['category_id']],
            'StartPrice' => $this->getLowestPrice($productData['variations']),
            'Quantity' => $this->getTotalQuantity($productData['variations']),
            'Currency' => 'USD',
            'Country' => 'US',
            'Location' => $productData['location'],
            'DispatchTimeMax' => 3,
            'ListingDuration' => 'Days_30',
            'PaymentMethods' => 'PayPal',
            'PayPalEmailAddress' => $productData['paypal_email'],
            
            // Variation-specific fields
            'Variations' => $this->buildVariations($productData['variations']),
            'VariationSpecificsSet' => $this->buildVariationSpecifics($productData['variations']),
            
            // Common fields
            'ShippingDetails' => $this->buildShippingDetails($productData),
            'ReturnPolicy' => $this->buildReturnPolicy(),
            'ItemSpecifics' => $this->buildBaseItemSpecifics($productData),
            
            // Pictures for variations
            'PictureDetails' => $this->buildVariationPictures($productData['variations']),
        ];
        
        try {
            $response = Ebay::trading()->addFixedPriceItem($listingData);
            
            return [
                'success' => true,
                'item_id' => $response['ItemID'],
                'listing_url' => $response['ListingDetails']['ViewItemURL'],
                'variations_count' => count($productData['variations']),
            ];
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
            ];
        }
    }
    
    private function buildVariations(array $variations): array
    {
        $variationData = ['Variation' => []];
        
        foreach ($variations as $variation) {
            $variationSpec = [
                'SKU' => $variation['sku'],
                'StartPrice' => $variation['price'],
                'Quantity' => $variation['quantity'],
                'VariationSpecifics' => [
                    'NameValueList' => [],
                ],
            ];
            
            // Add variation specifics (color, size, etc.)
            foreach ($variation['specifics'] as $name => $value) {
                $variationSpec['VariationSpecifics']['NameValueList'][] = [
                    'Name' => $name,
                    'Value' => $value,
                ];
            }
            
            // Add variation-specific pictures if provided
            if (!empty($variation['pictures'])) {
                $variationSpec['VariationPictureSet'] = [
                    'PictureURL' => $variation['pictures'],
                ];
            }
            
            $variationData['Variation'][] = $variationSpec;
        }
        
        return $variationData;
    }
    
    private function buildVariationSpecifics(array $variations): array
    {
        // Collect all possible values for each variation name
        $specificsSet = ['NameValueList' => []];
        $nameValues = [];
        
        foreach ($variations as $variation) {
            foreach ($variation['specifics'] as $name => $value) {
                if (!isset($nameValues[$name])) {
                    $nameValues[$name] = [];
                }
                
                if (!in_array($value, $nameValues[$name])) {
                    $nameValues[$name][] = $value;
                }
            }
        }
        
        // Build the specifics set
        foreach ($nameValues as $name => $values) {
            $specificsSet['NameValueList'][] = [
                'Name' => $name,
                'Value' => $values,
            ];
        }
        
        return $specificsSet;
    }
    
    private function getLowestPrice(array $variations): float
    {
        return min(array_column($variations, 'price'));
    }
    
    private function getTotalQuantity(array $variations): int
    {
        return array_sum(array_column($variations, 'quantity'));
    }
}
```

## Listing Updates and Management

### ReviseItem - Update Existing Listings

Modify existing listings without ending them.

```php
<?php
class ListingUpdater
{
    public function updateListing(string $itemId, array $updates): array
    {
        $revisionData = [
            'ItemID' => $itemId,
        ];
        
        // Only include fields that are being updated
        if (isset($updates['title'])) {
            $revisionData['Title'] = $updates['title'];
        }
        
        if (isset($updates['description'])) {
            $revisionData['Description'] = $updates['description'];
        }
        
        if (isset($updates['price'])) {
            $revisionData['StartPrice'] = $updates['price'];
        }
        
        if (isset($updates['quantity'])) {
            $revisionData['Quantity'] = $updates['quantity'];
        }
        
        if (isset($updates['item_specifics'])) {
            $revisionData['ItemSpecifics'] = $updates['item_specifics'];
        }
        
        try {
            $response = Ebay::trading()->reviseItem($revisionData);
            
            return [
                'success' => true,
                'item_id' => $response['ItemID'],
                'updated_fields' => array_keys($updates),
            ];
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
            ];
        }
    }
    
    public function updateListingPrice(string $itemId, float $newPrice): array
    {
        return $this->updateListing($itemId, ['price' => $newPrice]);
    }
    
    public function updateListingQuantity(string $itemId, int $newQuantity): array
    {
        return $this->updateListing($itemId, ['quantity' => $newQuantity]);
    }
    
    public function addMoreQuantity(string $itemId, int $additionalQuantity): array
    {
        // First get current listing to find current quantity
        try {
            $currentItem = Ebay::trading()->getItem(['ItemID' => $itemId]);
            $currentQuantity = (int) $currentItem['Item']['Quantity'];
            
            $newQuantity = $currentQuantity + $additionalQuantity;
            
            return $this->updateListingQuantity($itemId, $newQuantity);
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => 'Failed to get current listing: ' . $e->getMessage(),
            ];
        }
    }
}
```

### RelistItem - Relist Ended Listings

Relist items that have ended but still have inventory.

```php
<?php
public function relistListing(string $originalItemId, array $options = []): array
{
    $relistData = [
        'ItemID' => $originalItemId,
    ];
    
    // Optional modifications for relisting
    if (isset($options['title'])) {
        $relistData['Title'] = $options['title'];
    }
    
    if (isset($options['price'])) {
        $relistData['StartPrice'] = $options['price'];
    }
    
    if (isset($options['quantity'])) {
        $relistData['Quantity'] = $options['quantity'];
    }
    
    if (isset($options['duration'])) {
        $relistData['ListingDuration'] = $options['duration'];
    }
    
    try {
        $response = Ebay::trading()->relistItem($relistData);
        
        return [
            'success' => true,
            'new_item_id' => $response['ItemID'],
            'listing_url' => $response['ListingDetails']['ViewItemURL'],
            'start_time' => $response['StartTime'],
        ];
        
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error' => $e->getMessage(),
        ];
    }
}
```

### EndItem - End Listings Early

End active listings before their scheduled end time.

```php
<?php
public function endListing(string $itemId, string $reason = 'NotAvailable'): array
{
    $endData = [
        'ItemID' => $itemId,
        'EndingReason' => $reason, // NotAvailable, LostOrBroken, Other
    ];
    
    try {
        $response = Ebay::trading()->endItem($endData);
        
        return [
            'success' => true,
            'item_id' => $response['ItemID'],
            'end_time' => $response['EndTime'],
        ];
        
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error' => $e->getMessage(),
        ];
    }
}
```

## Listing Information and Status

### GetItem - Retrieve Listing Details

Get detailed information about a specific listing.

```php
<?php
public function getListingDetails(string $itemId): array
{
    try {
        $item = Ebay::trading()->getItem([
            'ItemID' => $itemId,
            'IncludeWatchCount' => true,
            'IncludeItemSpecifics' => true,
            'IncludeTaxTable' => false,
            'IncludeItemCompatibilityList' => true,
        ]);
        
        $itemData = $item['Item'];
        
        return [
            'item_id' => $itemData['ItemID'],
            'title' => $itemData['Title'],
            'price' => $itemData['SellingStatus']['CurrentPrice']['#text'],
            'quantity' => $itemData['Quantity'],
            'quantity_sold' => $itemData['SellingStatus']['QuantitySold'] ?? 0,
            'quantity_available' => $itemData['Quantity'] - ($itemData['SellingStatus']['QuantitySold'] ?? 0),
            'status' => $itemData['SellingStatus']['ListingStatus'],
            'start_time' => $itemData['ListingDetails']['StartTime'],
            'end_time' => $itemData['ListingDetails']['EndTime'],
            'view_item_url' => $itemData['ListingDetails']['ViewItemURL'],
            'watch_count' => $itemData['WatchCount'] ?? 0,
            'bid_count' => $itemData['SellingStatus']['BidCount'] ?? 0,
            'current_bid' => $itemData['SellingStatus']['CurrentPrice']['#text'],
            'item_specifics' => $this->parseItemSpecifics($itemData['ItemSpecifics'] ?? []),
            'images' => $this->parseItemImages($itemData['PictureDetails'] ?? []),
        ];
        
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error' => $e->getMessage(),
        ];
    }
}
```

### GetSellerList - Bulk Listing Retrieval

Get multiple listings for a seller.

```php
<?php
public function getSellerListings(array $options = []): array
{
    $request = [
        'GranularityLevel' => 'Coarse',
        'StartTimeFrom' => $options['start_time'] ?? now()->subDays(30)->toIso8601String(),
        'StartTimeTo' => $options['end_time'] ?? now()->toIso8601String(),
        'Pagination' => [
            'EntriesPerPage' => $options['per_page'] ?? 100,
            'PageNumber' => $options['page'] ?? 1,
        ],
    ];
    
    // Filter by listing status
    if (isset($options['status'])) {
        $request['ListingStatus'] = $options['status']; // Active, Ended, All
    }
    
    // Filter by listing type
    if (isset($options['listing_type'])) {
        $request['ListingType'] = $options['listing_type']; // Auction, FixedPriceItem, All
    }
    
    try {
        $response = Ebay::trading()->getSellerList($request);
        
        $listings = [];
        foreach ($response['ItemArray']['Item'] as $item) {
            $listings[] = [
                'item_id' => $item['ItemID'],
                'title' => $item['Title'],
                'price' => $item['SellingStatus']['CurrentPrice']['#text'],
                'quantity' => $item['Quantity'],
                'quantity_sold' => $item['SellingStatus']['QuantitySold'] ?? 0,
                'status' => $item['SellingStatus']['ListingStatus'],
                'start_time' => $item['ListingDetails']['StartTime'],
                'end_time' => $item['ListingDetails']['EndTime'],
                'view_item_url' => $item['ListingDetails']['ViewItemURL'],
            ];
        }
        
        return [
            'listings' => $listings,
            'total_pages' => $response['PaginationResult']['TotalNumberOfPages'],
            'total_entries' => $response['PaginationResult']['TotalNumberOfEntries'],
            'current_page' => $options['page'] ?? 1,
        ];
        
    } catch (\Exception $e) {
        return [
            'success' => false,
            'error' => $e->getMessage(),
        ];
    }
}
```

## Best Practices

### 1. Listing Validation

```php
<?php
class ListingValidator
{
    public function validateListingData(array $data): array
    {
        $errors = [];
        
        // Title validation
        if (empty($data['title'])) {
            $errors[] = 'Title is required';
        } elseif (strlen($data['title']) > 80) {
            $errors[] = 'Title must be 80 characters or less';
        }
        
        // Description validation
        if (empty($data['description'])) {
            $errors[] = 'Description is required';
        }
        
        // Category validation
        if (empty($data['category_id'])) {
            $errors[] = 'Category ID is required';
        }
        
        // Price validation
        if (!isset($data['price']) || $data['price'] <= 0) {
            $errors[] = 'Price must be greater than 0';
        }
        
        // Quantity validation
        if (!isset($data['quantity']) || $data['quantity'] <= 0) {
            $errors[] = 'Quantity must be greater than 0';
        }
        
        // PayPal email validation
        if (empty($data['paypal_email']) || !filter_var($data['paypal_email'], FILTER_VALIDATE_EMAIL)) {
            $errors[] = 'Valid PayPal email is required';
        }
        
        return $errors;
    }
}
```

### 2. Bulk Listing Operations

```php
<?php
class BulkListingManager
{
    public function createBulkListings(array $products): array
    {
        $results = [];
        
        foreach ($products as $index => $product) {
            try {
                $result = $this->createFixedPriceListing($product);
                $results[$index] = $result;
                
                // Respect rate limits
                usleep(200000); // 0.2 second delay between requests
                
            } catch (\Exception $e) {
                $results[$index] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $results;
    }
    
    public function updateBulkPrices(array $priceUpdates): array
    {
        $results = [];
        
        foreach ($priceUpdates as $itemId => $newPrice) {
            try {
                $result = $this->updateListingPrice($itemId, $newPrice);
                $results[$itemId] = $result;
                
                usleep(100000); // 0.1 second delay
                
            } catch (\Exception $e) {
                $results[$itemId] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $results;
    }
}
```

### 3. Error Handling and Recovery

```php
<?php
class ListingErrorHandler
{
    public function handleListingError(\Exception $e, array $listingData): array
    {
        $errorInfo = [
            'error' => $e->getMessage(),
            'timestamp' => now(),
            'listing_data' => $listingData,
        ];
        
        if ($e instanceof \Tigusigalpa\Ebay\Exceptions\EbayApiException) {
            foreach ($e->getErrors() as $error) {
                $errorInfo['api_errors'][] = [
                    'code' => $error['Code'],
                    'message' => $error['LongMessage'],
                    'severity' => $error['SeverityCode'],
                ];
            }
            
            // Attempt recovery based on error type
            return $this->attemptErrorRecovery($e, $listingData);
        }
        
        // Log error for debugging
        $this->logListingError($errorInfo);
        
        return [
            'success' => false,
            'error' => $e->getMessage(),
            'recovery_attempted' => false,
        ];
    }
    
    private function attemptErrorRecovery(\Tigusigalpa\Ebay\Exceptions\EbayApiException $e, array $listingData): array
    {
        foreach ($e->getErrors() as $error) {
            switch ($error['Code']) {
                case '21917084': // Invalid category
                    return $this->handleCategoryError($error, $listingData);
                    
                case '21916549': // Item specifics missing
                    return $this->handleItemSpecificsError($error, $listingData);
                    
                case '21919153': // Invalid price
                    return $this->handlePriceError($error, $listingData);
            }
        }
        
        return ['success' => false, 'error' => $e->getMessage(), 'recovery_attempted' => false];
    }
}
```

## Next Steps

After mastering listing management:

1. [Learn category management](12-Category-Management.md)
2. [Explore inventory synchronization](15-Commerce-Inventory-API.md)
3. [Implement bulk operations](21-Batch-Operations.md)
4. [Build listing analytics](25-Monitoring-and-Metrics.md)

## Additional Resources

- [Trading API AddFixedPriceItem Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/AddFixedPriceItem.html)
- [Listing Best Practices Guide](https://developer.ebay.com/sell/listing-best-practices)
- [Category and Item Specifics](12-Category-Management.md)
