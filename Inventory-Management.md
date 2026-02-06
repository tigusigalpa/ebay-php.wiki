## Overview

Effective inventory management is crucial for successful eBay selling. This guide covers inventory synchronization, stock level management, multi-channel integration, and best practices using both Trading API and Commerce API.

## Trading API Inventory Operations

### GetMyeBaySelling - Comprehensive Inventory Overview

Get detailed information about your eBay listings and inventory status.

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

class InventoryManager
{
    public function getActiveListings(int $pageNumber = 1, int $perPage = 100): array
    {
        try {
            $sellingInfo = Ebay::trading()->getMyeBaySelling([
                'ActiveList' => [
                    'Include' => true,
                    'ListingType' => 'FixedPriceItem',
                    'Pagination' => [
                        'EntriesPerPage' => $perPage,
                        'PageNumber' => $pageNumber,
                    ],
                    'Sort' => 'TimeLeft', // TimeLeft, Price, Quantity, Title
                ],
            ]);
            
            $listings = [];
            if (isset($sellingInfo['ActiveList']['ItemArray']['Item'])) {
                foreach ($sellingInfo['ActiveList']['ItemArray']['Item'] as $item) {
                    $listings[] = [
                        'item_id' => $item['ItemID'],
                        'sku' => $item['SKU'] ?? null,
                        'title' => $item['Title'],
                        'price' => $item['SellingStatus']['CurrentPrice']['#text'],
                        'quantity' => $item['Quantity'],
                        'quantity_sold' => $item['SellingStatus']['QuantitySold'] ?? 0,
                        'quantity_available' => $item['Quantity'] - ($item['SellingStatus']['QuantitySold'] ?? 0),
                        'start_time' => $item['ListingDetails']['StartTime'],
                        'end_time' => $item['ListingDetails']['EndTime'],
                        'time_left' => $item['SellingStatus']['TimeLeft'],
                        'view_item_url' => $item['ListingDetails']['ViewItemURL'],
                        'hit_count' => $item['HitCount'] ?? 0,
                        'watch_count' => $item['WatchCount'] ?? 0,
                        'category_id' => $item['PrimaryCategory']['CategoryID'],
                        'category_name' => $item['PrimaryCategory']['CategoryName'],
                    ];
                }
            }
            
            return [
                'listings' => $listings,
                'total_pages' => $sellingInfo['ActiveList']['PaginationResult']['TotalNumberOfPages'] ?? 1,
                'total_entries' => $sellingInfo['ActiveList']['PaginationResult']['TotalNumberOfEntries'] ?? 0,
                'current_page' => $pageNumber,
            ];
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get active listings: " . $e->getMessage());
        }
    }
    
    public function getSoldListings(int $days = 30): array
    {
        try {
            $sellingInfo = Ebay::trading()->getMyeBaySelling([
                'SoldList' => [
                    'Include' => true,
                    'DurationInDays' => $days,
                    'Pagination' => [
                        'EntriesPerPage' => 100,
                        'PageNumber' => 1,
                    ],
                ],
            ]);
            
            $soldItems = [];
            if (isset($sellingInfo['SoldList']['ItemArray']['Item'])) {
                foreach ($sellingInfo['SoldList']['ItemArray']['Item'] as $item) {
                    $soldItems[] = [
                        'item_id' => $item['ItemID'],
                        'sku' => $item['SKU'] ?? null,
                        'title' => $item['Title'],
                        'price' => $item['SellingStatus']['CurrentPrice']['#text'],
                        'quantity_sold' => $item['SellingStatus']['QuantitySold'],
                        'sale_date' => $item['SellingStatus']['ListingStatus'],
                        'buyer_id' => $item['SellingStatus']['HighBidder']['UserID'] ?? null,
                    ];
                }
            }
            
            return $soldItems;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get sold listings: " . $e->getMessage());
        }
    }
    
    public function getUnsoldListings(int $days = 30): array
    {
        try {
            $sellingInfo = Ebay::trading()->getMyeBaySelling([
                'UnsoldList' => [
                    'Include' => true,
                    'DurationInDays' => $days,
                    'Pagination' => [
                        'EntriesPerPage' => 100,
                        'PageNumber' => 1,
                    ],
                ],
            ]);
            
            $unsoldItems = [];
            if (isset($sellingInfo['UnsoldList']['ItemArray']['Item'])) {
                foreach ($sellingInfo['UnsoldList']['ItemArray']['Item'] as $item) {
                    $unsoldItems[] = [
                        'item_id' => $item['ItemID'],
                        'sku' => $item['SKU'] ?? null,
                        'title' => $item['Title'],
                        'price' => $item['SellingStatus']['CurrentPrice']['#text'],
                        'end_time' => $item['ListingDetails']['EndTime'],
                        'reason' => $item['ListingDetails']['EndReason'] ?? null,
                    ];
                }
            }
            
            return $unsoldItems;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get unsold listings: " . $e->getMessage());
        }
    }
}
```

### Inventory Synchronization

```php
<?php
class InventorySynchronizer
{
    public function syncInventoryFromLocal(array $localInventory): array
    {
        $syncResults = [
            'updated' => 0,
            'created' => 0,
            'errors' => [],
        ];
        
        // Get current eBay listings
        $ebayListings = $this->getEbayListingsBySku();
        
        foreach ($localInventory as $sku => $inventory) {
            try {
                if (isset($ebayListings[$sku])) {
                    // Update existing listing
                    $result = $this->updateEbayListing($ebayListings[$sku]['item_id'], $inventory);
                    if ($result['success']) {
                        $syncResults['updated']++;
                    } else {
                        $syncResults['errors'][] = [
                            'sku' => $sku,
                            'error' => $result['error'],
                        ];
                    }
                } else {
                    // Create new listing
                    $result = $this->createEbayListing($sku, $inventory);
                    if ($result['success']) {
                        $syncResults['created']++;
                    } else {
                        $syncResults['errors'][] = [
                            'sku' => $sku,
                            'error' => $result['error'],
                        ];
                    }
                }
            } catch (\Exception $e) {
                $syncResults['errors'][] = [
                    'sku' => $sku,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $syncResults;
    }
    
    public function syncStockLevels(array $stockUpdates): array
    {
        $results = [];
        
        foreach ($stockUpdates as $sku => $newQuantity) {
            try {
                $listing = $this->findListingBySku($sku);
                if (!$listing) {
                    $results[$sku] = ['success' => false, 'error' => 'Listing not found'];
                    continue;
                }
                
                $currentQuantity = $listing['quantity'];
                $soldQuantity = $listing['quantity_sold'];
                $availableQuantity = $currentQuantity - $soldQuantity;
                
                if ($newQuantity !== $availableQuantity) {
                    $totalQuantity = $newQuantity + $soldQuantity;
                    $result = $this->updateListingQuantity($listing['item_id'], $totalQuantity);
                    $results[$sku] = $result;
                } else {
                    $results[$sku] = ['success' => true, 'message' => 'No update needed'];
                }
                
            } catch (\Exception $e) {
                $results[$sku] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
    
    private function getEbayListingsBySku(): array
    {
        $listings = [];
        $page = 1;
        $hasMore = true;
        
        while ($hasMore) {
            $activeListings = $this->getActiveListings($page, 200);
            
            foreach ($activeListings['listings'] as $listing) {
                if ($listing['sku']) {
                    $listings[$listing['sku']] = $listing;
                }
            }
            
            $hasMore = $page < $activeListings['total_pages'];
            $page++;
        }
        
        return $listings;
    }
    
    private function updateListingQuantity(string $itemId, int $quantity): array
    {
        try {
            $response = Ebay::trading()->reviseItem([
                'ItemID' => $itemId,
                'Quantity' => $quantity,
            ]);
            
            return ['success' => true, 'item_id' => $itemId, 'new_quantity' => $quantity];
            
        } catch (\Exception $e) {
            return ['success' => false, 'error' => $e->getMessage()];
        }
    }
}
```

## Commerce API Inventory Operations

### Create and Manage Inventory Items

Modern inventory management using the RESTful Commerce API.

```php
<?php
class CommerceInventoryManager
{
    public function createInventoryItem(string $sku, array $productData): array
    {
        $inventoryItem = [
            'availability' => [
                'shipToLocationAvailability' => [
                    'quantity' => $productData['quantity'],
                ],
            ],
            'condition' => $productData['condition'] ?? 'NEW',
            'product' => [
                'title' => $productData['title'],
                'description' => $productData['description'] ?? '',
                'aspects' => $productData['aspects'] ?? [],
                'brand' => $productData['brand'] ?? null,
                'mpn' => $productData['mpn'] ?? null,
                'ean' => $productData['ean'] ?? null,
                'upc' => $productData['upc'] ?? null,
                'imageUrls' => $productData['image_urls'] ?? [],
            ],
            'price' => [
                'value' => (string) $productData['price'],
                'currency' => $productData['currency'] ?? 'USD',
            ],
        ];
        
        // Add location-specific inventory if provided
        if (isset($productData['locations'])) {
            $inventoryItem['availability']['shipToLocationAvailability']['distributionCenters'] = 
                $this->buildDistributionCenters($productData['locations']);
        }
        
        try {
            $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $inventoryItem);
            
            return [
                'success' => true,
                'sku' => $response['sku'],
                'quantity' => $response['availability']['shipToLocationAvailability']['quantity'],
                'price' => $response['price']['value'],
            ];
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
            ];
        }
    }
    
    public function updateInventoryItem(string $sku, array $updates): array
    {
        // First get current inventory item
        try {
            $currentItem = Ebay::commerce()->getInventoryItem($sku);
        } catch (\Exception $e) {
            return ['success' => false, 'error' => 'Inventory item not found: ' . $e->getMessage()];
        }
        
        // Apply updates
        $updatedItem = $currentItem;
        
        if (isset($updates['quantity'])) {
            $updatedItem['availability']['shipToLocationAvailability']['quantity'] = $updates['quantity'];
        }
        
        if (isset($updates['price'])) {
            $updatedItem['price']['value'] = (string) $updates['price'];
        }
        
        if (isset($updates['product'])) {
            $updatedItem['product'] = array_merge($updatedItem['product'], $updates['product']);
        }
        
        try {
            $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $updatedItem);
            
            return [
                'success' => true,
                'sku' => $response['sku'],
                'updated_fields' => array_keys($updates),
            ];
            
        } catch (\Exception $e) {
            return ['success' => false, 'error' => $e->getMessage()];
        }
    }
    
    public function bulkUpdateInventory(array $updates): array
    {
        $results = [];
        
        foreach ($updates as $sku => $updateData) {
            try {
                $result = $this->updateInventoryItem($sku, $updateData);
                $results[$sku] = $result;
                
                // Respect rate limits
                usleep(100000); // 0.1 second delay
                
            } catch (\Exception $e) {
                $results[$sku] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
    
    private function buildDistributionCenters(array $locations): array
    {
        $centers = [];
        
        foreach ($locations as $location) {
            $centers[] = [
                'locationId' => $location['id'],
                'quantity' => $location['quantity'],
            ];
        }
        
        return $centers;
    }
}
```

### Inventory Location Management

```php
<?php
class InventoryLocationManager
{
    public function getLocationBasedInventory(string $sku): array
    {
        try {
            $item = Ebay::commerce()->getInventoryItem($sku);
            
            $locationData = [
                'sku' => $sku,
                'total_quantity' => $item['availability']['shipToLocationAvailability']['quantity'],
                'locations' => [],
            ];
            
            if (isset($item['availability']['shipToLocationAvailability']['distributionCenters'])) {
                foreach ($item['availability']['shipToLocationAvailability']['distributionCenters'] as $center) {
                    $locationData['locations'][] = [
                        'location_id' => $center['locationId'],
                        'quantity' => $center['quantity'],
                    ];
                }
            }
            
            return $locationData;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get location inventory: " . $e->getMessage());
        }
    }
    
    public function updateLocationInventory(string $sku, string $locationId, int $quantity): array
    {
        try {
            $item = Ebay::commerce()->getInventoryItem($sku);
            
            // Update distribution centers
            $centers = $item['availability']['shipToLocationAvailability']['distributionCenters'] ?? [];
            
            // Find and update existing location or add new one
            $found = false;
            foreach ($centers as &$center) {
                if ($center['locationId'] === $locationId) {
                    $center['quantity'] = $quantity;
                    $found = true;
                    break;
                }
            }
            
            if (!$found) {
                $centers[] = [
                    'locationId' => $locationId,
                    'quantity' => $quantity,
                ];
            }
            
            // Recalculate total quantity
            $totalQuantity = array_sum(array_column($centers, 'quantity'));
            
            $item['availability']['shipToLocationAvailability']['quantity'] = $totalQuantity;
            $item['availability']['shipToLocationAvailability']['distributionCenters'] = $centers;
            
            $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $item);
            
            return [
                'success' => true,
                'sku' => $sku,
                'location_id' => $locationId,
                'new_quantity' => $quantity,
                'total_quantity' => $totalQuantity,
            ];
            
        } catch (\Exception $e) {
            return ['success' => false, 'error' => $e->getMessage()];
        }
    }
}
```

## Multi-Channel Inventory Synchronization

### Unified Inventory Management

```php
<?php
class MultiChannelInventoryManager
{
    private $channels = [];
    
    public function addChannel(string $name, InventoryChannelInterface $channel): void
    {
        $this->channels[$name] = $channel;
    }
    
    public function syncAllChannels(string $sku): array
    {
        $results = [];
        $masterInventory = null;
        
        // Determine master inventory (highest priority channel)
        foreach ($this->channels as $name => $channel) {
            try {
                $inventory = $channel->getInventory($sku);
                if ($inventory && (!$masterInventory || $channel->getPriority() > $masterInventory['priority'])) {
                    $masterInventory = [
                        'channel' => $name,
                        'quantity' => $inventory['quantity'],
                        'priority' => $channel->getPriority(),
                        'data' => $inventory,
                    ];
                }
            } catch (\Exception $e) {
                $results[$name] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        if (!$masterInventory) {
            throw new \RuntimeException("No inventory found for SKU: {$sku}");
        }
        
        // Sync to all other channels
        foreach ($this->channels as $name => $channel) {
            if ($name === $masterInventory['channel']) {
                $results[$name] = ['success' => true, 'message' => 'Master channel'];
                continue;
            }
            
            try {
                $currentInventory = $channel->getInventory($sku);
                if ($currentInventory['quantity'] !== $masterInventory['quantity']) {
                    $channel->updateInventory($sku, ['quantity' => $masterInventory['quantity']]);
                    $results[$name] = [
                        'success' => true,
                        'message' => 'Updated from ' . $masterInventory['quantity'] . ' to ' . $masterInventory['quantity'],
                    ];
                } else {
                    $results[$name] = ['success' => true, 'message' => 'No update needed'];
                }
            } catch (\Exception $e) {
                $results[$name] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
    
    public function reserveInventory(string $sku, int $quantity, string $channel): array
    {
        $results = [];
        
        // Reserve on master channel first
        $masterChannel = $this->getMasterChannel();
        if ($masterChannel) {
            try {
                $masterChannel->reserveInventory($sku, $quantity);
                $results[$masterChannel] = ['success' => true, 'message' => 'Reserved on master'];
            } catch (\Exception $e) {
                return [$masterChannel => ['success' => false, 'error' => $e->getMessage()]];
            }
        }
        
        // Reserve on other channels
        foreach ($this->channels as $name => $channel) {
            if ($name === $masterChannel) {
                continue;
            }
            
            try {
                $channel->reserveInventory($sku, $quantity);
                $results[$name] = ['success' => true, 'message' => 'Reserved'];
            } catch (\Exception $e) {
                $results[$name] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
    
    private function getMasterChannel(): ?string
    {
        $masterChannel = null;
        $highestPriority = -1;
        
        foreach ($this->channels as $name => $channel) {
            if ($channel->getPriority() > $highestPriority) {
                $highestPriority = $channel->getPriority();
                $masterChannel = $name;
            }
        }
        
        return $masterChannel;
    }
}
```

### eBay Channel Implementation

```php
<?php
class EbayInventoryChannel implements InventoryChannelInterface
{
    private $priority = 10; // High priority for eBay
    
    public function getInventory(string $sku): ?array
    {
        try {
            $item = Ebay::commerce()->getInventoryItem($sku);
            
            return [
                'sku' => $sku,
                'quantity' => $item['availability']['shipToLocationAvailability']['quantity'],
                'price' => $item['price']['value'],
                'available' => true,
            ];
            
        } catch (\Exception $e) {
            return null;
        }
    }
    
    public function updateInventory(string $sku, array $data): bool
    {
        try {
            $this->updateInventoryItem($sku, $data);
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
    
    public function reserveInventory(string $sku, int $quantity): bool
    {
        try {
            $item = Ebay::commerce()->getInventoryItem($sku);
            $currentQuantity = $item['availability']['shipToLocationAvailability']['quantity'];
            
            if ($currentQuantity < $quantity) {
                throw new \RuntimeException("Insufficient inventory");
            }
            
            $newQuantity = $currentQuantity - $quantity;
            $this->updateInventoryItem($sku, ['quantity' => $newQuantity]);
            
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
    
    public function getPriority(): int
    {
        return $this->priority;
    }
    
    private function updateInventoryItem(string $sku, array $data): void
    {
        $commerceManager = new CommerceInventoryManager();
        $commerceManager->updateInventoryItem($sku, $data);
    }
}
```

## Inventory Analytics and Reporting

### Inventory Performance Metrics

```php
<?php
class InventoryAnalytics
{
    public function getInventoryMetrics(string $period = '30d'): array
    {
        $metrics = [
            'total_items' => 0,
            'total_value' => 0,
            'low_stock_items' => 0,
            'out_of_stock_items' => 0,
            'top_selling_items' => [],
            'slow_moving_items' => [],
            'inventory_turnover' => 0,
        ];
        
        // Get current inventory
        $inventoryItems = $this->getAllInventoryItems();
        $metrics['total_items'] = count($inventoryItems);
        
        foreach ($inventoryItems as $item) {
            $metrics['total_value'] += $item['price'] * $item['quantity'];
            
            if ($item['quantity'] === 0) {
                $metrics['out_of_stock_items']++;
            } elseif ($item['quantity'] < 5) {
                $metrics['low_stock_items']++;
            }
        }
        
        // Get sales data for the period
        $salesData = $this->getSalesData($period);
        $metrics['top_selling_items'] = $this->getTopSellingItems($salesData, 10);
        $metrics['slow_moving_items'] = $this->getSlowMovingItems($inventoryItems, $salesData, 10);
        
        // Calculate inventory turnover
        $totalSales = array_sum(array_column($salesData, 'total_sales'));
        $metrics['inventory_turnover'] = $metrics['total_value'] > 0 ? $totalSales / $metrics['total_value'] : 0;
        
        return $metrics;
    }
    
    public function getInventoryValuation(array $inventory = null): array
    {
        if ($inventory === null) {
            $inventory = $this->getAllInventoryItems();
        }
        
        $valuation = [
            'total_items' => count($inventory),
            'total_value' => 0,
            'total_cost' => 0,
            'potential_profit' => 0,
            'categories' => [],
        ];
        
        foreach ($inventory as $item) {
            $itemValue = $item['price'] * $item['quantity'];
            $itemCost = ($item['cost'] ?? $item['price'] * 0.7) * $item['quantity'];
            
            $valuation['total_value'] += $itemValue;
            $valuation['total_cost'] += $itemCost;
            $valuation['potential_profit'] += ($itemValue - $itemCost);
            
            // Category breakdown
            $category = $item['category'] ?? 'Uncategorized';
            if (!isset($valuation['categories'][$category])) {
                $valuation['categories'][$category] = [
                    'items' => 0,
                    'value' => 0,
                    'quantity' => 0,
                ];
            }
            
            $valuation['categories'][$category]['items']++;
            $valuation['categories'][$category]['value'] += $itemValue;
            $valuation['categories'][$category]['quantity'] += $item['quantity'];
        }
        
        return $valuation;
    }
    
    private function getAllInventoryItems(): array
    {
        $items = [];
        
        // Get from Commerce API
        try {
            $commerceItems = Ebay::commerce()->getInventoryItems(['limit' => 1000]);
            foreach ($commerceItems['inventoryItems'] as $item) {
                $items[] = [
                    'sku' => $item['sku'],
                    'title' => $item['product']['title'],
                    'quantity' => $item['availability']['shipToLocationAvailability']['quantity'],
                    'price' => floatval($item['price']['value']),
                    'condition' => $item['condition'],
                ];
            }
        } catch (\Exception $e) {
            // Fallback to Trading API
            $tradingItems = $this->getTradingApiInventory();
            $items = array_merge($items, $tradingItems);
        }
        
        return $items;
    }
    
    private function getTopSellingItems(array $salesData, int $limit): array
    {
        // Sort by total sales value
        usort($salesData, fn($a, $b) => $b['total_sales'] <=> $a['total_sales']);
        
        return array_slice($salesData, 0, $limit);
    }
    
    private function getSlowMovingItems(array $inventory, array $salesData, int $limit): array
    {
        $slowMoving = [];
        
        foreach ($inventory as $item) {
            $sales = array_filter($salesData, fn($s) => $s['sku'] === $item['sku']);
            $totalSales = array_sum(array_column($sales, 'quantity_sold'));
            
            if ($totalSales === 0 && $item['quantity'] > 0) {
                $slowMoving[] = [
                    'sku' => $item['sku'],
                    'title' => $item['title'],
                    'quantity' => $item['quantity'],
                    'value' => $item['price'] * $item['quantity'],
                    'days_in_stock' => $this->getDaysInStock($item['sku']),
                ];
            }
        }
        
        // Sort by inventory value (highest first)
        usort($slowMoving, fn($a, $b) => $b['value'] <=> $a['value']);
        
        return array_slice($slowMoving, 0, $limit);
    }
}
```

## Best Practices

### 1. Inventory Validation

```php
<?php
class InventoryValidator
{
    public function validateInventoryData(array $data): array
    {
        $errors = [];
        
        // Required fields
        if (empty($data['sku'])) {
            $errors[] = 'SKU is required';
        }
        
        if (!isset($data['quantity']) || $data['quantity'] < 0) {
            $errors[] = 'Quantity must be 0 or greater';
        }
        
        if (!isset($data['price']) || $data['price'] <= 0) {
            $errors[] = 'Price must be greater than 0';
        }
        
        if (empty($data['title'])) {
            $errors[] = 'Title is required';
        }
        
        // Condition validation
        $validConditions = ['NEW', 'LIKE_NEW', 'VERY_GOOD', 'GOOD', 'ACCEPTABLE'];
        if (isset($data['condition']) && !in_array($data['condition'], $validConditions)) {
            $errors[] = 'Invalid condition value';
        }
        
        return $errors;
    }
}
```

### 2. Batch Operations

```php
<?php
class BatchInventoryProcessor
{
    public function processBatchUpdates(array $updates, int $batchSize = 10): array
    {
        $results = [];
        $batches = array_chunk($updates, $batchSize, true);
        
        foreach ($batches as $batchIndex => $batch) {
            $batchResults = [];
            
            foreach ($batch as $sku => $data) {
                try {
                    $result = $this->updateInventoryItem($sku, $data);
                    $batchResults[$sku] = $result;
                } catch (\Exception $e) {
                    $batchResults[$sku] = ['success' => false, 'error' => $e->getMessage()];
                }
            }
            
            $results["batch_{$batchIndex}"] = $batchResults;
            
            // Delay between batches to respect rate limits
            if ($batchIndex < count($batches) - 1) {
                sleep(1);
            }
        }
        
        return $results;
    }
}
```

## Next Steps

After mastering inventory management:

1. [Learn Commerce API inventory features](15-Commerce-Inventory-API.md)
2. [Implement order fulfillment](16-Order-Fulfillment.md)
3. [Build multi-channel synchronization](31-Multi-Channel-Selling.md)
4. [Set up inventory analytics](25-Monitoring-and-Metrics.md)

## Additional Resources

- [Commerce API Inventory Documentation](https://developer.ebay.com/api-docs/sell/inventory/static/overview.html)
- [Trading API GetMyeBaySelling Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/GetMyeBaySelling.html)
- [Multi-Channel Integration Guide](31-Multi-Channel-Selling.md)
