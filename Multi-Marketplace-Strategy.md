## Overview

Selling across multiple eBay marketplaces can significantly increase your reach and sales potential. This guide covers strategies, technical implementation, and best practices for managing international sales on eBay's 20+ marketplaces.

## Supported Marketplaces

### Complete Marketplace List

| Site Code | Country | Currency | Language | eBay Domain |
|-----------|---------|----------|----------|-------------|
| US | United States | USD | English | ebay.com |
| UK | United Kingdom | GBP | English | ebay.co.uk |
| DE | Germany | EUR | German | ebay.de |
| FR | France | EUR | French | ebay.fr |
| IT | Italy | EUR | Italian | ebay.it |
| ES | Spain | EUR | Spanish | ebay.es |
| CA | Canada | CAD | English/French | ebay.ca |
| AU | Australia | AUD | English | ebay.com.au |
| AT | Austria | EUR | German | ebay.at |
| BE | Belgium | EUR | French/Dutch | ebay.be |
| CH | Switzerland | CHF | German/French/Italian | ebay.ch |
| NL | Netherlands | EUR | Dutch | ebay.nl |
| IE | Ireland | EUR | English | ebay.ie |
| IN | India | INR | English | ebay.in |
| PH | Philippines | PHP | English | ebay.ph |
| SG | Singapore | SGD | English | ebay.sg |
| MY | Malaysia | MYR | English | ebay.com.my |
| HK | Hong Kong | HKD | English/Chinese | ebay.com.hk |
| TW | Taiwan | TWD | Chinese | ebay.com.tw |
| PL | Poland | PLN | Polish | allegro.pl (eBay partner) |
| IE | Ireland | EUR | English | ebay.ie |

### Using Site Enums

```php
<?php
use Tigusigalpa\Ebay\Enums\Site;

// Access marketplace information
$usSite = Site::US;
echo $usSite->title();        // "United States"
echo $usSite->country();      // "US"
echo $usSite->currency();     // USD object
echo $usSite->language();     // "en"
echo $usSite->domain();       // "ebay.com"
echo $usSite->url();          // "https://www.ebay.com"

// Get all marketplaces
$allSites = Site::all();
foreach ($allSites as $site) {
    echo "{$site->code()}: {$site->title()} ({$site->currency()->code()})\n";
}

// Filter by currency
$eurSites = Site::whereCurrency('EUR');
foreach ($eurSites as $site) {
    echo "Euro marketplace: {$site->title()}\n";
}
```

## Strategic Considerations

### Market Selection Criteria

#### 1. Market Size and Opportunity
```php
<?php
class MarketplaceAnalyzer
{
    public function analyzeMarketOpportunities(): array
    {
        $opportunities = [
            'US' => [
                'population' => 331000000,
                'gdp_per_capita' => 69287,
                'internet_penetration' => 0.90,
                'ecommerce_market_size' => 905000000000, // USD
                'competition_level' => 'High',
                'english_speaking' => true,
                'opportunity_score' => 9.5,
            ],
            'UK' => [
                'population' => 67000000,
                'gdp_per_capita' => 42330,
                'internet_penetration' => 0.95,
                'ecommerce_market_size' => 141000000000, // USD
                'competition_level' => 'High',
                'english_speaking' => true,
                'opportunity_score' => 8.8,
            ],
            'DE' => [
                'population' => 83000000,
                'gdp_per_capita' => 46259,
                'internet_penetration' => 0.89,
                'ecommerce_market_size' => 143000000000, // USD
                'competition_level' => 'Medium',
                'english_speaking' => false,
                'opportunity_score' => 8.5,
            ],
            // ... more markets
        ];
        
        return $opportunities;
    }
    
    public function recommendMarkplaces(array $yourProducts, array yourCapabilities): array
    {
        $recommendations = [];
        
        foreach ($this->analyzeMarketOpportunities() as $siteCode => $market) {
            $score = $market['opportunity_score'];
            
            // Adjust based on product fit
            if ($this->productsFitMarket($yourProducts, $siteCode)) {
                $score += 1.0;
            } else {
                $score -= 0.5;
            }
            
            // Adjust based on capabilities
            if ($this->canSupportMarket($yourCapabilities, $siteCode)) {
                $score += 0.5;
            } else {
                $score -= 1.0;
            }
            
            if ($score > 7.0) {
                $recommendations[$siteCode] = [
                    'market' => $market,
                    'score' => $score,
                    'reasons' => $this->getRecommendationReasons($siteCode, $yourProducts, $yourCapabilities),
                ];
            }
        }
        
        // Sort by score
        uasort($recommendations, fn($a, $b) => $b['score'] <=> $a['score']);
        
        return $recommendations;
    }
}
```

#### 2. Product-Market Fit Analysis

```php
<?php
class ProductMarketFitAnalyzer
{
    public function analyzeProductFit(array $product, string $siteCode): array
    {
        $site = Site::fromCode($siteCode);
        
        $analysis = [
            'site_code' => $siteCode,
            'currency_compatibility' => $this->checkCurrencyCompatibility($product, $site),
            'shipping_feasibility' => $this->checkShippingFeasibility($product, $site),
            'regulatory_compliance' => $this->checkRegulatoryCompliance($product, $site),
            'cultural_fit' => $this->checkCulturalFit($product, $site),
            'competition_level' => $this->assessCompetition($product, $site),
            'overall_score' => 0,
        ];
        
        // Calculate overall score
        $weights = [
            'currency_compatibility' => 0.2,
            'shipping_feasibility' => 0.25,
            'regulatory_compliance' => 0.3,
            'cultural_fit' => 0.15,
            'competition_level' => 0.1,
        ];
        
        $analysis['overall_score'] = 
            $analysis['currency_compatibility']['score'] * $weights['currency_compatibility'] +
            $analysis['shipping_feasibility']['score'] * $weights['shipping_feasibility'] +
            $analysis['regulatory_compliance']['score'] * $weights['regulatory_compliance'] +
            $analysis['cultural_fit']['score'] * $weights['cultural_fit'] +
            $analysis['competition_level']['score'] * $weights['competition_level'];
        
        return $analysis;
    }
    
    private function checkCurrencyCompatibility(array $product, Site $site): array
    {
        $targetCurrency = $site->currency()->code();
        $baseCurrency = $product['currency'] ?? 'USD';
        
        // Check if pricing can be converted effectively
        $exchangeRate = $this->getExchangeRate($baseCurrency, $targetCurrency);
        $convertedPrice = $product['price'] * $exchangeRate;
        
        // Check if converted price is reasonable for the market
        $minPrice = $this->getMinimumPriceForMarket($site);
        $maxPrice = $this->getMaximumPriceForMarket($site, $product['category']);
        
        $score = 0;
        $issues = [];
        
        if ($convertedPrice < $minPrice) {
            $score -= 0.5;
            $issues[] = "Price too low for {$site->title()} market";
        }
        
        if ($convertedPrice > $maxPrice) {
            $score -= 0.3;
            $issues[] = "Price may be too high for {$site->title()} market";
        }
        
        // Check price points
        $pricePoints = $this->getCommonPricePoints($site);
        $nearestPricePoint = $this->findNearestPricePoint($convertedPrice, $pricePoints);
        
        if (abs($convertedPrice - $nearestPricePoint) / $convertedPrice > 0.1) {
            $score -= 0.2;
            $issues[] = "Price doesn't align with common price points in {$site->title()}";
        } else {
            $score += 0.3;
        }
        
        return [
            'score' => max(0, min(1, $score + 0.5)), // Normalize to 0-1
            'converted_price' => $convertedPrice,
            'recommended_price' => $nearestPricePoint,
            'issues' => $issues,
        ];
    }
}
```

## Technical Implementation

### Multi-Marketplace Configuration

```php
<?php
// config/ebay-multi-marketplace.php
return [
    'default_marketplace' => 'US',
    
    'marketplaces' => [
        'US' => [
            'site_id' => 0,
            'currency' => 'USD',
            'language' => 'en',
            'domain' => 'ebay.com',
            'api_endpoint' => 'https://api.ebay.com',
            'sandbox_endpoint' => 'https://api.sandbox.ebay.com',
            'categories' => [
                'default' => '20081', // General category
                'electronics' => '293',
                'clothing' => '11450',
            ],
            'shipping' => [
                'domestic_carriers' => ['USPS', 'UPS', 'FedEx'],
                'international_carriers' => ['USPS', 'UPS', 'FedEx'],
                'free_shipping_threshold' => 35.00,
            ],
            'payment' => [
                'methods' => ['PayPal'],
                'paypal_required' => true,
            ],
        ],
        
        'UK' => [
            'site_id' => 3,
            'currency' => 'GBP',
            'language' => 'en',
            'domain' => 'ebay.co.uk',
            'api_endpoint' => 'https://api.ebay.com',
            'sandbox_endpoint' => 'https://api.sandbox.ebay.com',
            'categories' => [
                'default' => '20081',
                'electronics' => '293',
                'clothing' => '11450',
            ],
            'shipping' => [
                'domestic_carriers' => ['Royal Mail', 'DPD', 'UPS'],
                'international_carriers' => ['Royal Mail', 'DPD', 'UPS'],
                'free_shipping_threshold' => 25.00,
            ],
            'payment' => [
                'methods' => ['PayPal'],
                'paypal_required' => true,
            ],
        ],
        
        'DE' => [
            'site_id' => 77,
            'currency' => 'EUR',
            'language' => 'de',
            'domain' => 'ebay.de',
            'api_endpoint' => 'https://api.ebay.com',
            'sandbox_endpoint' => 'https://api.sandbox.ebay.com',
            'categories' => [
                'default' => '20081',
                'electronics' => '293',
                'clothing' => '11450',
            ],
            'shipping' => [
                'domestic_carriers' => ['DHL', 'Hermes', 'DPD'],
                'international_carriers' => ['DHL', 'DPD', 'UPS'],
                'free_shipping_threshold' => 29.00,
            ],
            'payment' => [
                'methods' => ['PayPal', 'Sofort'],
                'paypal_required' => false,
            ],
        ],
    ],
];
```

### Multi-Marketplace Manager

```php
<?php
class MultiMarketplaceManager
{
    private array $marketplaces;
    private array $exchangeRates;
    
    public function __construct()
    {
        $this->marketplaces = config('ebay-multi-marketplace.marketplaces');
        $this->exchangeRates = $this->loadExchangeRates();
    }
    
    public function createListingAcrossMarketplaces(array $product, array $targetMarketplaces): array
    {
        $results = [];
        
        foreach ($targetMarketplaces as $siteCode) {
            try {
                $listingData = $this->adaptProductForMarketplace($product, $siteCode);
                $result = $this->createListing($siteCode, $listingData);
                
                $results[$siteCode] = [
                    'success' => true,
                    'item_id' => $result['ItemID'],
                    'listing_url' => $result['ListingDetails']['ViewItemURL'],
                    'price' => $listingData['StartPrice'],
                    'currency' => $this->marketplaces[$siteCode]['currency'],
                ];
                
            } catch (\Exception $e) {
                $results[$siteCode] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $results;
    }
    
    private function adaptProductForMarketplace(array $product, string $siteCode): array
    {
        $marketplace = $this->marketplaces[$siteCode];
        
        // Convert currency
        $targetCurrency = $marketplace['currency'];
        $baseCurrency = $product['currency'] ?? 'USD';
        $exchangeRate = $this->exchangeRates[$baseCurrency][$targetCurrency] ?? 1.0;
        
        $convertedPrice = round($product['price'] * $exchangeRate, 2);
        
        // Adjust price for market
        $adjustedPrice = $this->adjustPriceForMarket($convertedPrice, $siteCode);
        
        // Translate title and description
        $translatedTitle = $this->translateText($product['title'], $marketplace['language']);
        $translatedDescription = $this->translateText($product['description'], $marketplace['language']);
        
        // Get marketplace-specific category
        $category = $this->getMarketplaceCategory($product['category'], $siteCode);
        
        // Build listing data
        $listingData = [
            'Title' => $translatedTitle,
            'Description' => $this->formatDescriptionForMarket($translatedDescription, $siteCode),
            'PrimaryCategory' => ['CategoryID' => $category],
            'StartPrice' => $adjustedPrice,
            'Quantity' => $product['quantity'],
            'Currency' => $targetCurrency,
            'Country' => $this->getCountryCode($siteCode),
            'Location' => $this->getLocationForMarket($siteCode),
            'DispatchTimeMax' => $this->getDispatchTimeForMarket($siteCode),
            'ListingDuration' => $this->getListingDurationForMarket($siteCode),
            'PaymentMethods' => $marketplace['payment']['methods'],
            'ShippingDetails' => $this->buildShippingDetails($product, $siteCode),
            'ReturnPolicy' => $this->buildReturnPolicy($siteCode),
            'ItemSpecifics' => $this->buildItemSpecificsForMarket($product, $siteCode),
        ];
        
        // Add PayPal email if required
        if ($marketplace['payment']['paypal_required']) {
            $listingData['PayPalEmailAddress'] = $this->getPayPalEmailForMarket($siteCode);
        }
        
        return $listingData;
    }
    
    private function adjustPriceForMarket(float $price, string $siteCode): float
    {
        $marketplace = $this->marketplaces[$siteCode];
        
        // Apply market-specific adjustments
        $adjustments = [
            'US' => 1.00,  // Base market
            'UK' => 0.85,  // UK prices typically lower
            'DE' => 1.10,  // German market accepts higher prices
            'FR' => 1.05,
            'IT' => 0.95,
            'ES' => 0.90,
            'CA' => 1.15,  // Canadian market
            'AU' => 1.20,  // Australian market
        ];
        
        $multiplier = $adjustments[$siteCode] ?? 1.00;
        $adjustedPrice = $price * $multiplier;
        
        // Round to common price points
        return $this->roundToPricePoint($adjustedPrice, $siteCode);
    }
    
    private function buildShippingDetails(array $product, string $siteCode): array
    {
        $marketplace = $this->marketplaces[$siteCode];
        $freeShippingThreshold = $marketplace['shipping']['free_shipping_threshold'];
        
        $shippingDetails = [
            'ShippingType' => 'Flat',
            'ShippingServiceOptions' => [],
        ];
        
        // Domestic shipping
        foreach ($marketplace['shipping']['domestic_carriers'] as $carrier) {
            $cost = $this->calculateShippingCost($product, $carrier, $siteCode, false);
            
            $shippingDetails['ShippingServiceOptions'][] = [
                'ShippingService' => $carrier,
                'ShippingServiceCost' => $cost >= $freeShippingThreshold ? 0 : $cost,
                'ShippingServicePriority' => 1,
                'FreeShipping' => $cost >= $freeShippingThreshold,
            ];
        }
        
        // International shipping
        $internationalServices = [];
        foreach ($marketplace['shipping']['international_carriers'] as $carrier) {
            $cost = $this->calculateShippingCost($product, $carrier, $siteCode, true);
            
            $internationalServices[] = [
                'ShippingService' => $carrier,
                'ShippingServiceCost' => $cost,
                'ShippingServicePriority' => 1,
                'ShipToLocation' => 'Worldwide',
            ];
        }
        
        if (!empty($internationalServices)) {
            $shippingDetails['InternationalShippingServiceOption'] = $internationalServices;
        }
        
        return $shippingDetails;
    }
    
    private function translateText(string $text, string $targetLanguage): string
    {
        if ($targetLanguage === 'en') {
            return $text; // No translation needed
        }
        
        // Use eBay Translation API or external service
        try {
            $translation = Ebay::commerce()->translate(
                text: $text,
                fromLanguage: 'en',
                toLanguage: $targetLanguage,
                context: 'ITEM_TITLE'
            );
            
            return $translation['translation'];
            
        } catch (\Exception $e) {
            // Fallback to original text if translation fails
            return $text;
        }
    }
}
```

## Currency and Pricing Strategy

### Dynamic Pricing Management

```php
<?php
class DynamicPricingManager
{
    private array $exchangeRates;
    private array $marketPricing;
    
    public function __construct()
    {
        $this->exchangeRates = $this->fetchExchangeRates();
        $this->marketPricing = $this->loadMarketPricingData();
    }
    
    public function updatePricesForAllMarketplaces(string $sku): array
    {
        $results = [];
        $baseProduct = $this->getBaseProduct($sku);
        
        foreach ($this->marketPricing as $siteCode => $pricingData) {
            try {
                $newPrice = $this->calculateOptimalPrice($baseProduct, $siteCode);
                
                $result = $this->updateListingPrice($siteCode, $sku, $newPrice);
                
                $results[$siteCode] = [
                    'success' => $result['success'],
                    'old_price' => $result['old_price'],
                    'new_price' => $newPrice,
                    'currency' => $pricingData['currency'],
                    'change_percentage' => $this->calculatePriceChange($result['old_price'], $newPrice),
                ];
                
            } catch (\Exception $e) {
                $results[$siteCode] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $results;
    }
    
    private function calculateOptimalPrice(array $product, string $siteCode): float
    {
        $marketData = $this->marketPricing[$siteCode];
        
        // Convert base price to target currency
        $baseCurrency = $product['currency'];
        $targetCurrency = $marketData['currency'];
        $exchangeRate = $this->exchangeRates[$baseCurrency][$targetCurrency];
        
        $basePriceInTarget = $product['price'] * $exchangeRate;
        
        // Apply market-specific multiplier
        $marketMultiplier = $marketData['price_multiplier'] ?? 1.0;
        $adjustedPrice = $basePriceInTarget * $marketMultiplier;
        
        // Consider competition
        $competitorPrices = $this->getCompetitorPrices($product, $siteCode);
        if (!empty($competitorPrices)) {
            $avgCompetitorPrice = array_sum($competitorPrices) / count($competitorPrices);
            
            // Position relative to competition
            if ($product['quality_score'] > 8) {
                // Premium product - price 10% above average
                $adjustedPrice = max($adjustedPrice, $avgCompetitorPrice * 1.10);
            } elseif ($product['quality_score'] > 6) {
                // Good product - price at average
                $adjustedPrice = $avgCompetitorPrice;
            } else {
                // Budget product - price 10% below average
                $adjustedPrice = min($adjustedPrice, $avgCompetitorPrice * 0.90);
            }
        }
        
        // Apply psychological pricing
        $adjustedPrice = $this->applyPsychologicalPricing($adjustedPrice, $siteCode);
        
        // Ensure minimum margin
        $costInTarget = $product['cost'] * $exchangeRate;
        $minPrice = $costInTarget * ($product['desired_margin'] + 1.0);
        
        return max($adjustedPrice, $minPrice);
    }
    
    private function applyPsychologicalPricing(float $price, string $siteCode): float
    {
        $marketData = $this->marketPricing[$siteCode];
        $currency = $marketData['currency'];
        
        // Different psychological pricing strategies by currency
        switch ($currency) {
            case 'USD':
            case 'CAD':
            case 'AUD':
                // End in .99 or .97
                $cents = ($price * 100) % 100;
                if ($cents > 50) {
                    return floor($price) + 0.99;
                } else {
                    return floor($price) + 0.97;
                }
                
            case 'GBP':
                // End in .99
                return floor($price) + 0.99;
                
            case 'EUR':
                // End in .99 or .95
                $cents = ($price * 100) % 100;
                if ($cents > 70) {
                    return floor($price) + 0.99;
                } else {
                    return floor($price) + 0.95;
                }
                
            default:
                // Round to nearest 0.10
                return round($price * 10) / 10;
        }
    }
}
```

## Localization and Translation

### Content Localization

```php
<?php
class LocalizationManager
{
    private array $translations;
    private array $culturalAdaptations;
    
    public function __construct()
    {
        $this->translations = $this->loadTranslations();
        $this->culturalAdaptations = $this->loadCulturalAdaptations();
    }
    
    public function localizeProduct(array $product, string $siteCode): array
    {
        $market = Site::fromCode($siteCode);
        $language = $market->language();
        
        $localizedProduct = $product;
        
        // Translate text content
        $localizedProduct['title'] = $this->translateText($product['title'], $language);
        $localizedProduct['description'] = $this->translateText($product['description'], $language);
        $localizedProduct['bullet_points'] = $this->translateArray($product['bullet_points'] ?? [], $language);
        
        // Localize measurements
        $localizedProduct = $this->localizeMeasurements($localizedProduct, $siteCode);
        
        // Adapt cultural elements
        $localizedProduct = $this->adaptCulturalElements($localizedProduct, $siteCode);
        
        // Localize images if needed
        $localizedProduct['images'] = $this->localizeImages($product['images'] ?? [], $siteCode);
        
        return $localizedProduct;
    }
    
    private function localizeMeasurements(array $product, string $siteCode): array
    {
        $market = Site::fromCode($siteCode);
        
        // Convert measurements based on market preferences
        switch ($market->country()) {
            case 'US':
                // Use imperial units
                $product = $this->convertToImperial($product);
                break;
                
            case 'UK':
                // Mixed system - use imperial for some things
                $product = $this->convertToUKMixed($product);
                break;
                
            default:
                // Use metric system
                $product = $this->convertToMetric($product);
                break;
        }
        
        return $product;
    }
    
    private function adaptCulturalElements(array $product, string $siteCode): array
    {
        $adaptations = $this->culturalAdaptations[$siteCode] ?? [];
        
        // Adapt colors and their meanings
        if (isset($product['color_variations'])) {
            $product['color_variations'] = $this->adaptColors($product['color_variations'], $siteCode);
        }
        
        // Adapt size naming conventions
        if (isset($product['size_variations'])) {
            $product['size_variations'] = $this->adaptSizes($product['size_variations'], $siteCode);
        }
        
        // Adapt product descriptions for cultural preferences
        $product['description'] = $this->adaptDescription($product['description'], $siteCode);
        
        // Add market-specific features
        if (isset($adaptations['additional_features'])) {
            $product['additional_features'] = array_merge(
                $product['additional_features'] ?? [],
                $adaptations['additional_features']
            );
        }
        
        return $product;
    }
    
    private function adaptColors(array $colors, string $siteCode): array
    {
        $colorMappings = [
            'DE' => [
                'Navy' => 'Marineblau',
                'Burgundy' => 'Bordeauxrot',
                'Beige' => 'Beige',
            ],
            'FR' => [
                'Navy' => 'Bleu Marine',
                'Burgundy' => 'Bordeaux',
                'Beige' => 'Beige',
            ],
            // ... more mappings
        ];
        
        $mapping = $colorMappings[$siteCode] ?? [];
        
        foreach ($colors as &$color) {
            if (isset($mapping[$color])) {
                $color = $mapping[$color];
            }
        }
        
        return $colors;
    }
}
```

## Order Management Across Marketplaces

### Unified Order Processing

```php
<?php
class MultiMarketplaceOrderProcessor
{
    public function processOrdersFromAllMarketplaces(): array
    {
        $results = [];
        $marketplaces = Site::all();
        
        foreach ($marketplaces as $marketplace) {
            try {
                $orders = $this->getOrdersFromMarketplace($marketplace->code());
                $processedOrders = [];
                
                foreach ($orders as $order) {
                    $processedOrder = $this->processOrder($order, $marketplace->code());
                    $processedOrders[] = $processedOrder;
                }
                
                $results[$marketplace->code()] = [
                    'success' => true,
                    'orders_processed' => count($processedOrders),
                    'orders' => $processedOrders,
                ];
                
            } catch (\Exception $e) {
                $results[$marketplace->code()] = [
                    'success' => false,
                    'error' => $e->getMessage(),
                ];
            }
        }
        
        return $results;
    }
    
    private function processOrder(array $order, string $siteCode): array
    {
        // Convert currency to base currency for reporting
        $market = Site::fromCode($siteCode);
        $exchangeRate = $this->getExchangeRate($market->currency()->code(), 'USD');
        
        $orderInBaseCurrency = [
            'order_id' => $order['OrderID'],
            'marketplace' => $siteCode,
            'currency' => $market->currency()->code(),
            'original_total' => $order['Total']['#text'],
            'base_currency_total' => $order['Total']['#text'] * $exchangeRate,
            'buyer_info' => $this->localizeBuyerInfo($order['BuyerUserID'], $siteCode),
            'items' => $this->processOrderItems($order, $siteCode),
            'shipping_address' => $this->processShippingAddress($order, $siteCode),
            'payment_status' => $order['CheckoutStatus']['PaymentStatus'] ?? null,
        ];
        
        // Save to unified database
        $this->saveOrderToDatabase($orderInBaseCurrency);
        
        // Trigger marketplace-specific workflows
        $this->triggerMarketplaceWorkflows($orderInBaseCurrency, $siteCode);
        
        return $orderInBaseCurrency;
    }
    
    private function processOrderItems(array $order, string $siteCode): array
    {
        $items = [];
        
        foreach ($order['TransactionArray']['Transaction'] as $transaction) {
            $item = [
                'item_id' => $transaction['Item']['ItemID'],
                'sku' => $transaction['Item']['SKU'] ?? null,
                'title' => $transaction['Item']['Title'],
                'quantity' => $transaction['QuantityPurchased'],
                'unit_price' => $transaction['TransactionPrice']['#text'],
                'total_price' => $transaction['TransactionPrice']['#text'] * $transaction['QuantityPurchased'],
                'variation' => $transaction['Variation']['SKU'] ?? null,
            ];
            
            // Update inventory for this marketplace
            $this->updateInventoryForMarketplace($item, $siteCode);
            
            $items[] = $item;
        }
        
        return $items;
    }
}
```

## Best Practices

### 1. Gradual Market Expansion

```php
<?php
class MarketExpansionPlanner
{
    public function createExpansionRoadmap(array $currentMarkets, array $targetProducts): array
    {
        $roadmap = [];
        $allMarkplaces = Site::all();
        
        // Remove current markets
        $availableMarkets = array_filter($allMarkplaces, function($market) use ($currentMarkets) {
            return !in_array($market->code(), $currentMarkets);
        });
        
        // Score each potential market
        $scoredMarkets = [];
        foreach ($availableMarkplaces as $market) {
            $score = $this->scoreMarketForExpansion($market, $targetProducts);
            if ($score > 6.0) { // Minimum threshold
                $scoredMarkets[$market->code()] = $score;
            }
        }
        
        // Sort by score (highest first)
        arsort($scoredMarkets);
        
        // Create phased expansion plan
        $phases = [
            'phase_1' => array_slice(array_keys($scoredMarkets), 0, 2), // Top 2 markets
            'phase_2' => array_slice(array_keys($scoredMarkets), 2, 3), // Next 3 markets
            'phase_3' => array_slice(array_keys($scoredMarkets), 5, 5), // Next 5 markets
        ];
        
        foreach ($phases as $phase => $markets) {
            $roadmap[$phase] = [
                'markets' => $markets,
                'timeline' => $this->estimateTimeline($phase),
                'investment_required' => $this->estimateInvestment($markets, $targetProducts),
                'expected_roi' => $this->estimateROI($markets, $targetProducts),
                'risks' => $this->identifyRisks($markets),
            ];
        }
        
        return $roadmap;
    }
}
```

### 2. Performance Monitoring

```php
<?php
class MultiMarketplaceAnalytics
{
    public function getMarketplacePerformance(string $period = '30d'): array
    {
        $performance = [];
        
        foreach (Site::all() as $marketplace) {
            $siteCode = $marketplace->code();
            
            $performance[$siteCode] = [
                'marketplace' => $marketplace->title(),
                'currency' => $marketplace->currency()->code(),
                'orders' => $this->getOrderCount($siteCode, $period),
                'revenue' => $this->getRevenue($siteCode, $period),
                'profit' => $this->getProfit($siteCode, $period),
                'conversion_rate' => $this->getConversionRate($siteCode, $period),
                'average_order_value' => $this->getAverageOrderValue($siteCode, $period),
                'top_products' => $this->getTopProducts($siteCode, $period, 5),
                'performance_score' => 0,
            ];
            
            // Calculate performance score
            $performance[$siteCode]['performance_score'] = 
                $this->calculatePerformanceScore($performance[$siteCode]);
        }
        
        // Sort by performance score
        uasort($performance, fn($a, $b) => $b['performance_score'] <=> $a['performance_score']);
        
        return $performance;
    }
}
```

## Next Steps

After mastering multi-marketplace strategy:

1. [Learn batch operations](21-Batch-Operations.md)
2. [Implement currency management](24-Performance-Best-Practices.md)
3. [Build analytics dashboard](25-Monitoring-and-Metrics.md)
4. [Set up automated workflows](27-Custom-Artisan-Commands.md)

## Additional Resources

- [eBay International Selling Guide](https://www.ebay.com/help/selling/international-selling)
- [Currency Conversion API](https://developer.ebay.com/api-docs/commerce/currency-conversion)
- [Marketplace-Specific Policies](https://www.ebay.com/help/policies)
- [Cross-Border Trade Regulations](https://developer.ebay.com/sell/cross-border-trade)
