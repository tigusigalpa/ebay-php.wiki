## Overview

Category management is essential for creating successful eBay listings. This guide covers navigating eBay's category hierarchy, retrieving category-specific requirements, and implementing category-based features in your applications.

## Category Hierarchy Navigation

### GetCategories - Browse Category Tree

Retrieve category information for specific marketplaces and levels.

```php
<?php
use Tigusigalpa\Ebay\Facades\Ebay;

class CategoryManager
{
    public function getTopLevelCategories(string $siteId = '0'): array
    {
        try {
            $categories = Ebay::trading()->getCategories([
                'CategorySiteID' => $siteId,
                'LevelLimit' => 1, // Only top-level categories
                'ViewAllNodes' => true,
            ]);
            
            $categoryList = [];
            foreach ($categories['CategoryArray']['Category'] as $category) {
                $categoryList[] = [
                    'category_id' => $category['CategoryID'],
                    'name' => $category['CategoryName'],
                    'level' => $category['CategoryLevel'],
                    'is_leaf' => $category['LeafCategory'] ?? false,
                    'parent_id' => $category['CategoryParentID'][0] ?? null,
                ];
            }
            
            return $categoryList;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get categories: " . $e->getMessage());
        }
    }
    
    public function getCategoryTree(string $siteId = '0', int $maxLevel = 4): array
    {
        try {
            $categories = Ebay::trading()->getCategories([
                'CategorySiteID' => $siteId,
                'LevelLimit' => $maxLevel,
                'ViewAllNodes' => true,
            ]);
            
            return $this->buildCategoryTree($categories['CategoryArray']['Category']);
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get category tree: " . $e->getMessage());
        }
    }
    
    private function buildCategoryTree(array $categories): array
    {
        $tree = [];
        $categoryMap = [];
        
        // First pass: Create category map
        foreach ($categories as $category) {
            $categoryId = $category['CategoryID'];
            $categoryMap[$categoryId] = [
                'id' => $categoryId,
                'name' => $category['CategoryName'],
                'level' => $category['CategoryLevel'],
                'is_leaf' => $category['LeafCategory'] ?? false,
                'parent_id' => $category['CategoryParentID'][0] ?? null,
                'children' => [],
            ];
        }
        
        // Second pass: Build tree structure
        foreach ($categoryMap as $categoryId => $category) {
            if ($category['parent_id'] && isset($categoryMap[$category['parent_id']])) {
                $categoryMap[$category['parent_id']]['children'][] = &$categoryMap[$categoryId];
            } else {
                $tree[] = &$categoryMap[$categoryId];
            }
        }
        
        return $tree;
    }
    
    public function getSubcategories(string $parentCategoryId, string $siteId = '0'): array
    {
        try {
            $categories = Ebay::trading()->getCategories([
                'CategorySiteID' => $siteId,
                'CategoryParent' => $parentCategoryId,
                'LevelLimit' => 1,
                'ViewAllNodes' => true,
            ]);
            
            $subcategories = [];
            foreach ($categories['CategoryArray']['Category'] as $category) {
                $subcategories[] = [
                    'category_id' => $category['CategoryID'],
                    'name' => $category['CategoryName'],
                    'level' => $category['CategoryLevel'],
                    'is_leaf' => $category['LeafCategory'] ?? false,
                ];
            }
            
            return $subcategories;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get subcategories: " . $e->getMessage());
        }
    }
}
```

### Category Search and Discovery

```php
<?php
class CategorySearcher
{
    public function searchCategories(string $query, string $siteId = '0'): array
    {
        // Get all categories and search through them
        $allCategories = $this->getAllCategories($siteId);
        
        $results = [];
        foreach ($allCategories as $category) {
            if (stripos($category['name'], $query) !== false) {
                $results[] = $category;
            }
        }
        
        return $results;
    }
    
    public function getCategoryPath(string $categoryId, string $siteId = '0'): array
    {
        $categoryMap = $this->getCategoryMap($siteId);
        $path = [];
        
        $currentId = $categoryId;
        while ($currentId && isset($categoryMap[$currentId])) {
            $category = $categoryMap[$currentId];
            array_unshift($path, $category);
            $currentId = $category['parent_id'];
        }
        
        return $path;
    }
    
    public function getCategoryBreadcrumbs(string $categoryId, string $siteId = '0'): string
    {
        $path = $this->getCategoryPath($categoryId, $siteId);
        $names = array_column($path, 'name');
        
        return implode(' > ', $names);
    }
    
    private function getAllCategories(string $siteId): array
    {
        static $categories = [];
        
        if (!isset($categories[$siteId])) {
            $manager = new CategoryManager();
            $categories[$siteId] = $manager->getCategoryTree($siteId);
        }
        
        return $this->flattenCategoryTree($categories[$siteId]);
    }
    
    private function flattenCategoryTree(array $tree): array
    {
        $flat = [];
        
        foreach ($tree as $category) {
            $flat[] = $category;
            
            if (!empty($category['children'])) {
                $flat = array_merge($flat, $this->flattenCategoryTree($category['children']));
            }
        }
        
        return $flat;
    }
    
    private function getCategoryMap(string $siteId): array
    {
        $categories = $this->getAllCategories($siteId);
        $map = [];
        
        foreach ($categories as $category) {
            $map[$category['id']] = $category;
        }
        
        return $map;
    }
}
```

## Item Specifics and Requirements

### GetCategorySpecifics - Get Required Item Details

Retrieve required and recommended item specifics for categories.

```php
<?php
class ItemSpecificsManager
{
    public function getCategorySpecifics(string $categoryId): array
    {
        try {
            $specifics = Ebay::trading()->getCategorySpecifics([
                'CategoryID' => $categoryId,
                'MaxValuesPerName' => 10,
                'ReturnAll' => true,
            ]);
            
            $requirements = [];
            foreach ($specifics['Recommendations']['NameRecommendation'] as $specific) {
                $requirement = [
                    'name' => $specific['Name'],
                    'required' => ($specific['MinValues'] ?? 0) > 0,
                    'data_type' => $specific['DataType'] ?? 'Text',
                    'selection_mode' => $specific['SelectionMode'] ?? 'FreeText',
                    'min_values' => $specific['MinValues'] ?? 0,
                    'max_values' => $specific['MaxValues'] ?? 1,
                ];
                
                // Add suggested values if available
                if (isset($specific['ValueRecommendation'])) {
                    $requirement['suggested_values'] = [];
                    foreach ($specific['ValueRecommendation'] as $value) {
                        $requirement['suggested_values'][] = $value['Value'];
                    }
                }
                
                // Add help text if available
                if (isset($specific['ValidationRules']['HelpText'])) {
                    $requirement['help_text'] = $specific['ValidationRules']['HelpText'];
                }
                
                $requirements[] = $requirement;
            }
            
            return [
                'category_id' => $categoryId,
                'requirements' => $requirements,
                'last_updated' => $specifics['UpdateTime'] ?? null,
            ];
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get category specifics: " . $e->getMessage());
        }
    }
    
    public function validateItemSpecifics(string $categoryId, array $itemSpecifics): array
    {
        $requirements = $this->getCategorySpecifics($categoryId);
        $errors = [];
        $warnings = [];
        
        foreach ($requirements['requirements'] as $requirement) {
            $name = $requirement['name'];
            $providedValue = $itemSpecifics[$name] ?? null;
            
            // Check if required value is missing
            if ($requirement['required'] && empty($providedValue)) {
                $errors[] = "Required item specific '{$name}' is missing";
                continue;
            }
            
            if (empty($providedValue)) {
                continue; // Skip validation for empty optional values
            }
            
            // Validate data type
            if (!$this->validateDataType($providedValue, $requirement['data_type'])) {
                $errors[] = "Item specific '{$name}' has invalid data type. Expected: {$requirement['data_type']}";
            }
            
            // Validate value count
            $valueCount = is_array($providedValue) ? count($providedValue) : 1;
            if ($valueCount < $requirement['min_values']) {
                $errors[] = "Item specific '{$name}' requires at least {$requirement['min_values']} values";
            }
            if ($valueCount > $requirement['max_values']) {
                $errors[] = "Item specific '{$name}' allows maximum {$requirement['max_values']} values";
            }
            
            // Check if value is in suggested list (for strict selection modes)
            if ($requirement['selection_mode'] === 'SelectionOnly' && !empty($requirement['suggested_values'])) {
                $values = is_array($providedValue) ? $providedValue : [$providedValue];
                foreach ($values as $value) {
                    if (!in_array($value, $requirement['suggested_values'])) {
                        $warnings[] = "Item specific '{$name}' value '{$value}' is not in suggested list";
                    }
                }
            }
        }
        
        return [
            'valid' => empty($errors),
            'errors' => $errors,
            'warnings' => $warnings,
        ];
    }
    
    private function validateDataType($value, string $dataType): bool
    {
        switch ($dataType) {
            case 'Number':
                return is_numeric($value);
            case 'Date':
                return strtotime($value) !== false;
            case 'URL':
                return filter_var($value, FILTER_VALIDATE_URL) !== false;
            case 'Boolean':
                return in_array(strtolower($value), ['true', 'false', 'yes', 'no', '1', '0']);
            default:
                return true; // Text and other types
        }
    }
}
```

### Category Features and Capabilities

```php
<?php
class CategoryFeaturesManager
{
    public function getCategoryFeatures(string $categoryId, string $siteId = '0'): array
    {
        try {
            $features = Ebay::trading()->getCategoryFeatures([
                'CategoryID' => $categoryId,
                'FeatureIDs' => [
                    'ListingDurations',
                    'PaymentMethods',
                    'ShippingLocations',
                    'ReturnPolicy',
                    'GalleryFeatured',
                    'BestOfferEnabled',
                    'AutoPayEnabled',
                    'DigitalGoodDelivery',
                    'StoreInventoryEnabled',
                ],
                'LevelLimit' => 1,
                'ViewAllNodes' => true,
            ]);
            
            $categoryFeatures = [];
            if (isset($features['Category'])) {
                $category = $features['Category'];
                
                $categoryFeatures = [
                    'category_id' => $categoryId,
                    'listing_durations' => $this->parseListingDurations($category['ListingDuration']),
                    'payment_methods' => $this->parsePaymentMethods($category['PaymentMethods']),
                    'shipping_locations' => $this->parseShippingLocations($category['ShippingLocations']),
                    'return_policy_required' => $category['ReturnPolicyRequired'] ?? false,
                    'best_offer_enabled' => $category['BestOfferEnabled'] ?? false,
                    'auto_pay_enabled' => $category['AutoPayEnabled'] ?? false,
                    'digital_delivery_allowed' => $category['DigitalDeliveryEnabled'] ?? false,
                    'store_inventory_allowed' => $category['StoreInventoryEnabled'] ?? false,
                    'gallery_featured_allowed' => $category['GalleryFeaturedEnabled'] ?? false,
                ];
            }
            
            return $categoryFeatures;
            
        } catch (\Exception $e) {
            throw new \RuntimeException("Failed to get category features: " . $e->getMessage());
        }
    }
    
    private function parseListingDurations($durations): array
    {
        $parsed = [];
        
        if (isset($durations['ListingDuration'])) {
            $durationList = $durations['ListingDuration'];
            if (!isset($durationList[0])) {
                $durationList = [$durationList];
            }
            
            foreach ($durationList as $duration) {
                $parsed[] = [
                    'value' => $duration['Value'],
                    'description' => $duration['Description'] ?? $duration['Value'],
                ];
            }
        }
        
        return $parsed;
    }
    
    private function parsePaymentMethods($methods): array
    {
        $parsed = [];
        
        if (isset($methods['PaymentMethod'])) {
            $methodList = $methods['PaymentMethod'];
            if (!isset($methodList[0])) {
                $methodList = [$methodList];
            }
            
            foreach ($methodList as $method) {
                $parsed[] = [
                    'method' => $method['Value'],
                    'description' => $method['Description'] ?? $method['Value'],
                ];
            }
        }
        
        return $parsed;
    }
    
    private function parseShippingLocations($locations): array
    {
        $parsed = [];
        
        if (isset($locations['ShippingLocation'])) {
            $locationList = $locations['ShippingLocation'];
            if (!isset($locationList[0])) {
                $locationList = [$locationList];
            }
            
            foreach ($locationList as $location) {
                $parsed[] = [
                    'location' => $location['Value'],
                    'description' => $location['Description'] ?? $location['Value'],
                ];
            }
        }
        
        return $parsed;
    }
}
```

## Category-Specific Operations

### Smart Category Selection

```php
<?php
class SmartCategorySelector
{
    public function suggestCategory(string $title, array $keywords = [], string $siteId = '0'): array
    {
        $suggestions = [];
        
        // Method 1: Use eBay's category finder if available
        try {
            $finderResults = $this->useCategoryFinder($title, $keywords, $siteId);
            $suggestions = array_merge($suggestions, $finderResults);
        } catch (\Exception $e) {
            // Fallback to keyword-based search
        }
        
        // Method 2: Keyword-based search
        $keywordResults = $this->searchCategoriesByKeywords($title, $keywords, $siteId);
        $suggestions = array_merge($suggestions, $keywordResults);
        
        // Remove duplicates and sort by relevance
        $suggestions = $this->deduplicateAndSort($suggestions);
        
        return array_slice($suggestions, 0, 10); // Return top 10 suggestions
    }
    
    private function searchCategoriesByKeywords(string $title, array $keywords, string $siteId): array
    {
        $searchTerms = array_merge([$title], $keywords);
        $categoryScores = [];
        
        $searcher = new CategorySearcher();
        $allCategories = $searcher->getAllCategories($siteId);
        
        foreach ($searchTerms as $term) {
            $term = strtolower($term);
            
            foreach ($allCategories as $category) {
                $categoryName = strtolower($category['name']);
                
                // Exact match gets highest score
                if ($categoryName === $term) {
                    $categoryScores[$category['id']] = ($categoryScores[$category['id']] ?? 0) + 100;
                }
                // Contains match gets medium score
                elseif (strpos($categoryName, $term) !== false) {
                    $categoryScores[$category['id']] = ($categoryScores[$category['id']] ?? 0) + 50;
                }
                // Partial match gets low score
                elseif (levenshtein($term, $categoryName) < 5) {
                    $categoryScores[$category['id']] = ($categoryScores[$category['id']] ?? 0) + 10;
                }
            }
        }
        
        // Build suggestions with scores
        $suggestions = [];
        arsort($categoryScores);
        
        foreach ($categoryScores as $categoryId => $score) {
            $category = $this->findCategoryById($categoryId, $allCategories);
            if ($category) {
                $suggestions[] = [
                    'category_id' => $categoryId,
                    'name' => $category['name'],
                    'score' => $score,
                    'path' => $searcher->getCategoryBreadcrumbs($categoryId, $siteId),
                ];
            }
        }
        
        return $suggestions;
    }
    
    private function deduplicateAndSort(array $suggestions): array
    {
        $unique = [];
        $seen = [];
        
        foreach ($suggestions as $suggestion) {
            $key = $suggestion['category_id'];
            if (!isset($seen[$key])) {
                $seen[$key] = true;
                $unique[] = $suggestion;
            } else {
                // Update score if higher
                $index = array_search($key, array_column($unique, 'category_id'));
                if ($index !== false && $suggestion['score'] > $unique[$index]['score']) {
                    $unique[$index]['score'] = $suggestion['score'];
                }
            }
        }
        
        // Sort by score descending
        usort($unique, fn($a, $b) => $b['score'] <=> $a['score']);
        
        return $unique;
    }
}
```

### Category Change Monitoring

```php
<?php
class CategoryMonitor
{
    public function checkForCategoryChanges(string $siteId = '0'): array
    {
        $changes = [
            'new_categories' => [],
            'removed_categories' => [],
            'updated_categories' => [],
        ];
        
        // Get current categories
        $currentCategories = $this->getCurrentCategories($siteId);
        
        // Get stored categories from last check
        $storedCategories = $this->getStoredCategories($siteId);
        
        // Compare and detect changes
        $changes['new_categories'] = $this->findNewCategories($currentCategories, $storedCategories);
        $changes['removed_categories'] = $this->findRemovedCategories($currentCategories, $storedCategories);
        $changes['updated_categories'] = $this->findUpdatedCategories($currentCategories, $storedCategories);
        
        // Store current categories for next comparison
        $this->storeCategories($currentCategories, $siteId);
        
        return $changes;
    }
    
    public function validateCategoryCompatibility(string $categoryId, string $siteId = '0'): array
    {
        $validation = [
            'is_valid' => true,
            'issues' => [],
            'warnings' => [],
        ];
        
        try {
            // Check if category exists
            $categories = Ebay::trading()->getCategories([
                'CategorySiteID' => $siteId,
                'CategoryParent' => $categoryId,
                'LevelLimit' => 1,
            ]);
            
            if (!isset($categories['CategoryArray']['Category'])) {
                $validation['is_valid'] = false;
                $validation['issues'][] = "Category {$categoryId} does not exist or is not accessible";
                return $validation;
            }
            
            // Check if category supports listing
            $features = $this->getCategoryFeaturesManager()->getCategoryFeatures($categoryId, $siteId);
            
            if (empty($features['listing_durations'])) {
                $validation['warnings'][] = "Category may not support standard listing durations";
            }
            
            // Check if category requires item specifics
            $specifics = $this->getItemSpecificsManager()->getCategorySpecifics($categoryId);
            $requiredSpecifics = array_filter($specifics['requirements'], fn($r) => $r['required']);
            
            if (!empty($requiredSpecifics)) {
                $validation['warnings'][] = "Category requires " . count($requiredSpecifics) . " item specifics";
            }
            
        } catch (\Exception $e) {
            $validation['is_valid'] = false;
            $validation['issues'][] = "Error validating category: " . $e->getMessage();
        }
        
        return $validation;
    }
}
```

## Best Practices

### 1. Category Caching

```php
<?php
class CategoryCache
{
    private const CACHE_TTL = 86400; // 24 hours
    
    public function getCachedCategories(string $siteId): ?array
    {
        $cacheKey = "ebay_categories_{$siteId}";
        $cached = cache()->get($cacheKey);
        
        if ($cached && !$this->isCacheExpired($cached)) {
            return $cached['data'];
        }
        
        return null;
    }
    
    public function setCachedCategories(string $siteId, array $categories): void
    {
        $cacheKey = "ebay_categories_{$siteId}";
        
        $cacheData = [
            'data' => $categories,
            'timestamp' => time(),
            'site_id' => $siteId,
        ];
        
        cache()->put($cacheKey, $cacheData, self::CACHE_TTL);
    }
    
    private function isCacheExpired(array $cached): bool
    {
        return (time() - $cached['timestamp']) > self::CACHE_TTL;
    }
}
```

### 2. Category Validation Service

```php
<?php
class CategoryValidationService
{
    public function validateListingCategory(array $listingData): array
    {
        $errors = [];
        
        // Check if category ID is provided
        if (empty($listingData['category_id'])) {
            $errors[] = 'Category ID is required';
            return ['valid' => false, 'errors' => $errors];
        }
        
        // Validate category exists
        try {
            $categoryFeatures = $this->getCategoryFeaturesManager()
                ->getCategoryFeatures($listingData['category_id']);
        } catch (\Exception $e) {
            $errors[] = 'Invalid category ID: ' . $e->getMessage();
            return ['valid' => false, 'errors' => $errors];
        }
        
        // Validate listing type compatibility
        if (isset($listingData['listing_type'])) {
            $this->validateListingType($listingData, $categoryFeatures, $errors);
        }
        
        // Validate payment methods
        if (isset($listingData['payment_methods'])) {
            $this->validatePaymentMethods($listingData, $categoryFeatures, $errors);
        }
        
        // Validate return policy
        if (isset($listingData['return_policy'])) {
            $this->validateReturnPolicy($listingData, $categoryFeatures, $errors);
        }
        
        return [
            'valid' => empty($errors),
            'errors' => $errors,
        ];
    }
    
    private function validateListingType(array $listingData, array $features, array &$errors): void
    {
        $listingType = $listingData['listing_type'];
        
        if ($listingType === 'StoreInventory' && !($features['store_inventory_allowed'] ?? false)) {
            $errors[] = 'Store Inventory listings are not allowed in this category';
        }
    }
    
    private function validatePaymentMethods(array $listingData, array $features, array &$errors): void
    {
        $allowedMethods = array_column($features['payment_methods'], 'method');
        $requestedMethods = $listingData['payment_methods'];
        
        foreach ($requestedMethods as $method) {
            if (!in_array($method, $allowedMethods)) {
                $errors[] = "Payment method '{$method}' is not allowed in this category";
            }
        }
    }
}
```

## Next Steps

After mastering category management:

1. [Learn item specifics validation](11-Item-Listings-Management.md)
2. [Explore Commerce API catalog features](17-Catalog-and-Taxonomy.md)
3. [Implement smart category selection](30-E-commerce-Platform-Integration.md)
4. [Build category-based analytics](25-Monitoring-and-Metrics.md)

## Additional Resources

- [Trading API GetCategories Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/GetCategories.html)
- [Trading API GetCategorySpecifics Documentation](https://developer.ebay.com/devzone/xml/docs/Reference/ebay/GetCategorySpecifics.html)
- [Category Best Practices Guide](https://developer.ebay.com/sell/category-best-practices)
