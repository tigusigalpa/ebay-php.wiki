## Overview

Effective token management is crucial for maintaining secure and reliable eBay API integration. This guide covers token storage, lifecycle management, security practices, and monitoring strategies.

## Token Types and Lifecycle

### Access Token
- **Purpose**: Authenticate API requests
- **Lifespan**: 2 hours (7200 seconds)
- **Usage**: Sent with each API request in Authorization header
- **Refresh**: Automatically using refresh token

### Refresh Token
- **Purpose**: Obtain new access tokens
- **Lifespan**: 30 days (can be extended)
- **Usage**: Exchanged for new access token when current expires
- **Storage**: Must be stored securely as it's long-lived

## Token Storage Strategies

### 1. Database Storage (Recommended)

#### Migration Setup

```php
<?php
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
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->string('ebay_user_id')->unique();
            $table->longText('access_token');
            $table->longText('refresh_token');
            $table->timestamp('access_token_expires_at');
            $table->timestamp('refresh_token_expires_at');
            $table->json('token_metadata')->nullable(); // Store additional info
            $table->boolean('is_active')->default(true);
            $table->timestamps();
            
            $table->index(['user_id', 'is_active']);
            $table->index('refresh_token_expires_at');
        });
    }
};
```

#### Model Implementation

```php
<?php
// app/Models/EbayToken.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Crypt;

class EbayToken extends Model
{
    protected $fillable = [
        'user_id',
        'ebay_user_id',
        'access_token',
        'refresh_token',
        'access_token_expires_at',
        'refresh_token_expires_at',
        'token_metadata',
        'is_active',
    ];

    protected $casts = [
        'access_token_expires_at' => 'datetime',
        'refresh_token_expires_at' => 'datetime',
        'token_metadata' => 'array',
        'is_active' => 'boolean',
    ];

    // Encrypt sensitive data
    public function setAccessTokenAttribute($value)
    {
        $this->attributes['access_token'] = Crypt::encrypt($value);
    }

    public function setRefreshTokenAttribute($value)
    {
        $this->attributes['refresh_token'] = Crypt::encrypt($value);
    }

    public function getAccessTokenAttribute($value)
    {
        return $value ? Crypt::decrypt($value) : null;
    }

    public function getRefreshTokenAttribute($value)
    {
        return $value ? Crypt::decrypt($value) : null;
    }

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    // Helper methods
    public function isAccessTokenExpired(): bool
    {
        return $this->access_token_expires_at->isPast();
    }

    public function isRefreshTokenExpired(): bool
    {
        return $this->refresh_token_expires_at->isPast();
    }

    public function needsRefresh(): bool
    {
        return $this->isAccessTokenExpired() || 
               $this->access_token_expires_at->diffInMinutes(now()) <= 5; // Refresh 5 minutes before expiry
    }

    public function isValid(): bool
    {
        return $this->is_active && 
               !$this->isRefreshTokenExpired() && 
               !empty($this->access_token) && 
               !empty($this->refresh_token);
    }
}
```

### 2. Cache-Based Storage (For High-Performance Apps)

```php
<?php
// app/Services/EbayTokenService.php
namespace App\Services;

use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Crypt;
use Carbon\Carbon;

class EbayTokenService
{
    private const CACHE_PREFIX = 'ebay_tokens:';
    private const CACHE_TTL = 30 * 24 * 60; // 30 days

    public function storeTokens(int $userId, array $tokens): void
    {
        $cacheKey = self::CACHE_PREFIX . $userId;
        
        $tokenData = [
            'access_token' => Crypt::encrypt($tokens['access_token']),
            'refresh_token' => Crypt::encrypt($tokens['refresh_token']),
            'access_token_expires_at' => Carbon::now()->addSeconds($tokens['expires_in']),
            'refresh_token_expires_at' => Carbon::now()->addDays(30),
            'ebay_user_id' => $tokens['ebay_user_id'] ?? null,
        ];

        Cache::put($cacheKey, $tokenData, self::CACHE_TTL);
    }

    public function getTokens(int $userId): ?array
    {
        $cacheKey = self::CACHE_PREFIX . $userId;
        $tokenData = Cache::get($cacheKey);

        if (!$tokenData) {
            return null;
        }

        return [
            'access_token' => Crypt::decrypt($tokenData['access_token']),
            'refresh_token' => Crypt::decrypt($tokenData['refresh_token']),
            'access_token_expires_at' => $tokenData['access_token_expires_at'],
            'refresh_token_expires_at' => $tokenData['refresh_token_expires_at'],
            'ebay_user_id' => $tokenData['ebay_user_id'],
        ];
    }

    public function deleteTokens(int $userId): void
    {
        $cacheKey = self::CACHE_PREFIX . $userId;
        Cache::forget($cacheKey);
    }
}
```

## Token Lifecycle Management

### Automatic Token Refresh Service

```php
<?php
// app/Services/EbayTokenRefreshService.php
namespace App\Services;

use App\Models\EbayToken;
use Tigusigalpa\Ebay\Facades\Ebay;
use Illuminate\Support\Facades\Log;

class EbayTokenRefreshService
{
    public function refreshTokenIfNeeded(EbayToken $token): bool
    {
        if (!$token->needsRefresh()) {
            return true; // Token is still valid
        }

        try {
            // Set current tokens for refresh
            Ebay::setAccessToken($token->access_token, $token->access_token_expires_at);
            Ebay::setRefreshToken($token->refresh_token, $token->refresh_token_expires_at);

            // Refresh the token
            $newTokens = Ebay::refreshToken();

            // Update stored tokens
            $token->update([
                'access_token' => $newTokens['access_token'],
                'refresh_token' => $newTokens['refresh_token'],
                'access_token_expires_at' => now()->addSeconds($newTokens['expires_in']),
                'refresh_token_expires_at' => now()->addDays(30), // eBay may extend this
            ]);

            Log::info('eBay token refreshed successfully', [
                'user_id' => $token->user_id,
                'ebay_user_id' => $token->ebay_user_id,
            ]);

            return true;

        } catch (\Exception $e) {
            Log::error('eBay token refresh failed', [
                'user_id' => $token->user_id,
                'ebay_user_id' => $token->ebay_user_id,
                'error' => $e->getMessage(),
            ]);

            // Deactivate the token if refresh fails
            $token->update(['is_active' => false]);
            
            return false;
        }
    }

    public function refreshAllExpiringTokens(): int
    {
        $expiringTokens = EbayToken::where('is_active', true)
            ->where('access_token_expires_at', '<=', now()->addMinutes(10))
            ->get();

        $refreshedCount = 0;

        foreach ($expiringTokens as $token) {
            if ($this->refreshTokenIfNeeded($token)) {
                $refreshedCount++;
            }
        }

        return $refreshedCount;
    }
}
```

### Middleware for Token Management

```php
<?php
// app/Http/Middleware/ManageEbayTokens.php
namespace App\Http\Middleware;

use App\Models\EbayToken;
use App\Services\EbayTokenRefreshService;
use Closure;
use Illuminate\Http\Request;
use Tigusigalpa\Ebay\Facades\Ebay;

class ManageEbayTokens
{
    public function __construct(
        private EbayTokenRefreshService $tokenRefreshService
    ) {}

    public function handle(Request $request, Closure $next)
    {
        $user = $request->user();
        
        if (!$user || !$user->ebayToken) {
            return $next($request);
        }

        $token = $user->ebayToken;

        // Check if token is valid
        if (!$token->isValid()) {
            return $this->handleInvalidToken($request);
        }

        // Refresh if needed
        if ($token->needsRefresh()) {
            if (!$this->tokenRefreshService->refreshTokenIfNeeded($token)) {
                return $this->handleInvalidToken($request);
            }
            // Reload token after refresh
            $token->refresh();
        }

        // Set tokens for SDK
        Ebay::setAccessToken($token->access_token, $token->access_token_expires_at);
        Ebay::setRefreshToken($token->refresh_token, $token->refresh_token_expires_at);

        return $next($request);
    }

    private function handleInvalidToken(Request $request)
    {
        if ($request->expectsJson()) {
            return response()->json([
                'error' => 'INVALID_TOKEN',
                'message' => 'eBay authentication expired',
                'requires_reauth' => true
            ], 401);
        }

        return redirect('/ebay/authorize')
            ->with('warning', 'Your eBay connection has expired. Please reconnect.');
    }
}
```

## Scheduled Token Maintenance

### Artisan Command for Token Maintenance

```php
<?php
// app/Console/Commands/MaintainEbayTokens.php
namespace App\Console\Commands;

use App\Services\EbayTokenRefreshService;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Log;

class MaintainEbayTokens extends Command
{
    protected $signature = 'ebay:tokens:maintain 
                           {--force : Force refresh of all expiring tokens}
                           {--notify : Send notifications for failed refreshes}';

    protected $description = 'Maintain eBay tokens by refreshing expiring ones';

    public function handle(EbayTokenRefreshService $tokenRefreshService): int
    {
        $this->info('Starting eBay token maintenance...');

        $refreshedCount = $this->option('force') 
            ? $tokenRefreshService->refreshAllExpiringTokens()
            : $tokenRefreshService->refreshAllExpiringTokens();

        $this->info("Refreshed {$refreshedCount} tokens.");

        // Check for tokens that need attention
        $this->checkTokensNeedingAttention();

        $this->info('Token maintenance completed.');
        return Command::SUCCESS;
    }

    private function checkTokensNeedingAttention(): void
    {
        $expiringSoon = EbayToken::where('is_active', true)
            ->where('refresh_token_expires_at', '<=', now()->addDays(7))
            ->count();

        if ($expiringSoon > 0) {
            $this->warn("Warning: {$expiringSoon} tokens will expire within 7 days.");
            
            if ($this->option('notify')) {
                $this->sendExpirationNotifications($expiringSoon);
            }
        }
    }

    private function sendExpirationNotifications(int $count): void
    {
        // Implement your notification logic
        Log::warning("eBay tokens expiring soon", ['count' => $count]);
    }
}
```

### Schedule the Command

```php
<?php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule)
{
    // Check tokens every 5 minutes
    $schedule->command('ebay:tokens:maintain')
             ->everyFiveMinutes()
             ->withoutOverlapping()
             ->runInBackground();

    // Daily comprehensive check
    $schedule->command('ebay:tokens:maintain --notify')
             ->daily()
             ->at('02:00');
}
```

## Multi-User Token Management

### User Token Association

```php
<?php
// app/Models/User.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    public function ebayTokens()
    {
        return $this->hasMany(EbayToken::class);
    }

    public function activeEbayToken()
    {
        return $this->hasOne(EbayToken::class)
                   ->where('is_active', true)
                   ->latest();
    }

    public function hasActiveEbayToken(): bool
    {
        return $this->activeEbayToken()->exists() && 
               $this->activeEbayToken->isValid();
    }

    public function connectEbayAccount(array $tokens): EbayToken
    {
        // Deactivate existing tokens
        $this->ebayTokens()->update(['is_active' => false]);

        // Create new token
        return $this->ebayTokens()->create([
            'ebay_user_id' => $tokens['ebay_user_id'] ?? null,
            'access_token' => $tokens['access_token'],
            'refresh_token' => $tokens['refresh_token'],
            'access_token_expires_at' => now()->addSeconds($tokens['expires_in']),
            'refresh_token_expires_at' => now()->addDays(30),
            'is_active' => true,
        ]);
    }

    public function disconnectEbayAccount(): void
    {
        $this->ebayTokens()->delete();
    }
}
```

## Security Best Practices

### Token Encryption and Decryption

```php
<?php
// app/Services/TokenEncryptionService.php
namespace App\Services;

use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\Log;

class TokenEncryptionService
{
    public function encryptToken(string $token): string
    {
        try {
            return Crypt::encrypt($token);
        } catch (\Exception $e) {
            Log::error('Token encryption failed', ['error' => $e->getMessage()]);
            throw new \RuntimeException('Failed to encrypt token');
        }
    }

    public function decryptToken(string $encryptedToken): string
    {
        try {
            return Crypt::decrypt($encryptedToken);
        } catch (\Exception $e) {
            Log::error('Token decryption failed', ['error' => $e->getMessage()]);
            throw new \RuntimeException('Failed to decrypt token');
        }
    }

    public function isTokenEncrypted(string $token): bool
    {
        // Check if token appears to be encrypted
        return strlen($token) > 100 && !str_contains($token, ' ');
    }
}
```

### Token Validation Service

```php
<?php
// app/Services/TokenValidationService.php
namespace App\Services;

use App\Models\EbayToken;
use Tigusigalpa\Ebay\Facades\Ebay;

class TokenValidationService
{
    public function validateToken(EbayToken $token): array
    {
        $results = [
            'is_valid' => false,
            'errors' => [],
            'warnings' => [],
        ];

        // Check basic validity
        if (!$token->isValid()) {
            $results['errors'][] = 'Token is not valid or expired';
            return $results;
        }

        // Test with actual API call
        try {
            Ebay::setAccessToken($token->access_token, $token->access_token_expires_at);
            Ebay::ping();
            
            $results['is_valid'] = true;
            
        } catch (\Exception $e) {
            $results['errors'][] = 'API validation failed: ' . $e->getMessage();
            
            // Deactivate invalid token
            $token->update(['is_active' => false]);
        }

        // Check expiration warnings
        if ($token->refresh_token_expires_at->diffInDays(now()) <= 7) {
            $results['warnings'][] = 'Refresh token expires soon';
        }

        return $results;
    }
}
```

## Monitoring and Analytics

### Token Usage Metrics

```php
<?php
// app/Services/EbayTokenMetricsService.php
namespace App\Services;

use App\Models\EbayToken;
use Illuminate\Support\Facades\DB;

class EbayTokenMetricsService
{
    public function getTokenStatistics(): array
    {
        return [
            'total_tokens' => EbayToken::count(),
            'active_tokens' => EbayToken::where('is_active', true)->count(),
            'expired_tokens' => EbayToken::where('refresh_token_expires_at', '<', now())->count(),
            'expiring_soon' => EbayToken::where('refresh_token_expires_at', '<=', now()->addDays(7))->count(),
            'refresh_needed' => EbayToken::where('access_token_expires_at', '<=', now()->addMinutes(10))->count(),
        ];
    }

    public function getTokenHealthReport(): array
    {
        $tokens = EbayToken::with('user')->get();
        
        $healthReport = [
            'healthy' => 0,
            'warning' => 0,
            'critical' => 0,
            'details' => [],
        ];

        foreach ($tokens as $token) {
            $status = $this->assessTokenHealth($token);
            $healthReport[$status]++;
            $healthReport['details'][] = [
                'user_id' => $token->user_id,
                'ebay_user_id' => $token->ebay_user_id,
                'status' => $status,
                'access_token_expires' => $token->access_token_expires_at,
                'refresh_token_expires' => $token->refresh_token_expires_at,
            ];
        }

        return $healthReport;
    }

    private function assessTokenHealth(EbayToken $token): string
    {
        if (!$token->is_active || $token->isRefreshTokenExpired()) {
            return 'critical';
        }

        if ($token->needsRefresh() || $token->refresh_token_expires_at->diffInDays(now()) <= 7) {
            return 'warning';
        }

        return 'healthy';
    }
}
```

## Troubleshooting Common Issues

### Token Refresh Failures

```php
<?php
// app/Services/EbayTokenTroubleshootingService.php
namespace App\Services;

use App\Models\EbayToken;
use Illuminate\Support\Facades\Log;

class EbayTokenTroubleshootingService
{
    public function diagnoseTokenIssue(EbayToken $token): array
    {
        $diagnosis = [
            'issues' => [],
            'recommendations' => [],
            'can_auto_fix' => false,
        ];

        // Check if token is active
        if (!$token->is_active) {
            $diagnosis['issues'][] = 'Token is deactivated';
            $diagnosis['recommendations'][] = 'User must re-authenticate';
        }

        // Check refresh token expiration
        if ($token->isRefreshTokenExpired()) {
            $diagnosis['issues'][] = 'Refresh token has expired';
            $diagnosis['recommendations'][] = 'User must re-authenticate';
        }

        // Check access token expiration
        if ($token->isAccessTokenExpired()) {
            $diagnosis['issues'][] = 'Access token has expired';
            $diagnosis['can_auto_fix'] = true;
            $diagnosis['recommendations'][] = 'Attempt automatic refresh';
        }

        // Check for empty tokens
        if (empty($token->access_token) || empty($token->refresh_token)) {
            $diagnosis['issues'][] = 'Token data is incomplete';
            $diagnosis['recommendations'][] = 'User must re-authenticate';
        }

        return $diagnosis;
    }

    public function attemptTokenRepair(EbayToken $token): bool
    {
        $diagnosis = $this->diagnoseTokenIssue($token);

        if (!$diagnosis['can_auto_fix']) {
            return false;
        }

        try {
            // Attempt to refresh the token
            app(EbayTokenRefreshService::class)->refreshTokenIfNeeded($token);
            return true;
        } catch (\Exception $e) {
            Log::error('Automatic token repair failed', [
                'token_id' => $token->id,
                'error' => $e->getMessage(),
            ]);
            return false;
        }
    }
}
```

## Next Steps

After implementing token management:

1. [Explore Trading API operations](07-Trading-API-Overview.md)
2. [Learn about Commerce API features](08-Commerce-API-Overview.md)
3. [Implement error handling strategies](09-Exception-Handling.md)
4. [Set up monitoring and alerting](24-Performance-Best-Practices.md)

## Additional Resources

- [Security Guidelines](12-Security-Guidelines.md)
- [Error Handling](09-Exception-Handling.md)
- [Monitoring and Analytics](25-Monitoring-and-Metrics.md)
