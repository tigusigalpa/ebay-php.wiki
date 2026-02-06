## Overview

The eBay PHP/Laravel SDK uses OAuth 2.0 for secure authentication with eBay APIs. This guide covers the complete OAuth 2.0 implementation, including token management, automatic refresh, and best practices.

## OAuth 2.0 Flow Overview

eBay implements the **Authorization Code Grant** flow:

```
1. User clicks "Connect to eBay"
2. Redirect to eBay authorization page
3. User grants permission
4. eBay redirects back with authorization code
5. Exchange code for access token
6. Use access token for API calls
7. Refresh token when expired
```

## Step 1: Generate Authorization URL

### Laravel Implementation

```php
<?php
// app/Http/Controllers/EbayController.php
namespace App\Http\Controllers;

use Tigusigalpa\Ebay\Facades\Ebay;
use Illuminate\Http\Request;

class EbayController extends Controller
{
    public function redirectToEbay()
    {
        // Define required scopes
        $scopes = [
            'https://api.ebay.com/oauth/api_scope',                     // Basic access
            'https://api.ebay.com/oauth/api_scope/sell.marketing.readonly',  // Marketing
            'https://api.ebay.com/oauth/api_scope/sell.inventory.readonly',   // Inventory
            'https://api.ebay.com/oauth/api_scope/sell.account.readonly',     // Account
            'https://api.ebay.com/oauth/api_scope/sell.fulfillment.readonly', // Fulfillment
            'https://api.ebay.com/oauth/api_scope/commerce.identity.readonly', // Identity
        ];

        // Generate authorization URL
        $authUrl = Ebay::getConsentUrl(
            scopes: $scopes,
            state: $this->generateState(),
            locale: 'en-US'
        );

        return redirect($authUrl);
    }

    private function generateState(): string
    {
        return bin2hex(random_bytes(16));
    }
}
```

### Standalone PHP Implementation

```php
<?php
use Tigusigalpa\Ebay\Ebay;

$ebay = new Ebay($config);

$scopes = [
    'https://api.ebay.com/oauth/api_scope',
    'https://api.ebay.com/oauth/api_scope/sell.marketing.readonly',
    'https://api.ebay.com/oauth/api_scope/sell.inventory.readonly',
];

$authUrl = $ebay->getConsentUrl(
    scopes: $scopes,
    state: bin2hex(random_bytes(16)),
    locale: 'en-US'
);

header('Location: ' . $authUrl);
exit;
```

## Step 2: Handle OAuth Callback

### Laravel Controller

```php
<?php
// app/Http/Controllers/EbayController.php
public function handleCallback(Request $request)
{
    // Validate state parameter
    if (!$request->has('state') || $request->get('state') !== session('ebay_state')) {
        return back()->with('error', 'Invalid state parameter');
    }

    try {
        // Exchange authorization code for tokens
        $tokens = Ebay::exchangeCodeForToken($request->get('code'));

        // Store tokens securely
        $user = auth()->user();
        $user->update([
            'ebay_access_token' => $tokens['access_token'],
            'ebay_refresh_token' => $tokens['refresh_token'],
            'ebay_token_expires_at' => now()->addSeconds($tokens['expires_in']),
            'ebay_refresh_token_expires_at' => now()->addDays(30), // Refresh tokens typically expire after 30 days
        ]);

        // Set tokens for immediate use
        Ebay::setAccessToken($tokens['access_token'], $user->ebay_token_expires_at);
        Ebay::setRefreshToken($tokens['refresh_token'], $user->ebay_refresh_token_expires_at);

        return redirect('/dashboard')
            ->with('success', 'eBay account connected successfully!');

    } catch (\Exception $e) {
        return back()->with('error', 'Authentication failed: ' . $e->getMessage());
    }
}
```

### Standalone PHP Callback

```php
<?php
// callback.php
require_once 'vendor/autoload.php';

use Tigusigalpa\Ebay\Ebay;

// Validate state parameter
session_start();
if (!isset($_GET['state']) || $_GET['state'] !== $_SESSION['ebay_state']) {
    die('Invalid state parameter');
}

$ebay = new Ebay($config);

try {
    // Exchange code for tokens
    $tokens = $ebay->exchangeCodeForToken($_GET['code']);
    
    // Store tokens (example: in database)
    storeTokensInDatabase($tokens);
    
    echo "Authentication successful!";
    echo "Access Token: " . substr($tokens['access_token'], 0, 20) . "...";
    echo "Expires in: " . $tokens['expires_in'] . " seconds";
    
} catch (\Exception $e) {
    die('Authentication failed: ' . $e->getMessage());
}
```

## Step 3: Token Management

### Setting Tokens for API Calls

```php
<?php
// Laravel - Set tokens from authenticated user
$user = auth()->user();

Ebay::setAccessToken($user->ebay_access_token, $user->ebay_token_expires_at);
Ebay::setRefreshToken($user->ebay_refresh_token, $user->ebay_refresh_token_expires_at);

// Now you can make authenticated API calls
$orders = Ebay::trading()->getOrders();
```

### Automatic Token Refresh

The SDK automatically handles token refresh:

```php
<?php
// When an access token expires, the SDK will:
// 1. Detect the expired token
// 2. Use the refresh token to get a new access token
// 3. Update the stored tokens
// 4. Retry the original request

// No manual refresh needed - it's automatic!
$accountInfo = Ebay::account()->getAccountInfo();
```

### Manual Token Refresh

```php
<?php
// If you need to manually refresh tokens
try {
    $newTokens = Ebay::refreshToken();
    
    // Update stored tokens
    $user->update([
        'ebay_access_token' => $newTokens['access_token'],
        'ebay_token_expires_at' => now()->addSeconds($newTokens['expires_in']),
    ]);
    
    Ebay::setAccessToken($newTokens['access_token'], $user->ebay_token_expires_at);
    
} catch (\Exception $e) {
    // Refresh failed - user needs to re-authenticate
    return redirect('/ebay/authorize');
}
```

## Step 4: Token Storage Strategies

### Database Storage (Recommended)

```php
<?php
// Migration file
// database/migrations/create_ebay_tokens_table.php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up()
    {
        Schema::create('ebay_tokens', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained();
            $table->text('access_token');
            $table->text('refresh_token');
            $table->timestamp('access_token_expires_at');
            $table->timestamp('refresh_token_expires_at');
            $table->string('ebay_user_id');
            $table->timestamps();
        });
    }
};
```

### Model Integration

```php
<?php
// app/Models/EbayToken.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class EbayToken extends Model
{
    protected $fillable = [
        'user_id',
        'access_token',
        'refresh_token',
        'access_token_expires_at',
        'refresh_token_expires_at',
        'ebay_user_id',
    ];

    protected $casts = [
        'access_token_expires_at' => 'datetime',
        'refresh_token_expires_at' => 'datetime',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function isAccessTokenExpired(): bool
    {
        return $this->access_token_expires_at->isPast();
    }

    public function isRefreshTokenExpired(): bool
    {
        return $this->refresh_token_expires_at->isPast();
    }
}
```

### Middleware for Token Management

```php
<?php
// app/Http/Middleware/SetEbayTokens.php
namespace App\Http\Middleware;

use Closure;
use Tigusigalpa\Ebay\Facades\Ebay;

class SetEbayTokens
{
    public function handle($request, Closure $next)
    {
        $user = $request->user();
        
        if ($user && $user->ebayToken) {
            Ebay::setAccessToken(
                $user->ebayToken->access_token,
                $user->ebayToken->access_token_expires_at
            );
            
            Ebay::setRefreshToken(
                $user->ebayToken->refresh_token,
                $user->ebayToken->refresh_token_expires_at
            );
        }
        
        return $next($request);
    }
}
```

## Step 5: Available Scopes

### Full Scope List

| Scope | Description | Required For |
|-------|-------------|--------------|
| `https://api.ebay.com/oauth/api_scope` | Basic access | All applications |
| `https://api.ebay.com/oauth/api_scope/sell.account` | Full account access | Account management |
| `https://api.ebay.com/oauth/api_scope/sell.account.readonly` | Read-only account access | Account info |
| `https://api.ebay.com/oauth/api_scope/sell.inventory` | Full inventory access | Inventory management |
| `https://api.ebay.com/oauth/api_scope/sell.inventory.readonly` | Read-only inventory access | Product info |
| `https://api.ebay.com/oauth/api_scope/sell.fulfillment` | Full fulfillment access | Order processing |
| `https://api.ebay.com/oauth/api_scope/sell.fulfillment.readonly` | Read-only fulfillment access | Order tracking |
| `https://api.ebay.com/oauth/api_scope/sell.marketing` | Full marketing access | Promotions |
| `https://api.ebay.com/oauth/api_scope/sell.marketing.readonly` | Read-only marketing access | Analytics |

### Scope Selection Best Practices

```php
<?php
// For a simple order tracking app
$orderTrackingScopes = [
    'https://api.ebay.com/oauth/api_scope',
    'https://api.ebay.com/oauth/api_scope/sell.fulfillment.readonly',
];

// For a full inventory management system
$inventoryScopes = [
    'https://api.ebay.com/oauth/api_scope',
    'https://api.ebay.com/oauth/api_scope/sell.account',
    'https://api.ebay.com/oauth/api_scope/sell.inventory',
    'https://api.ebay.com/oauth/api_scope/sell.fulfillment',
];

// For read-only analytics dashboard
$analyticsScopes = [
    'https://api.ebay.com/oauth/api_scope',
    'https://api.ebay.com/oauth/api_scope/sell.account.readonly',
    'https://api.ebay.com/oauth/api_scope/sell.inventory.readonly',
    'https://api.ebay.com/oauth/api_scope/sell.fulfillment.readonly',
];
```

## Step 6: Security Best Practices

### State Parameter Security

```php
<?php
// Always use a secure, random state parameter
private function generateSecureState(): string
{
    return hash_hmac('sha256', 
        random_bytes(32), 
        config('app.key')
    );
}

// Store state in session with expiration
session(['ebay_state' => $this->generateSecureState()]);
session(['ebay_state_expires' => now()->addMinutes(10)]);
```

### Token Encryption

```php
<?php
// Encrypt tokens before storing
use Illuminate\Support\Facades\Crypt;

class EbayToken extends Model
{
    public function setAccessTokenAttribute($value)
    {
        $this->attributes['access_token'] = Crypt::encrypt($value);
    }

    public function getAccessTokenAttribute($value)
    {
        return Crypt::decrypt($value);
    }

    public function setRefreshTokenAttribute($value)
    {
        $this->attributes['refresh_token'] = Crypt::encrypt($value);
    }

    public function getRefreshTokenAttribute($value)
    {
        return Crypt::decrypt($value);
    }
}
```

### HTTPS Enforcement

```php
<?php
// Middleware to enforce HTTPS for OAuth routes
class ForceHttpsForOAuth
{
    public function handle($request, Closure $next)
    {
        if ($request->is('ebay/*') && !$request->secure()) {
            return redirect()->secure($request->getRequestUri());
        }
        
        return $next($request);
    }
}
```

## Step 7: Error Handling

### Common OAuth Errors

```php
<?php
use Tigusigalpa\Ebay\Exceptions\AuthenticationException;

try {
    $tokens = Ebay::exchangeCodeForToken($code);
} catch (AuthenticationException $e) {
    switch ($e->getErrorCode()) {
        case 'invalid_request':
            // Invalid authorization code
            return back()->with('error', 'Invalid authorization request');
            
        case 'invalid_client':
            // Invalid client credentials
            return back()->with('error', 'Invalid application credentials');
            
        case 'invalid_grant':
            // Authorization code expired or already used
            return back()->with('error', 'Authorization expired, please try again');
            
        case 'unauthorized_client':
            // Client not authorized for this scope
            return back()->with('error', 'Application not authorized for requested permissions');
            
        default:
            return back()->with('error', 'Authentication failed: ' . $e->getMessage());
    }
}
```

### Token Refresh Failure

```php
<?php
// Handle refresh token failure
try {
    $data = Ebay::trading()->getOrders();
} catch (AuthenticationException $e) {
    if ($e->getErrorCode() === 'invalid_grant') {
        // Refresh token expired - user must re-authenticate
        auth()->user()->ebayToken()->delete();
        
        return redirect('/ebay/authorize')
            ->with('info', 'Your eBay session has expired, please reconnect');
    }
    
    throw $e;
}
```

## Step 8: Testing OAuth Flow

### Test Routes

```php
<?php
// routes/web.php
use App\Http\Controllers\EbayController;

// OAuth flow
Route::get('/ebay/authorize', [EbayController::class, 'redirectToEbay']);
Route::get('/ebay/callback', [EbayController::class, 'handleCallback']);

// Test authenticated API calls
Route::get('/ebay/test', [EbayController::class, 'testApi'])
    ->middleware(['auth', 'set.ebay.tokens']);
```

### Test Controller Methods

```php
<?php
// app/Http/Controllers/EbayController.php
public function testApi()
{
    try {
        $accountInfo = Ebay::account()->getAccountInfo();
        
        return response()->json([
            'status' => 'success',
            'data' => [
                'username' => $accountInfo['username'],
                'account_type' => $accountInfo['accountType'],
                'registration_date' => $accountInfo['registrationDate'],
            ]
        ]);
        
    } catch (\Exception $e) {
        return response()->json([
            'status' => 'error',
            'message' => $e->getMessage()
        ], 401);
    }
}
```

## Next Steps

After implementing OAuth 2.0:

1. [Explore Trading API operations](07-Trading-API-Overview.md)
2. [Learn about Commerce API features](08-Commerce-API-Overview.md)
3. [Implement token management best practices](06-Access-Token-Management.md)
4. [Build real-world applications](30-E-commerce-Platform-Integration.md)

## Additional Resources

- [eBay OAuth 2.0 Documentation](https://developer.ebay.com/api-docs/static/oauth-tokens.html)
- [API Scopes Reference](https://developer.ebay.com/api-docs/static/oauth-scopes.html)
- [Security Best Practices](12-Security-Guidelines.md)
