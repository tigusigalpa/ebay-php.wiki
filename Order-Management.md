## Overview

Order management is a critical component of any eBay integration. This guide covers comprehensive order operations using both Trading API and Commerce API, including retrieval, processing, fulfillment, and best practices for production environments.

## Trading API Order Operations

### GetOrders - Comprehensive Order Retrieval

The `GetOrders` call is the primary method for retrieving order information from eBay.

#### Basic Order Retrieval

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

// Get orders from the last 30 days
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => now()->subDays(30)->toIso8601String(),
    'CreateTimeTo' => now()->toIso8601String(),
    'OrderStatus' => 'Active', // Active, Completed, All
]);

foreach ($orders['OrderArray']['Order'] as $order) {
    echo "Order ID: " . $order['OrderID'] . "\n";
    echo "Buyer: " . $order['BuyerUserID'] . "\n";
    echo "Status: " . $order['OrderStatus'] . "\n";
    echo "Total: $" . $order['Total']['#text'] . "\n";
    echo "Created: " . $order['CreatedTime'] . "\n";
    echo "---\n";
}
```

#### Advanced Order Filtering

```php
<?php
// Advanced filtering with multiple criteria
$orders = Ebay::trading()->getOrders([
    'CreateTimeFrom' => '2024-01-01T00:00:00.000Z',
    'CreateTimeTo' => '2024-01-31T23:59:59.999Z',
    'OrderStatus' => 'Completed',
    'ListingType' => 'FixedPriceItem', // Auction, FixedPriceItem, All
    'PaginationResult' => [
        'TotalNumberOfPages' => 1,
        'TotalNumberOfEntries' => 100,
    ],
    'Pagination' => [
        'EntriesPerPage' => 100,
        'PageNumber' => 1,
    ],
    'Sorting' => 'OrderTimeDescending', // OrderTimeAscending, OrderTimeDescending
    'ModTimeFrom' => '2024-01-01T00:00:00.000Z', // Orders modified since
]);
```

#### Order Processing Workflow

```php
<?php
class OrderProcessor
{
    public function processNewOrders(): array
    {
        $processedOrders = [];
        
        // Get orders from last 24 hours
        $orders = Ebay::trading()->getOrders([
            'CreateTimeFrom' => now()->subDay()->toIso8601String(),
            'CreateTimeTo' => now()->toIso8601String(),
            'OrderStatus' => 'Active',
        ]);
        
        foreach ($orders['OrderArray']['Order'] as $order) {
            try {
                $result = $this->processOrder($order);
                $processedOrders[] = [
                    'order_id' => $order['OrderID'],
                    'status' => 'success',
                    'result' => $result,
                ];
            } catch (\Exception $e) {
                $processedOrders[] = [
                    'order_id' => $order['OrderID'],
                    'status' => 'error',
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $processedOrders;
    }
    
    private function processOrder(array $order): array
    {
        // Extract order details
        $orderData = [
            'ebay_order_id' => $order['OrderID'],
            'buyer_username' => $order['BuyerUserID'],
            'order_status' => $order['OrderStatus'],
            'total_amount' => $order['Total']['#text'],
            'currency' => $order['Total']['@attributes']['currencyID'],
            'created_time' => $order['CreatedTime'],
            'payment_status' => $order['CheckoutStatus']['PaymentStatus'] ?? null,
        ];
        
        // Process transactions (items)
        foreach ($order['TransactionArray']['Transaction'] as $transaction) {
            $itemData = [
                'item_id' => $transaction['Item']['ItemID'],
                'sku' => $transaction['Item']['SKU'] ?? null,
                'title' => $transaction['Item']['Title'],
                'quantity' => $transaction['QuantityPurchased'],
                'price' => $transaction['TransactionPrice']['#text'],
                'variation' => $transaction['Variation']['SKU'] ?? null,
            ];
            
            // Save to database
            $this->saveOrderItem($orderData, $itemData);
        }
        
        // Update inventory
        $this->updateInventoryForOrder($order);
        
        // Send notifications
        $this->sendOrderNotifications($order);
        
        return $orderData;
    }
}
```

### GetOrderDetails - Individual Order Information

```php
<?php
// Get detailed information for a specific order
$orderDetails = Ebay::trading()->getOrderDetails([
    'OrderID' => '123456789',
    'FieldSelector' => 'OrderID,OrderStatus,BuyerUserID,Total,ShippingAddress,TransactionArray', // Optional field selection
]);

echo "Order Details:\n";
echo "ID: " . $orderDetails['OrderID'] . "\n";
echo "Status: " . $orderDetails['OrderStatus'] . "\n";
echo "Buyer: " . $orderDetails['BuyerUserID'] . "\n";

// Shipping information
if (isset($orderDetails['ShippingAddress'])) {
    $address = $orderDetails['ShippingAddress'];
    echo "Shipping Address:\n";
    echo $address['Name'] . "\n";
    echo $address['Street1'] . "\n";
    if (isset($address['Street2'])) {
        echo $address['Street2'] . "\n";
    }
    echo $address['CityName'] . ", " . $address['StateOrProvince'] . " " . $address['PostalCode'] . "\n";
    echo $address['CountryName'] . "\n";
}
```

### CompleteSale - Order Completion

```php
<?php
// Mark order as paid and shipped
$completionData = [
    'OrderID' => '123456789',
    'Paid' => true, // Mark as paid
    'Shipped' => true, // Mark as shipped
    'FeedbackInfo' => [
        'CommentType' => 'Positive',
        'CommentText' => 'Great buyer! Fast payment. Thank you!',
        'TargetUser' => $order['BuyerUserID'],
    ],
    'TrackingNumber' => '1Z999AA10123456784',
    'ShippingCarrierUsed' => 'USPS',
    'PaymentMethodUsed' => 'PayPal',
];

$response = Ebay::trading()->completeSale($completionData);

if ($response['Ack'] === 'Success') {
    echo "Order marked as completed successfully!\n";
} else {
    echo "Failed to complete order: " . $response['Errors']['LongMessage'] . "\n";
}
```

## Commerce API Order Operations

### Get Fulfillment Orders

The Commerce API provides a more modern approach to order fulfillment.

```php
<?php
// Get fulfillment orders
$orders = Ebay::commerce()->getFulfillmentOrders([
    'limit' => 50,
    'filter' => 'orderfulfillmentstatus:{NOT_STARTED|IN_PROGRESS}',
    'sort' => 'ordercreationdate:DESC'
]);

foreach ($orders['orders'] as $order) {
    echo "Order ID: " . $order['orderId'] . "\n";
    echo "Customer: " . $order['buyerInfo']['buyerFirstName'] . " " . $order['buyerInfo']['buyerLastName'] . "\n";
    echo "Status: " . $order['orderFulfillmentStatus'] . "\n";
    echo "Created: " . $order['creationDate'] . "\n";
    
    // Line items
    foreach ($order['lineItems'] as $item) {
        echo "  Item: " . $item['title'] . "\n";
        echo "  SKU: " . $item['sku'] . "\n";
        echo "  Quantity: " . $item['quantity'] . "\n";
        echo "  Price: $" . $item['lineItemCost']['value'] . "\n";
    }
    
    // Shipping address
    if (isset($order['fulfillmentStartInstructions'])) {
        $address = $order['fulfillmentStartInstructions'][0]['shippingStep']['shipTo'];
        echo "Ship to: " . $address['fullName'] . "\n";
        echo $address['addressLine1'] . "\n";
        echo $address['city'] . ", " . $address['stateOrProvince'] . " " . $address['postalCode'] . "\n";
    }
    
    echo "---\n";
}
```

### Create Shipping Fulfillment

```php
<?php
class FulfillmentService
{
    public function createShippingFulfillment(string $orderId, array $lineItems, array $shippingInfo): array
    {
        $fulfillmentData = [
            'lineItems' => $lineItems,
            'shippedDate' => now()->toISOString(),
            'shippingCarrierCode' => $shippingInfo['carrier'],
            'trackingNumber' => $shippingInfo['trackingNumber'],
            'shippingMethod' => $shippingInfo['method'],
        ];
        
        try {
            $fulfillment = Ebay::commerce()->createShippingFulfillment($orderId, $fulfillmentData);
            
            return [
                'success' => true,
                'fulfillment_id' => $fulfillment['fulfillmentId'],
                'order_id' => $orderId,
                'tracking_number' => $shippingInfo['trackingNumber'],
            ];
            
        } catch (\Exception $e) {
            return [
                'success' => false,
                'error' => $e->getMessage(),
                'order_id' => $orderId,
            ];
        }
    }
    
    public function getOrderFulfillments(string $orderId): array
    {
        try {
            return Ebay::commerce()->getOrderFulfillments($orderId);
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get fulfillments for order {$orderId}: " . $e->getMessage());
        }
    }
}
```

## Order Status Management

### Order Status Tracking

```php
<?php
class OrderStatusTracker
{
    private const STATUS_MAPPING = [
        'Active' => 'pending',
        'Completed' => 'completed',
        'All' => 'all',
    ];
    
    public function updateOrderStatuses(): array
    {
        $updatedOrders = [];
        
        // Get active orders
        $orders = Ebay::trading()->getOrders([
            'CreateTimeFrom' => now()->subDays(7)->toIso8601String(),
            'OrderStatus' => 'Active',
        ]);
        
        foreach ($orders['OrderArray']['Order'] as $order) {
            $currentStatus = $this->determineOrderStatus($order);
            $previousStatus = $this->getStoredOrderStatus($order['OrderID']);
            
            if ($currentStatus !== $previousStatus) {
                $this->updateOrderStatus($order['OrderID'], $currentStatus);
                $updatedOrders[] = [
                    'order_id' => $order['OrderID'],
                    'previous_status' => $previousStatus,
                    'new_status' => $currentStatus,
                    'updated_at' => now(),
                ];
                
                // Trigger status change events
                $this->handleStatusChange($order, $previousStatus, $currentStatus);
            }
        }
        
        return $updatedOrders;
    }
    
    private function determineOrderStatus(array $order): string
    {
        // Check payment status
        $paymentStatus = $order['CheckoutStatus']['PaymentStatus'] ?? 'Pending';
        
        // Check shipping status
        $shippingStatus = $order['ShippingStatus'] ?? 'NotShipped';
        
        // Determine overall status
        if ($paymentStatus === 'NoPaymentFailure' && $shippingStatus === 'Shipped') {
            return 'completed';
        } elseif ($paymentStatus === 'NoPaymentFailure') {
            return 'paid';
        } elseif ($shippingStatus === 'Shipped') {
            return 'shipped';
        } else {
            return 'pending';
        }
    }
    
    private function handleStatusChange(array $order, string $previousStatus, string $newStatus): void
    {
        // Send notifications
        switch ($newStatus) {
            case 'paid':
                $this->sendPaymentConfirmation($order);
                break;
            case 'shipped':
                $this->sendShippingNotification($order);
                break;
            case 'completed':
                $this->sendCompletionNotification($order);
                $this->requestFeedback($order);
                break;
        }
        
        // Update analytics
        $this->updateOrderAnalytics($order, $previousStatus, $newStatus);
    }
}
```

## Multi-Channel Order Synchronization

### Unified Order Management

```php
<?php
class UnifiedOrderManager
{
    public function syncOrdersFromAllSources(): array
    {
        $syncResults = [
            'ebay_orders' => 0,
            'processed' => 0,
            'errors' => [],
        ];
        
        try {
            // Get eBay orders
            $ebayOrders = $this->getEbayOrders();
            $syncResults['ebay_orders'] = count($ebayOrders);
            
            foreach ($ebayOrders as $order) {
                try {
                    $this->processUnifiedOrder($order);
                    $syncResults['processed']++;
                } catch (\Exception $e) {
                    $syncResults['errors'][] = [
                        'order_id' => $order['OrderID'],
                        'error' => $e->getMessage(),
                    ];
                }
            }
            
        } catch (\Exception $e) {
            $syncResults['errors'][] = [
                'source' => 'ebay_api',
                'error' => $e->getMessage(),
            ];
        }
        
        return $syncResults;
    }
    
    private function processUnifiedOrder(array $ebayOrder): void
    {
        // Check if order already exists
        $existingOrder = $this->findUnifiedOrder($ebayOrder['OrderID'], 'ebay');
        
        if ($existingOrder) {
            $this->updateUnifiedOrder($existingOrder, $ebayOrder);
        } else {
            $this->createUnifiedOrder($ebayOrder);
        }
        
        // Sync inventory
        $this->syncInventoryForOrder($ebayOrder);
        
        // Update customer records
        $this->updateCustomerRecord($ebayOrder);
    }
    
    private function createUnifiedOrder(array $ebayOrder): void
    {
        $unifiedOrder = [
            'source' => 'ebay',
            'source_order_id' => $ebayOrder['OrderID'],
            'customer_email' => $ebayOrder['TransactionArray']['Transaction'][0]['Buyer']['Email'] ?? null,
            'customer_name' => $ebayOrder['BuyerUserID'],
            'status' => $this->mapOrderStatus($ebayOrder['OrderStatus']),
            'total_amount' => $ebayOrder['Total']['#text'],
            'currency' => $ebayOrder['Total']['@attributes']['currencyID'],
            'created_at' => $ebayOrder['CreatedTime'],
            'raw_data' => json_encode($ebayOrder),
        ];
        
        // Create order in unified system
        $orderId = $this->unifiedOrderRepository->create($unifiedOrder);
        
        // Create order items
        foreach ($ebayOrder['TransactionArray']['Transaction'] as $transaction) {
            $this->createUnifiedOrderItem($orderId, $transaction);
        }
    }
}
```

## Best Practices

### 1. Efficient Order Processing

```php
<?php
class EfficientOrderProcessor
{
    public function processOrdersInBatches(int $batchSize = 50): void
    {
        $page = 1;
        $hasMore = true;
        
        while ($hasMore) {
            $orders = $this->getOrderBatch($page, $batchSize);
            
            if (empty($orders)) {
                $hasMore = false;
                continue;
            }
            
            // Process batch
            $this->processOrderBatch($orders);
            
            // Check if there are more orders
            $hasMore = count($orders) === $batchSize;
            $page++;
            
            // Brief pause between batches
            usleep(500000); // 0.5 seconds
        }
    }
    
    private function processOrderBatch(array $orders): void
    {
        foreach ($orders as $order) {
            try {
                $this->processOrder($order);
            } catch (\Exception $e) {
                $this->logOrderProcessingError($order, $e);
            }
        }
    }
}
```

### 2. Error Handling and Retry Logic

```php
<?php
class OrderProcessingService
{
    private const MAX_RETRIES = 3;
    private const RETRY_DELAY = 1000; // milliseconds
    
    public function processOrderWithRetry(array $order): bool
    {
        $retries = 0;
        
        while ($retries < self::MAX_RETRIES) {
            try {
                return $this->processOrder($order);
            } catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
                if ($this->isRetryableError($e) && $retries < self::MAX_RETRIES - 1) {
                    $retries++;
                    $delay = self::RETRY_DELAY * pow(2, $retries - 1); // Exponential backoff
                    usleep($delay * 1000);
                    continue;
                }
                throw $e;
            }
        }
        
        return false;
    }
    
    private function isRetryableError(\Tigusigalpa\Ebay\Exceptions\EbayApiException $e): bool
    {
        $retryableCodes = ['10007', '10008', '21916']; // Internal errors, timeout, etc.
        
        foreach ($e->getErrors() as $error) {
            if (in_array($error['Code'], $retryableCodes)) {
                return true;
            }
        }
        
        return false;
    }
}
```

### 3. Order Validation

```php
<?php
class OrderValidator
{
    public function validateOrder(array $order): array
    {
        $errors = [];
        
        // Validate required fields
        if (!isset($order['OrderID'])) {
            $errors[] = 'Order ID is required';
        }
        
        if (!isset($order['BuyerUserID'])) {
            $errors[] = 'Buyer user ID is required';
        }
        
        if (!isset($order['Total']['#text'])) {
            $errors[] = 'Order total is required';
        }
        
        // Validate transactions
        if (!isset($order['TransactionArray']['Transaction'])) {
            $errors[] = 'Order must contain at least one transaction';
        } else {
            foreach ($order['TransactionArray']['Transaction'] as $transaction) {
                $transactionErrors = $this->validateTransaction($transaction);
                $errors = array_merge($errors, $transactionErrors);
            }
        }
        
        return $errors;
    }
    
    private function validateTransaction(array $transaction): array
    {
        $errors = [];
        
        if (!isset($transaction['Item']['ItemID'])) {
            $errors[] = 'Transaction item ID is required';
        }
        
        if (!isset($transaction['QuantityPurchased']) || $transaction['QuantityPurchased'] <= 0) {
            $errors[] = 'Transaction quantity must be greater than 0';
        }
        
        if (!isset($transaction['TransactionPrice']['#text']) || $transaction['TransactionPrice']['#text'] <= 0) {
            $errors[] = 'Transaction price must be greater than 0';
        }
        
        return $errors;
    }
}
```

## Monitoring and Analytics

### Order Metrics

```php
<?php
class OrderAnalyticsService
{
    public function getOrderMetrics(string $period = '30d'): array
    {
        $metrics = [
            'total_orders' => 0,
            'total_revenue' => 0,
            'average_order_value' => 0,
            'orders_by_status' => [],
            'top_products' => [],
            'daily_orders' => [],
        ];
        
        $orders = $this->getOrdersByPeriod($period);
        
        foreach ($orders as $order) {
            $metrics['total_orders']++;
            $metrics['total_revenue'] += $order['Total']['#text'];
            
            // Status breakdown
            $status = $order['OrderStatus'];
            $metrics['orders_by_status'][$status] = ($metrics['orders_by_status'][$status] ?? 0) + 1;
            
            // Product analysis
            foreach ($order['TransactionArray']['Transaction'] as $transaction) {
                $itemId = $transaction['Item']['ItemID'];
                $title = $transaction['Item']['Title'];
                $quantity = $transaction['QuantityPurchased'];
                $revenue = $transaction['TransactionPrice']['#text'] * $quantity;
                
                if (!isset($metrics['top_products'][$itemId])) {
                    $metrics['top_products'][$itemId] = [
                        'title' => $title,
                        'quantity' => 0,
                        'revenue' => 0,
                    ];
                }
                
                $metrics['top_products'][$itemId]['quantity'] += $quantity;
                $metrics['top_products'][$itemId]['revenue'] += $revenue;
            }
        }
        
        // Calculate averages
        if ($metrics['total_orders'] > 0) {
            $metrics['average_order_value'] = $metrics['total_revenue'] / $metrics['total_orders'];
        }
        
        // Sort top products by revenue
        uasort($metrics['top_products'], fn($a, $b) => $b['revenue'] <=> $a['revenue']);
        $metrics['top_products'] = array_slice($metrics['top_products'], 0, 10, true);
        
        return $metrics;
    }
}
```

## Next Steps

After mastering order management:

1. [Learn inventory management](15-Commerce-Inventory-API.md)
2. [Implement fulfillment workflows](16-Order-Fulfillment.md)
3. [Build customer management systems](34-Customer-Management.md)
4. [Set up analytics and reporting](25-Monitoring-and-Metrics.md)

## Additional Resources

- [Trading API Order Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/GetOrders.html)
- [Commerce API Fulfillment Documentation](https://developer.ebay.com/api-docs/sell/fulfillment/static/overview.html)
- [Error Handling Guide](09-Exception-Handling.md)
