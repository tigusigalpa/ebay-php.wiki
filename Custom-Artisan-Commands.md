## Overview

Laravel Artisan commands provide powerful automation capabilities for eBay operations. This guide covers creating custom commands for common eBay tasks like inventory synchronization, order processing, and listing management.

## Built-in Commands

The eBay PHP/Laravel SDK includes several built-in Artisan commands:

### Available Commands

```bash
# List all eBay commands
php artisan list | grep ebay

# Built-in commands:
php artisan ebay:ping                    # Test eBay API connection
php artisan ebay:sync-orders             # Sync orders from eBay
php artisan ebay:sync-inventory          # Sync inventory items
php artisan ebay:update-listings         # Update existing listings
php artisan ebay:get-categories          # Fetch category tree
php artisan ebay:validate-tokens         # Validate OAuth tokens
```

### Command Examples

```bash
# Test connection to eBay API
php artisan ebay:ping --sandbox

# Sync orders from last 7 days
php artisan ebay:sync-orders --days=7 --status=Active

# Sync inventory with local database
php artisan ebay:sync-inventory --batch-size=50

# Update prices for all listings
php artisan ebay:update-listings --field=price --source=database

# Get categories for specific marketplace
php artisan ebay:get-categories --site=US --level=3
```

## Creating Custom Commands

### Basic Command Structure

```php
<?php
// app/Console/Commands/EbaySyncListings.php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use Tigusigalpa\Ebay\Facades\Ebay;

class EbaySyncListings extends Command
{
    protected $signature = 'ebay:sync-listings 
                           {--batch-size=50 : Number of listings to process per batch}
                           {--force : Force sync even if recently updated}
                           {--dry-run : Show what would be synced without making changes}';

    protected $description = 'Synchronize eBay listings with local database';

    public function handle(): int
    {
        $this->info('Starting eBay listings synchronization...');

        $batchSize = $this->option('batch-size');
        $force = $this->option('force');
        $dryRun = $this->option('dry-run');

        try {
            $syncResults = $this->performSync($batchSize, $force, $dryRun);
            $this->displayResults($syncResults);

            return Command::SUCCESS;
        } catch (\Exception $e) {
            $this->error('Sync failed: ' . $e->getMessage());
            return Command::FAILURE;
        }
    }

    private function performSync(int $batchSize, bool $force, bool $dryRun): array
    {
        $results = [
            'processed' => 0,
            'updated' => 0,
            'created' => 0,
            'errors' => [],
        ];

        // Get local products that need syncing
        $products = $this->getProductsToSync($force);

        $this->info("Found " . count($products) . " products to sync");

        // Process in batches
        $batches = array_chunk($products, $batchSize);
        $progressBar = $this->output->createProgressBar(count($products));
        $progressBar->start();

        foreach ($batches as $batch) {
            foreach ($batch as $product) {
                try {
                    $result = $this->syncProduct($product, $dryRun);
                    
                    $results['processed']++;
                    
                    if ($result['action'] === 'updated') {
                        $results['updated']++;
                    } elseif ($result['action'] === 'created') {
                        $results['created']++;
                    }

                } catch (\Exception $e) {
                    $results['errors'][] = [
                        'product_id' => $product->id,
                        'error' => $e->getMessage(),
                    ];
                }

                $progressBar->advance();
            }

            // Brief pause between batches to respect rate limits
            usleep(500000); // 0.5 seconds
        }

        $progressBar->finish();
        $this->newLine();

        return $results;
    }

    private function getProductsToSync(bool $force): \Illuminate\Support\Collection
    {
        $query = \App\Models\Product::where('active', true);

        if (!$force) {
            // Only get products updated in the last 24 hours
            $query->where('updated_at', '>', now()->subDay());
        }

        return $query->get();
    }

    private function syncProduct(\App\Models\Product $product, bool $dryRun): array
    {
        // Check if listing exists on eBay
        $existingListing = $this->findEbayListing($product->sku);

        if ($existingListing) {
            if ($this->needsUpdate($product, $existingListing)) {
                if (!$dryRun) {
                    $this->updateEbayListing($existingListing['item_id'], $product);
                }
                return ['action' => 'updated', 'sku' => $product->sku];
            }
        } else {
            if (!$dryRun) {
                $this->createEbayListing($product);
            }
            return ['action' => 'created', 'sku' => $product->sku];
        }

        return ['action' => 'skipped', 'sku' => $product->sku];
    }

    private function displayResults(array $results): void
    {
        $this->info('Sync Results:');
        $this->info("  Processed: {$results['processed']}");
        $this->info("  Updated: {$results['updated']}");
        $this->info("  Created: {$results['created']}");

        if (!empty($results['errors'])) {
            $this->warn('Errors:');
            foreach ($results['errors'] as $error) {
                $this->warn("  Product {$error['product_id']}: {$error['error']}");
            }
        }
    }
}
```

### Advanced Command with Scheduling

```php
<?php
// app/Console/Commands/EbayOrderProcessor.php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;
use Tigusigalpa\Ebay\Facades\Ebay;

class EbayOrderProcessor extends Command
{
    protected $signature = 'ebay:process-orders 
                           {--hours=2 : Process orders from last N hours}
                           {--auto-fulfill : Automatically fulfill orders with stock}
                           {--notify : Send notifications for processed orders}
                           {--queue=default : Queue name for background processing}';

    protected $description = 'Process and fulfill eBay orders';

    public function handle(): int
    {
        $hours = $this->option('hours');
        $autoFulfill = $this->option('auto-fulfill');
        $notify = $this->option('notify');
        $queue = $this->option('queue');

        $this->info("Processing orders from last {$hours} hours...");

        try {
            $orders = $this->getOrdersToProcess($hours);
            $this->processOrders($orders, $autoFulfill, $notify, $queue);

            $this->info("Processed " . count($orders) . " orders successfully");
            return Command::SUCCESS;

        } catch (\Exception $e) {
            Log::error('eBay order processing failed', [
                'error' => $e->getMessage(),
                'hours' => $hours,
            ]);

            $this->error('Order processing failed: ' . $e->getMessage());
            return Command::FAILURE;
        }
    }

    private function getOrdersToProcess(int $hours): array
    {
        $orders = Ebay::trading()->getOrders([
            'CreateTimeFrom' => now()->subHours($hours)->toIso8601String(),
            'CreateTimeTo' => now()->toIso8601String(),
            'OrderStatus' => 'Active',
        ]);

        return $orders['OrderArray']['Order'] ?? [];
    }

    private function processOrders(array $orders, bool $autoFulfill, bool $notify, string $queue): void
    {
        foreach ($orders as $order) {
            // Dispatch to queue for background processing
            \App\Jobs\ProcessEbayOrder::dispatch($order, $autoFulfill, $notify)
                ->onQueue($queue);
        }
    }
}
```

## Interactive Commands

### Command with User Interaction

```php
<?php
// app/Console/Commands/EbayListingCreator.php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use Tigusigalpa\Ebay\Facades\Ebay;

class EbayListingCreator extends Command
{
    protected $signature = 'ebay:create-listing {--interactive : Interactive mode}';
    protected $description = 'Create eBay listing interactively';

    public function handle(): int
    {
        if ($this->option('interactive')) {
            return $this->interactiveMode();
        }

        return $this->nonInteractiveMode();
    }

    private function interactiveMode(): int
    {
        $this->info('eBay Listing Creator - Interactive Mode');

        // Get product information
        $title = $this->ask('What is the listing title?');
        $price = $this->ask('What is the price?', 0);
        $quantity = $this->ask('How many items?', 1);
        $categoryId = $this->ask('What is the category ID?');

        // Get description
        $this->info('Enter listing description (type "END" on a new line when finished):');
        $description = $this->collectMultilineInput();

        // Get shipping details
        $shippingCost = $this->ask('Shipping cost?', 9.99);
        $freeShipping = $this->confirm('Free shipping?', false);

        // Confirm before creating
        $this->table(
            ['Field', 'Value'],
            [
                ['Title', $title],
                ['Price', '$' . $price],
                ['Quantity', $quantity],
                ['Category', $categoryId],
                ['Shipping Cost', $freeShipping ? 'FREE' : '$' . $shippingCost],
            ]
        );

        if (!$this->confirm('Create this listing?')) {
            $this->info('Listing creation cancelled');
            return Command::SUCCESS;
        }

        // Create the listing
        return $this->createListing([
            'title' => $title,
            'price' => (float) $price,
            'quantity' => (int) $quantity,
            'category_id' => $categoryId,
            'description' => $description,
            'shipping_cost' => (float) $shippingCost,
            'free_shipping' => $freeShipping,
        ]);
    }

    private function collectMultilineInput(): string
    {
        $lines = [];
        while (true) {
            $line = $this->ask('');
            if ($line === 'END') {
                break;
            }
            $lines[] = $line;
        }
        return implode("\n", $lines);
    }

    private function createListing(array $data): int
    {
        $this->info('Creating listing...');

        try {
            $listingData = [
                'Title' => $data['title'],
                'Description' => $data['description'],
                'PrimaryCategory' => ['CategoryID' => $data['category_id']],
                'StartPrice' => $data['price'],
                'Quantity' => $data['quantity'],
                'Currency' => 'USD',
                'Country' => 'US',
                'Location' => 'Your Location',
                'DispatchTimeMax' => 3,
                'ListingDuration' => 'Days_30',
                'PaymentMethods' => 'PayPal',
                'PayPalEmailAddress' => 'your-paypal@example.com',
                'ShippingDetails' => [
                    'ShippingType' => 'Flat',
                    'ShippingServiceOptions' => [
                        'ShippingService' => 'USPSPriority',
                        'ShippingServiceCost' => $data['free_shipping'] ? 0 : $data['shipping_cost'],
                        'FreeShipping' => $data['free_shipping'],
                    ],
                ],
            ];

            $response = Ebay::trading()->addFixedPriceItem($listingData);

            $this->info("Listing created successfully!");
            $this->info("Item ID: {$response['ItemID']}");
            $this->info("View URL: {$response['ListingDetails']['ViewItemURL']}");

            return Command::SUCCESS;

        } catch (\Exception $e) {
            $this->error("Failed to create listing: {$e->getMessage()}");
            return Command::FAILURE;
        }
    }
}
```

## Scheduling Commands

### Task Scheduling

```php
<?php
// app/Console/Kernel.php
namespace App\Console;

use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Console\Kernel as ConsoleKernel;

class Kernel extends ConsoleKernel
{
    protected function schedule(Schedule $schedule): void
    {
        // Sync orders every 30 minutes
        $schedule->command('ebay:process-orders --hours=0.5 --auto-fulfill')
                 ->everyThirtyMinutes()
                 ->withoutOverlapping()
                 ->runInBackground()
                 ->appendOutputTo(storage_path('logs/ebay-orders.log'));

        // Sync inventory every 2 hours
        $schedule->command('ebay:sync-inventory --batch-size=100')
                 ->everyTwoHours()
                 ->withoutOverlapping()
                 ->runInBackground()
                 ->appendOutputTo(storage_path('logs/ebay-inventory.log'));

        // Update listings daily at 2 AM
        $schedule->command('ebay:update-listings --field=price')
                 ->dailyAt('02:00')
                 ->withoutOverlapping()
                 ->appendOutputTo(storage_path('logs/ebay-listings.log'));

        // Validate tokens weekly
        $schedule->command('ebay:validate-tokens')
                 ->weekly()
                 ->mondaysAt('09:00')
                 ->emailOutputTo(['admin@example.com']);

        // Get categories monthly (they don't change often)
        $schedule->command('ebay:get-categories --site=US')
                 ->monthly()
                 ->appendOutputTo(storage_path('logs/ebay-categories.log'));
    }
}
```

### Conditional Scheduling

```php
<?php
// Advanced scheduling with conditions
protected function schedule(Schedule $schedule): void
{
    // Only run on weekdays
    $schedule->command('ebay:sync-orders --auto-fulfill')
             ->weekdays()
             ->everyThirtyMinutes()
             ->when(function () {
                 // Only if eBay API is accessible
                 try {
                     Ebay::ping();
                     return true;
                 } catch (\Exception $e) {
                     return false;
                 }
             });

    // Run during business hours only
    $schedule->command('ebay:update-listings')
             ->weekdays()
             ->between('9:00', '17:00')
             ->timezone('America/New_York');

    // Skip if already running
    $schedule->command('ebay:sync-inventory')
             ->everyTwoHours()
             ->skip(function () {
                 // Skip if system is under heavy load
                 return $this->isSystemUnderHeavyLoad();
             });
}
```

## Command Testing

### Unit Testing Commands

```php
<?php
// tests/Unit/Commands/EbaySyncListingsTest.php
namespace Tests\Unit\Commands;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tigusigalpa\Ebay\Facades\Ebay;

class EbaySyncListingsTest extends TestCase
{
    use RefreshDatabase;

    public function test_sync_command_processes_products(): void
    {
        // Create test products
        $products = \App\Models\Product::factory()->count(3)->create();

        // Mock eBay API
        Ebay::shouldReceive('trading->getItem')
            ->andReturn(['Item' => ['ItemID' => '12345']]);

        Ebay::shouldReceive('trading->reviseItem')
            ->andReturn(['Ack' => 'Success']);

        // Run the command
        $this->artisan('ebay:sync-listings --dry-run')
             ->assertExitCode(Command::SUCCESS);

        // Assert output contains expected information
        $this->expectOutputString('Found 3 products to sync');
    }

    public function test_sync_command_handles_errors_gracefully(): void
    {
        // Create test product
        $product = \App\Models\Product::factory()->create();

        // Mock eBay API to throw exception
        Ebay::shouldReceive('trading->getItem')
            ->andThrow(new \Exception('API Error'));

        // Run the command and expect failure
        $this->artisan('ebay:sync-listings')
             ->assertExitCode(Command::FAILURE);
    }
}
```

## Best Practices

### 1. Error Handling and Logging

```php
<?php
class RobustEbayCommand extends Command
{
    protected function safelyExecute(callable $operation): bool
    {
        try {
            $operation();
            return true;
        } catch (\Tigusigalpa\Ebay\Exceptions\EbayApiException $e) {
            $this->handleEbayApiError($e);
            return false;
        } catch (\Exception $e) {
            $this->handleGenericError($e);
            return false;
        }
    }

    private function handleEbayApiException(\Tigusigalpa\Ebay\Exceptions\EbayApiException $e): void
    {
        $this->error("eBay API Error: {$e->getMessage()}");
        
        foreach ($e->getErrors() as $error) {
            $this->error("  [{$error['Code']}] {$error['LongMessage']}");
        }

        // Log for debugging
        Log::error('eBay API command error', [
            'command' => $this->getName(),
            'errors' => $e->getErrors(),
        ]);
    }

    private function handleGenericError(\Exception $e): void
    {
        $this->error("Unexpected error: {$e->getMessage()}");
        
        Log::error('Command error', [
            'command' => $this->getName(),
            'error' => $e->getMessage(),
            'trace' => $e->getTraceAsString(),
        ]);
    }
}
```

### 2. Rate Limiting

```php
<?php
class RateLimitedCommand extends Command
{
    private $lastCallTime = 0;
    private const MIN_INTERVAL = 200; // milliseconds

    protected function respectRateLimit(): void
    {
        $now = microtime(true);
        $timeSinceLastCall = ($now - $this->lastCallTime) * 1000;

        if ($timeSinceLastCall < self::MIN_INTERVAL) {
            $sleepTime = self::MIN_INTERVAL - $timeSinceLastCall;
            usleep($sleepTime * 1000);
        }

        $this->lastCallTime = microtime(true);
    }

    protected function callEbaySafely(callable $apiCall)
    {
        $this->respectRateLimit();
        return $apiCall();
    }
}
```

### 3. Progress Indicators

```php
<?php
class ProgressAwareCommand extends Command
{
    protected function createProgressBar(int $steps): \Symfony\Component\Console\Helper\ProgressBar
    {
        $progressBar = $this->output->createProgressBar($steps);
        $progressBar->setFormat(
            '%current%/%max% [%bar%] %percent:3s%% %elapsed:6s%/%estimated:-6s% %memory:6s%'
        );
        
        return $progressBar;
    }

    protected function showProgress(string $task, int $current, int $total): void
    {
        $percentage = $total > 0 ? ($current / $total) * 100 : 0;
        $this->line("{$task}: {$current}/{$total} ({$percentage:.1f}%)");
    }
}
```

## Command Registration

### Registering Custom Commands

```php
<?php
// app/Console/Kernel.php
protected $commands = [
    \App\Console\Commands\EbaySyncListings::class,
    \App\Console\Commands\EbayOrderProcessor::class,
    \App\Console\Commands\EbayListingCreator::class,
    \App\Console\Commands\EbayInventoryManager::class,
];
```

### Auto-discovery (Laravel 8+)

```php
<?php
// composer.json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "App\\Console\\Commands\\": "app/Console/Commands"
        }
    }
}
```

## Next Steps

After mastering Artisan commands:

1. [Learn Laravel best practices](29-Laravel-Best-Practices.md)
2. [Implement queue jobs for background processing](16-Order-Fulfillment.md)
3. [Set up monitoring and alerting](25-Monitoring-and-Metrics.md)
4. [Build automated workflows](21-Batch-Operations.md)

## Additional Resources

- [Laravel Artisan Console Documentation](https://laravel.com/docs/artisan)
- [Laravel Task Scheduling](https://laravel.com/docs/scheduling)
- [eBay API Rate Limits](https://developer.ebay.com/support/api-call-limits)
