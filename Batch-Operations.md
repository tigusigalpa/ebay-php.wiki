## Overview

Batch operations are essential for efficiently managing large numbers of eBay listings, orders, and inventory items. This guide covers implementing bulk operations while respecting eBay's rate limits and ensuring data integrity.

## Understanding Rate Limits

### eBay API Rate Limits

| API | Free Tier | Store Subscription | Enterprise |
|-----|-----------|-------------------|------------|
| Trading API | 5,000 calls/day | 1,000,000 calls/day | Custom |
| Commerce Inventory | 1,000 calls/hour | 5,000 calls/hour | Custom |
| Commerce Fulfillment | 1,000 calls/hour | 5,000 calls/hour | Custom |
| Commerce Catalog | 5,000 calls/hour | 10,000 calls/hour | Custom |

### Rate Limiting Strategies

```php
<?php
class EbayRateLimiter
{
    private array $callHistory = [];
    private array $limits = [
        'trading' => ['calls' => 5000, 'period' => 86400], // 5,000/day
        'commerce_inventory' => ['calls' => 1000, 'period' => 3600], // 1,000/hour
        'commerce_fulfillment' => ['calls' => 1000, 'period' => 3600], // 1,000/hour
    ];
    
    public function waitForSlot(string $apiType): void
    {
        $limit = $this->limits[$apiType] ?? $this->limits['trading'];
        $now = time();
        
        // Clean old calls
        $this->callHistory[$apiType] = array_filter(
            $this->callHistory[$apiType] ?? [],
            fn($time) => $now - $time < $limit['period']
        );
        
        // Check if we're at the limit
        if (count($this->callHistory[$apiType]) >= $limit['calls']) {
            $oldestCall = min($this->callHistory[$apiType]);
            $waitTime = $limit['period'] - ($now - $oldestCall);
            
            if ($waitTime > 0) {
                echo "Rate limit reached for {$apiType}. Waiting {$waitTime} seconds...\n";
                sleep($waitTime);
            }
        }
        
        // Record this call
        $this->callHistory[$apiType][] = $now;
    }
    
    public function getRemainingCalls(string $apiType): int
    {
        $limit = $this->limits[$apiType] ?? $this->limits['trading'];
        $now = time();
        
        $recentCalls = array_filter(
            $this->callHistory[$apiType] ?? [],
            fn($time) => $now - $time < $limit['period']
        );
        
        return max(0, $limit['calls'] - count($recentCalls));
    }
}
```

## Batch Listing Operations

### Bulk Listing Creation

```php
<?php
class BatchListingManager
{
    private EbayRateLimiter $rateLimiter;
    private int $batchSize;
    private int $delayBetweenCalls;
    
    public function __construct(int $batchSize = 10, int $delayBetweenCalls = 200)
    {
        $this->rateLimiter = new EbayRateLimiter();
        $this->batchSize = $batchSize;
        $this->delayBetweenCalls = $delayBetweenCalls; // milliseconds
    }
    
    public function createBulkListings(array $products): array
    {
        $results = [
            'total' => count($products),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        // Process in batches
        $batches = array_chunk($products, $this->batchSize);
        
        foreach ($batches as $batchIndex => $batch) {
            echo "Processing batch " . ($batchIndex + 1) . " of " . count($batches) . "\n";
            
            foreach ($batch as $index => $product) {
                try {
                    $this->rateLimiter->waitForSlot('trading');
                    
                    $listingData = $this->prepareListingData($product);
                    $response = Ebay::trading()->addFixedPriceItem($listingData);
                    
                    $results['successful']++;
                    $results['details'][] = [
                        'product_id' => $product['id'],
                        'sku' => $product['sku'],
                        'success' => true,
                        'item_id' => $response['ItemID'],
                        'listing_url' => $response['ListingDetails']['ViewItemURL'] ?? null,
                    ];
                    
                    echo "✓ Created listing for SKU: {$product['sku']}\n";
                    
                } catch (\Exception $e) {
                    $results['failed']++;
                    $results['details'][] = [
                        'product_id' => $product['id'],
                        'sku' => $product['sku'],
                        'success' => false,
                        'error' => $e->getMessage(),
                        'error_code' => $this->extractErrorCode($e),
                    ];
                    
                    echo "✗ Failed to create listing for SKU: {$product['sku']} - {$e->getMessage()}\n";
                }
                
                // Add delay between calls
                usleep($this->delayBetweenCalls * 1000);
            }
            
            // Longer pause between batches
            echo "Batch completed. Pausing before next batch...\n";
            sleep(2);
        }
        
        return $results;
    }
    
    public function updateBulkListings(array $updates): array
    {
        $results = [
            'total' => count($updates),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($updates as $sku => $updateData) {
            try {
                $this->rateLimiter->waitForSlot('trading');
                
                // Find existing listing
                $existingListing = $this->findListingBySku($sku);
                if (!$existingListing) {
                    throw new \Exception("Listing not found for SKU: {$sku}");
                }
                
                // Prepare update data
                $revisionData = ['ItemID' => $existingListing['item_id']];
                
                // Only include fields that are being updated
                if (isset($updateData['price'])) {
                    $revisionData['StartPrice'] = $updateData['price'];
                }
                
                if (isset($updateData['quantity'])) {
                    $revisionData['Quantity'] = $updateData['quantity'];
                }
                
                if (isset($updateData['title'])) {
                    $revisionData['Title'] = $updateData['title'];
                }
                
                // Update listing
                $response = Ebay::trading()->reviseItem($revisionData);
                
                $results['successful']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => true,
                    'item_id' => $existingListing['item_id'],
                    'updated_fields' => array_keys($updateData),
                ];
                
                echo "✓ Updated listing for SKU: {$sku}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to update listing for SKU: {$sku} - {$e->getMessage()}\n";
            }
            
            usleep($this->delayBetweenCalls * 1000);
        }
        
        return $results;
    }
    
    public function endBulkListings(array $itemIds, string $reason = 'NotAvailable'): array
    {
        $results = [
            'total' => count($itemIds),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($itemIds as $itemId) {
            try {
                $this->rateLimiter->waitForSlot('trading');
                
                $response = Ebay::trading()->endItem([
                    'ItemID' => $itemId,
                    'EndingReason' => $reason,
                ]);
                
                $results['successful']++;
                $results['details'][] = [
                    'item_id' => $itemId,
                    'success' => true,
                    'end_time' => $response['EndTime'] ?? null,
                ];
                
                echo "✓ Ended listing: {$itemId}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'item_id' => $itemId,
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to end listing: {$itemId} - {$e->getMessage()}\n";
            }
            
            usleep($this->delayBetweenCalls * 1000);
        }
        
        return $results;
    }
}
```

### Batch Inventory Synchronization

```php
<?php
class BatchInventoryManager
{
    private EbayRateLimiter $rateLimiter;
    
    public function __construct()
    {
        $this->rateLimiter = new EbayRateLimiter();
    }
    
    public function syncBulkInventory(array $inventoryUpdates): array
    {
        $results = [
            'total' => count($inventoryUpdates),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($inventoryUpdates as $sku => $updateData) {
            try {
                $this->rateLimiter->waitForSlot('commerce_inventory');
                
                // Get current inventory item
                $currentItem = Ebay::commerce()->getInventoryItem($sku);
                
                // Apply updates
                $updatedItem = $currentItem;
                
                if (isset($updateData['quantity'])) {
                    $updatedItem['availability']['shipToLocationAvailability']['quantity'] = $updateData['quantity'];
                }
                
                if (isset($updateData['price'])) {
                    $updatedItem['price']['value'] = (string) $updateData['price'];
                }
                
                if (isset($updateData['product'])) {
                    $updatedItem['product'] = array_merge($updatedItem['product'], $updateData['product']);
                }
                
                // Update inventory item
                $response = Ebay::commerce()->createOrReplaceInventoryItem($sku, $updatedItem);
                
                $results['successful']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => true,
                    'updated_fields' => array_keys($updateData),
                ];
                
                echo "✓ Updated inventory for SKU: {$sku}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to update inventory for SKU: {$sku} - {$e->getMessage()}\n";
            }
            
            usleep(100000); // 0.1 second delay
        }
        
        return $results;
    }
    
    public function bulkDeleteInventory(array $skus): array
    {
        $results = [
            'total' => count($skus),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($skus as $sku) {
            try {
                $this->rateLimiter->waitForSlot('commerce_inventory');
                
                Ebay::commerce()->deleteInventoryItem($sku);
                
                $results['successful']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => true,
                ];
                
                echo "✓ Deleted inventory item: {$sku}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'sku' => $sku,
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to delete inventory item: {$sku} - {$e->getMessage()}\n";
            }
            
            usleep(100000);
        }
        
        return $results;
    }
}
```

## Batch Order Processing

### Bulk Order Fulfillment

```php
<?php
class BatchOrderProcessor
{
    private EbayRateLimiter $rateLimiter;
    
    public function __construct()
    {
        $this->rateLimiter = new EbayRateLimiter();
    }
    
    public function bulkFulfillOrders(array $ordersToFulfill): array
    {
        $results = [
            'total' => count($ordersToFulfill),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($ordersToFulfill as $orderData) {
            try {
                $this->rateLimiter->waitForSlot('commerce_fulfillment');
                
                $fulfillmentData = [
                    'lineItems' => $orderData['line_items'],
                    'shippedDate' => $orderData['shipped_date'],
                    'shippingCarrierCode' => $orderData['carrier'],
                    'trackingNumber' => $orderData['tracking_number'],
                    'shippingMethod' => $orderData['shipping_method'],
                ];
                
                $response = Ebay::commerce()->createShippingFulfillment(
                    $orderData['order_id'],
                    $fulfillmentData
                );
                
                $results['successful']++;
                $results['details'][] = [
                    'order_id' => $orderData['order_id'],
                    'success' => true,
                    'fulfillment_id' => $response['fulfillmentId'],
                    'tracking_number' => $orderData['tracking_number'],
                ];
                
                echo "✓ Fulfilled order: {$orderData['order_id']}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'order_id' => $orderData['order_id'],
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to fulfill order: {$orderData['order_id']} - {$e->getMessage()}\n";
            }
            
            usleep(150000); // 0.15 second delay
        }
        
        return $results;
    }
    
    public function bulkUpdateOrderStatus(array $orderUpdates): array
    {
        $results = [
            'total' => count($orderUpdates),
            'successful' => 0,
            'failed' => 0,
            'details' => [],
        ];
        
        foreach ($orderUpdates as $orderId => $updateData) {
            try {
                $this->rateLimiter->waitForSlot('trading');
                
                $completeSaleData = [
                    'OrderID' => $orderId,
                ];
                
                if (isset($updateData['paid'])) {
                    $completeSaleData['Paid'] = $updateData['paid'];
                }
                
                if (isset($updateData['shipped'])) {
                    $completeSaleData['Shipped'] = $updateData['shipped'];
                }
                
                if (isset($updateData['tracking_number'])) {
                    $completeSaleData['TrackingNumber'] = $updateData['tracking_number'];
                }
                
                if (isset($updateData['carrier'])) {
                    $completeSaleData['ShippingCarrierUsed'] = $updateData['carrier'];
                }
                
                $response = Ebay::trading()->completeSale($completeSaleData);
                
                $results['successful']++;
                $results['details'][] = [
                    'order_id' => $orderId,
                    'success' => true,
                    'updated_fields' => array_keys($updateData),
                ];
                
                echo "✓ Updated order status: {$orderId}\n";
                
            } catch (\Exception $e) {
                $results['failed']++;
                $results['details'][] = [
                    'order_id' => $orderId,
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
                
                echo "✗ Failed to update order status: {$orderId} - {$e->getMessage()}\n";
            }
            
            usleep(200000); // 0.2 second delay
        }
        
        return $results;
    }
}
```

## Advanced Batch Operations

### Parallel Processing with Queues

```php
<?php
class ParallelBatchProcessor
{
    public function dispatchBulkOperations(array $operations, string $queue = 'ebay-bulk'): array
    {
        $jobIds = [];
        
        foreach ($operations as $operation) {
            $job = match($operation['type']) {
                'create_listing' => new CreateListingJob($operation['data']),
                'update_listing' => new UpdateListingJob($operation['data']),
                'end_listing' => new EndListingJob($operation['data']),
                'update_inventory' => new UpdateInventoryJob($operation['data']),
                'fulfill_order' => new FulfillOrderJob($operation['data']),
                default => throw new \InvalidArgumentException("Unknown operation type: {$operation['type']}")
            };
            
            $jobId = $job->dispatch($queue);
            $jobIds[] = $jobId;
        }
        
        return $jobIds;
    }
    
    public function getBatchProgress(array $jobIds): array
    {
        $progress = [];
        
        foreach ($jobIds as $jobId) {
            $job = \App\Jobs\Job::find($jobId);
            
            $progress[$jobId] = [
                'status' => $job->status,
                'progress' => $job->progress ?? 0,
                'attempts' => $job->attempts,
                'created_at' => $job->created_at,
                'started_at' => $job->started_at,
                'completed_at' => $job->completed_at,
                'failed_at' => $job->failed_at,
                'exception' => $job->exception_message,
            ];
        }
        
        return $progress;
    }
}

// Example Job Classes
class CreateListingJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function __construct(private array $listingData) {}
    
    public function handle(): void
    {
        $this->job->progress = 0;
        
        try {
            $response = Ebay::trading()->addFixedPriceItem($this->listingData);
            
            // Store result
            BatchOperationResult::create([
                'job_id' => $this->job->getJobId(),
                'operation_type' => 'create_listing',
                'status' => 'success',
                'result' => $response,
            ]);
            
        } catch (\Exception $e) {
            BatchOperationResult::create([
                'job_id' => $this->job->getJobId(),
                'operation_type' => 'create_listing',
                'status' => 'failed',
                'error' => $e->getMessage(),
            ]);
            
            throw $e; // Re-queue for retry
        }
    }
}
```

### Transactional Batch Operations

```php
<?php
class TransactionalBatchProcessor
{
    public function executeTransactionalBatch(array $operations): array
    {
        $results = [];
        $rollbackData = [];
        
        DB::beginTransaction();
        
        try {
            foreach ($operations as $index => $operation) {
                try {
                    $result = $this->executeOperation($operation);
                    
                    // Store rollback information
                    $rollbackData[$index] = $this->getRollbackData($operation, $result);
                    
                    $results[$index] = [
                        'success' => true,
                        'result' => $result,
                    ];
                    
                } catch (\Exception $e) {
                    // Rollback previous operations
                    $this->rollbackOperations($rollbackData);
                    
                    DB::rollBack();
                    
                    throw new \Exception("Batch operation failed at index {$index}: " . $e->getMessage());
                }
            }
            
            DB::commit();
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
                'completed_operations' => array_filter($results, fn($r) => isset($r['success'])),
                'failed_at_index' => $index ?? null,
            ];
        }
        
        return [
            'success' => true,
            'results' => $results,
        ];
    }
    
    private function executeOperation(array $operation): mixed
    {
        return match($operation['type']) {
            'create_listing' => Ebay::trading()->addFixedPriceItem($operation['data']),
            'update_listing' => Ebay::trading()->reviseItem($operation['data']),
            'update_inventory' => Ebay::commerce()->createOrReplaceInventoryItem($operation['sku'], $operation['data']),
            default => throw new \InvalidArgumentException("Unknown operation type")
        };
    }
    
    private function getRollbackData(array $operation, mixed $result): array
    {
        return match($operation['type']) {
            'create_listing' => [
                'type' => 'end_listing',
                'data' => ['ItemID' => $result['ItemID']],
            ],
            'update_listing' => [
                'type' => 'update_listing',
                'data' => $operation['original_data'], // Store original data
            ],
            'update_inventory' => [
                'type' => 'update_inventory',
                'data' => $operation['original_data'],
            ],
            default => null
        };
    }
    
    private function rollbackOperations(array $rollbackData): void
    {
        // Rollback in reverse order
        foreach (array_reverse($rollbackData) as $rollback) {
            if (!$rollback) continue;
            
            try {
                $this->executeOperation($rollback);
            } catch (\Exception $e) {
                // Log rollback failure but continue
                Log::error('Rollback operation failed', [
                    'operation' => $rollback,
                    'error' => $e->getMessage(),
                ]);
            }
        }
    }
}
```

## Error Handling and Recovery

### Smart Retry Logic

```php
<?php
class ResilientBatchProcessor
{
    private array $retryConfig = [
        'max_attempts' => 3,
        'base_delay' => 1000, // milliseconds
        'max_delay' => 30000, // milliseconds
        'backoff_multiplier' => 2,
    ];
    
    public function processWithRetry(array $operations): array
    {
        $results = [];
        
        foreach ($operations as $index => $operation) {
            $results[$index] = $this->executeOperationWithRetry($operation);
        }
        
        return $results;
    }
    
    private function executeOperationWithRetry(array $operation): array
    {
        $attempt = 0;
        $lastException = null;
        
        while ($attempt < $this->retryConfig['max_attempts']) {
            try {
                $result = $this->executeOperation($operation);
                
                return [
                    'success' => true,
                    'result' => $result,
                    'attempts' => $attempt + 1,
                ];
                
            } catch (\Exception $e) {
                $lastException = $e;
                $attempt++;
                
                if ($attempt < $this->retryConfig['max_attempts'] && $this->isRetryableError($e)) {
                    $delay = $this->calculateBackoffDelay($attempt);
                    echo "Operation failed, retrying in {$delay}ms (attempt {$attempt})\n";
                    usleep($delay * 1000);
                    continue;
                }
                
                break;
            }
        }
        
        return [
            'success' => false,
            'error' => $lastException->getMessage(),
            'attempts' => $attempt,
            'error_code' => $this->extractErrorCode($lastException),
        ];
    }
    
    private function isRetryableError(\Exception $e): bool
    {
        if (!$e instanceof \Tigusigalpa\Ebay\Exceptions\EbayApiException) {
            return false; // Non-API errors are not retryable
        }
        
        $retryableCodes = [
            '10007', // Internal error
            '10008', // Service unavailable
            '21916', // Rate limit exceeded
            '5',     // System error
        ];
        
        foreach ($e->getErrors() as $error) {
            if (in_array($error['Code'], $retryableCodes)) {
                return true;
            }
        }
        
        return false;
    }
    
    private function calculateBackoffDelay(int $attempt): int
    {
        $delay = $this->retryConfig['base_delay'] * 
                 pow($this->retryConfig['backoff_multiplier'], $attempt - 1);
        
        // Add jitter to avoid thundering herd
        $jitter = random_int(0, $delay * 0.1);
        
        return min($delay + $jitter, $this->retryConfig['max_delay']);
    }
}
```

## Monitoring and Analytics

### Batch Operation Analytics

```php
<?php
class BatchOperationAnalytics
{
    public function analyzeBatchPerformance(string $period = '7d'): array
    {
        $analytics = [
            'operations_completed' => 0,
            'operations_failed' => 0,
            'average_duration' => 0,
            'success_rate' => 0,
            'error_breakdown' => [],
            'peak_hours' => [],
            'api_usage' => [],
        ];
        
        $operations = BatchOperationResult::where('created_at', '>=', now()->subDays(7))
            ->get();
        
        $totalOperations = count($operations);
        $successfulOperations = $operations->where('status', 'success')->count();
        $failedOperations = $operations->where('status', 'failed')->count();
        
        $analytics['operations_completed'] = $successfulOperations;
        $analytics['operations_failed'] = $failedOperations;
        $analytics['success_rate'] = $totalOperations > 0 ? 
            ($successfulOperations / $totalOperations) * 100 : 0;
        
        // Error breakdown
        $failedOps = $operations->where('status', 'failed');
        foreach ($failedOps as $operation) {
            $errorCode = $operation->error_code ?? 'unknown';
            $analytics['error_breakdown'][$errorCode] = 
                ($analytics['error_breakdown'][$errorCode] ?? 0) + 1;
        }
        
        // Peak hours analysis
        $hourlyCounts = $operations->groupBy(function($op) {
            return $op->created_at->format('H');
        });
        
        foreach ($hourlyCounts as $hour => $ops) {
            $analytics['peak_hours'][$hour] = count($ops);
        }
        
        arsort($analytics['peak_hours']);
        $analytics['peak_hours'] = array_slice($analytics['peak_hours'], 0, 5, true);
        
        return $analytics;
    }
    
    public function generateBatchReport(): array
    {
        $analytics = $this->analyzeBatchPerformance();
        
        $report = [
            'summary' => [
                'total_operations' => $analytics['operations_completed'] + $analytics['operations_failed'],
                'success_rate' => round($analytics['success_rate'], 2) . '%',
                'period' => 'Last 7 days',
            ],
            'performance' => [
                'successful' => $analytics['operations_completed'],
                'failed' => $analytics['operations_failed'],
            ],
            'recommendations' => $this->generateRecommendations($analytics),
        ];
        
        if (!empty($analytics['error_breakdown'])) {
            $report['top_errors'] = array_slice($analytics['error_breakdown'], 0, 5, true);
        }
        
        if (!empty($analytics['peak_hours'])) {
            $report['peak_hours'] = $analytics['peak_hours'];
        }
        
        return $report;
    }
    
    private function generateRecommendations(array $analytics): array
    {
        $recommendations = [];
        
        if ($analytics['success_rate'] < 90) {
            $recommendations[] = "Success rate is below 90%. Consider reviewing error patterns and improving error handling.";
        }
        
        if (!empty($analytics['error_breakdown'])) {
            $mostCommonError = array_key_first($analytics['error_breakdown']);
            $recommendations[] = "Most common error: {$mostCommonError}. Consider implementing specific handling for this error type.";
        }
        
        if (!empty($analytics['peak_hours'])) {
            $peakHour = array_key_first($analytics['peak_hours']);
            $recommendations[] = "Peak activity occurs at hour {$peakHour}. Consider scheduling heavy operations during off-peak hours.";
        }
        
        return $recommendations;
    }
}
```

## Best Practices

### 1. Batch Size Optimization

```php
<?php
class BatchSizeOptimizer
{
    public function optimizeBatchSize(string $operationType): int
    {
        $historicalData = $this->getHistoricalPerformance($operationType);
        
        if (empty($historicalData)) {
            return $this->getDefaultBatchSize($operationType);
        }
        
        // Calculate optimal size based on success rate and duration
        $optimalSize = 10; // Start with conservative size
        
        foreach ($historicalData as $batchSize => $performance) {
            $successRate = $performance['success_rate'];
            $avgDuration = $performance['average_duration'];
            
            // Consider batch size good if success rate > 95% and duration < 60 seconds
            if ($successRate > 95 && $avgDuration < 60) {
                $optimalSize = max($optimalSize, $batchSize);
            }
        }
        
        return $optimalSize;
    }
}
```

### 2. Progress Tracking

```php
<?php
class BatchProgressTracker
{
    public function createBatch(string $operationType, int $totalItems): string
    {
        $batch = BatchOperation::create([
            'operation_type' => $operationType,
            'total_items' => $totalItems,
            'completed_items' => 0,
            'failed_items' => 0,
            'status' => 'running',
            'started_at' => now(),
        ]);
        
        return $batch->id;
    }
    
    public function updateProgress(string $batchId, bool $success): void
    {
        $batch = BatchOperation::find($batchId);
        
        if ($success) {
            $batch->completed_items++;
        } else {
            $batch->failed_items++;
        }
        
        $batch->progress = (($batch->completed_items + $batch->failed_items) / $batch->total_items) * 100;
        $batch->save();
    }
    
    public function completeBatch(string $batchId): void
    {
        $batch = BatchOperation::find($batchId);
        $batch->status = 'completed';
        $batch->completed_at = now();
        $batch->save();
    }
}
```

## Next Steps

After mastering batch operations:

1. [Learn queue-based processing](Custom-Artisan-Commands)
2. [Implement error handling strategies](09-Exception-Handling.md)
3. [Build monitoring dashboards](25-Monitoring-and-Metrics.md)
4. [Set up automated workflows](30-E-commerce-Platform-Integration.md)

## Additional Resources

- [eBay API Call Limits](https://developer.ebay.com/support/api-call-limits)
- [Best Practices for Bulk Operations](https://developer.ebay.com/sell/bulk-operations)
- [Queue System Documentation](https://laravel.com/docs/queues)
