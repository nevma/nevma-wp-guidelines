# Advanced Engineering Patterns

> Pro-level strategies for high-performance, secure, and scalable WordPress plugins: DTOs, caching, RBAC, middleware, logging, WP-CLI, resilient batched jobs, outbound sync, requirement validators.

---

## 1. Domain Modeling: DTOs & Value Objects

Avoid passing loose associative arrays between methods. Use **Data Transfer Objects (DTOs)** for structured data and **Value Objects** for domain logic.

### Data Transfer Object (DTO)
Use `readonly` classes (PHP 8.2+) to ensure data integrity.

```php
declare(strict_types=1);

namespace NVM\Inventory\DTO;

/**
 * Structured data for a stock update request.
 */
readonly final class Stock_Update_Request {
	public function __construct(
		public int $product_id,
		public int $new_quantity,
		public string $source = 'manual',
		public ?int $user_id = null,
	) {}

	public static function from_request( \WP_REST_Request $request ): self {
		return new self(
			product_id: (int) $request->get_param( 'id' ),
			new_quantity: (int) $request->get_param( 'quantity' ),
			source: 'rest_api',
			user_id: get_current_user_id()
		);
	}
}
```

### Value Object
Encapsulate logic related to a specific value (e.g., a Price or a SKU).

```php
readonly final class SKU {
	public function __construct(
		private string $value
	) {
		if ( strlen( $value ) < 3 ) {
			throw new \InvalidArgumentException( 'SKU must be at least 3 characters.' );
		}
	}

	public function __toString(): string {
		return strtoupper( $this->value );
	}

	public function equals( SKU $other ): bool {
		return strtoupper( $this->value ) === strtoupper( $other->value );
	}
}
```

---

## 2. Advanced Performance: Fragment Caching

For complex admin dashboards or frontend templates, cache specific HTML fragments rather than the whole page.

```php
public function render_dashboard(): void {
	$cache_key = Plugin::PREFIX . 'dashboard_fragment';
	$output    = get_transient( $cache_key );

	if ( false === $output ) {
		ob_start();
		// ... heavy rendering logic ...
		include Plugin::path( 'templates/admin/dashboard.php' );
		$output = ob_get_clean();

		set_transient( $cache_key, $output, HOUR_IN_SECONDS );
	}

	echo $output; // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
}
```

---

## 3. Security: Advanced Validation & RBAC

### JSON Schema Validation (REST API)
Leverage WordPress built-in schema validation for complex payloads.

```php
register_rest_route( self::NAMESPACE, '/batch-update', [
	'methods'             => \WP_REST_Server::EDITABLE,
	'callback'            => [ $this, 'batch_update' ],
	'permission_callback' => [ $this, 'check_write_permission' ],
	'args'                => [
		'updates' => [
			'type'     => 'array',
			'required' => true,
			'items'    => [
				'type'       => 'object',
				'properties' => [
					'product_id' => [ 'type' => 'integer', 'minimum' => 1 ],
					'quantity'   => [ 'type' => 'integer' ],
				],
			],
		],
	],
] );
```

### Granular Capabilities (RBAC)
Instead of checking `manage_woocommerce`, create custom capabilities for your plugin.

```php
// During activation:
$admin = get_role( 'administrator' );
$admin?->add_cap( 'nvm_manage_inventory' );
$admin?->add_cap( 'nvm_view_reports' );

// Usage:
if ( ! current_user_can( 'nvm_manage_inventory' ) ) {
	return new \WP_Error( 'rest_forbidden', __( 'No permission.', 'nvm' ), [ 'status' => 403 ] );
}
```

---

## 4. Scalability: Middleware Pattern

Use a pipeline or middleware-like approach for cross-cutting concerns (logging, auth, profiling).

```php
final class Request_Logger_Middleware {
	public function __invoke( \WP_REST_Request $request, callable $next ) {
		$start = microtime( true );
		$response = $next( $request );
		$duration = microtime( true ) - $start;

		wc_get_logger()->info(
			sprintf( 'REST Request: %s %s - %fs', $request->get_method(), $request->get_route(), $duration ),
			[ 'source' => Plugin::SLUG ]
		);

		return $response;
	}
}
```

---

## 5. Reliability: Detailed Logging (Monolog integration)

Standard WordPress/WooCommerce logs are basic. For "powerful" plugins, use structured logging.

```php
/**
 * Log a domain event.
 *
 * @param string $message The event description.
 * @param array<string, mixed> $context Structured data.
 */
public function log_event( string $message, array $context = [] ): void {
	$logger = wc_get_logger();
	$logger->info(
		$message,
		array_merge( $context, [
			'source'    => Plugin::SLUG,
			'user_id'   => get_current_user_id(),
			'timestamp' => time(),
		] )
	);
}
```

---

## 6. CLI Integration (WP-CLI)

Powerful plugins should be manageable from the command line for automation and large-scale operations.

```php
if ( defined( 'WP_CLI' ) && WP_CLI ) {
	\WP_CLI::add_command( 'nvm-inv sync', function( $args, $assoc_args ) {
		$force = isset( $assoc_args['force'] );
		\WP_CLI::log( 'Starting inventory sync...' );

		$service = Plugin::instance()->get_service( Stock_Service::class );
		$count   = $service->sync_all( $force );

		\WP_CLI::success( sprintf( 'Synced %d products.', $count ) );
	} );
}
```

---

## 7. Resilient Batched Jobs (Action Scheduler)

Extends the basic batch chain in `06-performance.md`. Use it for any job that walks a whole catalog or calls an outside API, where one bad night must not leave thousands of failing actions or a runaway loop.

What it adds:
- **Duplicate guard**: a step is not queued while an identical one is pending or running.
- **Circuit breaker**: after `MAX_FAILURES` failed batches in `FAILURE_WINDOW`, the chain stops instead of hitting a broken API all night.
- **Explicit retries**: Action Scheduler never retries on its own. Transient errors reschedule the batch with a delay, and still count as failures for the breaker.
- **Timeout retry**: a batch killed by `max_execution_time` is queued again, also under the breaker.

```php
<?php
declare(strict_types=1);

namespace NVM\Inventory\Jobs;

use ActionScheduler;
use ActionScheduler_Store;

/**
 * Chained Action Scheduler job: create_batch → process → create_batch … until empty.
 */
abstract class Abstract_Batched_Job {

	protected const GROUP          = 'nvm-inventory';
	protected const MAX_FAILURES   = 3;
	protected const FAILURE_WINDOW = 2 * HOUR_IN_SECONDS;
	protected const RETRY_DELAY    = 5 * MINUTE_IN_SECONDS;

	/** Short name used in hooks, e.g. 'sync_products'. */
	abstract public function get_name(): string;

	/**
	 * IDs of one batch; [] when nothing is left.
	 * Must be stable while the chain runs: page with an offset over a fixed set,
	 * never over "rows not processed yet" (that set shrinks and pages get skipped).
	 *
	 * @return int[]
	 */
	abstract protected function get_batch( int $batch_number, int $batch_size ): array;

	/**
	 * Process one batch. Throw Retryable_Job_Exception for transient errors
	 * (HTTP 429/5xx, network timeouts); any other exception fails the batch for good.
	 *
	 * @param int[] $ids
	 */
	abstract protected function process_items( array $ids ): void;

	protected function on_complete(): void {}

	public function register(): void {
		add_action( $this->hook( 'create_batch' ), [ $this, 'handle_create_batch' ] );
		add_action( $this->hook( 'process' ), [ $this, 'handle_process' ] );
		add_action( 'action_scheduler_unexpected_shutdown', [ $this, 'retry_after_timeout' ], 10, 2 );
	}

	public function start(): void {
		if ( ! $this->is_running() ) {
			as_enqueue_async_action( $this->hook( 'create_batch' ), [ 1 ], self::GROUP );
		}
	}

	public function is_running(): bool {
		return as_has_scheduled_action( $this->hook( 'create_batch' ), null, self::GROUP );
	}

	public function handle_create_batch( int $batch_number ): void {
		if ( $this->breaker_open() ) {
			wc_get_logger()->error(
				sprintf( '%s stopped: %d failed batches in the last %d s.', $this->get_name(), self::MAX_FAILURES, self::FAILURE_WINDOW ),
				[ 'source' => self::GROUP ]
			);
			return;
		}

		$ids = $this->get_batch( $batch_number, $this->get_batch_size() );

		if ( [] === $ids ) {
			$this->on_complete();
			return;
		}

		$this->enqueue_once( 'process', [ $ids ] );
		$this->enqueue_once( 'create_batch', [ $batch_number + 1 ] );
	}

	/**
	 * @param int[] $ids
	 */
	public function handle_process( array $ids ): void {
		if ( $this->breaker_open() ) {
			return; // Dropped; the next full run picks these IDs up again.
		}

		try {
			$this->process_items( array_map( 'intval', $ids ) );
		} catch ( Retryable_Job_Exception $e ) {
			// Not enqueue_once(): this action is still "running", so the guard would find itself.
			as_schedule_single_action( time() + self::RETRY_DELAY, $this->hook( 'process' ), [ $ids ], self::GROUP );
			throw $e; // Recorded as failed, so it counts toward the breaker.
		}
	}

	/**
	 * Requeue an action of this job that hit max_execution_time.
	 *
	 * @param int|string                $action_id
	 * @param array<string, mixed>|null $error     error_get_last() output.
	 */
	public function retry_after_timeout( $action_id, $error ): void {
		$is_timeout = is_array( $error )
			&& E_ERROR === ( $error['type'] ?? null )
			&& str_contains( (string) ( $error['message'] ?? '' ), 'Maximum execution time' );

		if ( ! $is_timeout ) {
			return;
		}

		$action = ActionScheduler::store()->fetch_action( (string) $action_id );

		if ( self::GROUP !== $action->get_group() || ! str_starts_with( $action->get_hook(), $this->hook( '' ) ) ) {
			return; // Someone else's action.
		}

		if ( ! $this->breaker_open() ) {
			as_enqueue_async_action( $action->get_hook(), $action->get_args(), self::GROUP );
		}
	}

	protected function get_batch_size(): int {
		return max( 1, (int) apply_filters( 'nvm/inventory/batch_size', 100, $this->get_name() ) );
	}

	private function breaker_open(): bool {
		$failed = as_get_scheduled_actions(
			[
				'hook'             => $this->hook( 'process' ),
				'group'            => self::GROUP,
				'status'           => ActionScheduler_Store::STATUS_FAILED,
				'modified'         => time() - self::FAILURE_WINDOW, // When it failed, not when it was scheduled.
				'modified_compare' => '>=',
				'per_page'         => self::MAX_FAILURES,
			],
			'ids'
		);

		return count( $failed ) >= self::MAX_FAILURES;
	}

	/**
	 * @param array<int, mixed> $args
	 */
	private function enqueue_once( string $step, array $args ): void {
		$hook = $this->hook( $step );

		if ( ! as_has_scheduled_action( $hook, $args, self::GROUP ) ) {
			as_enqueue_async_action( $hook, $args, self::GROUP );
		}
	}

	private function hook( string $step ): string {
		return "nvm/inventory/{$this->get_name()}/{$step}";
	}
}

final class Retryable_Job_Exception extends \RuntimeException {}
```

Rules:
- One job class per job; subclasses implement only `get_name()`, `get_batch()`, `process_items()`.
- Map HTTP 429/5xx and `WP_Error` timeouts to `Retryable_Job_Exception`. Map 4xx (bad data) to a plain exception: retrying won't fix it.
- Expose batch size and thresholds through `nvm/{slug}/` filters so a slow host can be tuned without a release.
- Breaker state is visible in **Tools → Scheduled Actions → Failed**, filtered by the plugin's group. No extra admin UI is needed.

---

## 8. Outbound Sync: Change Hashes & Coalesced Updates

For pushing WooCommerce data to an outside system (ERP, Odoo, marketplaces, Merchant Center). There are two problems: bulk imports save the same product many times, and most saves change nothing the remote side cares about.

### 8a. Coalesce saves: flag on save, push in the background

Never call the API from a save hook. Flag the product, then let one scheduled action push everything flagged. A product saved 5 times in one request, or in one import window, is pushed once.

```php
<?php
declare(strict_types=1);

namespace NVM\Inventory\Sync;

final class Product_Sync_Hooks {

	private const GROUP        = 'nvm-inventory';
	private const PUSH_HOOK    = 'nvm/inventory/push_pending';
	private const DAILY_HOOK   = 'nvm/inventory/push_pending_daily'; // Separate hook, or flush()'s duplicate guard would always find it.
	private const PENDING_META = '_nvm_inventory_pending_sync';
	private const BATCH        = 100;

	/** @var array<int, true> */
	private array $queued = [];

	public function __construct( private Product_Syncer $syncer ) {}

	public function register(): void {
		add_action( 'woocommerce_update_product', [ $this, 'queue' ], 90 );
		add_action( 'woocommerce_update_product_variation', [ $this, 'queue' ], 90 );
		add_action( 'shutdown', [ $this, 'flush' ], 1 ); // Early in shutdown, before AS's async runner.
		add_action( self::PUSH_HOOK, [ $this, 'push_pending' ] );
		add_action( self::DAILY_HOOK, [ $this, 'push_pending' ] );
	}

	/**
	 * Safety net for flags set while a push was already running. Call from activation
	 * (see 18-lifecycle-migrations.md) and unschedule on deactivation.
	 */
	public static function schedule_daily(): void {
		if ( ! as_has_scheduled_action( self::DAILY_HOOK, [], self::GROUP ) ) {
			as_schedule_recurring_action( time() + HOUR_IN_SECONDS, DAY_IN_SECONDS, self::DAILY_HOOK, [], self::GROUP );
		}
	}

	public function queue( int $product_id ): void {
		$this->queued[ $product_id ] = true;

		if ( did_action( 'shutdown' ) ) {
			$this->flush(); // Saved during shutdown, after flush() already ran.
		}
	}

	public function flush(): void {
		if ( [] === $this->queued ) {
			return;
		}

		foreach ( array_keys( $this->queued ) as $id ) {
			// update_post_meta(), not $product->update_meta_data()->save(): that would fire the save hook again.
			update_post_meta( $id, self::PENDING_META, time() );
		}
		$this->queued = [];

		if ( ! as_has_scheduled_action( self::PUSH_HOOK, [], self::GROUP ) ) {
			as_schedule_single_action( time() + $this->get_window(), self::PUSH_HOOK, [], self::GROUP );
		}
	}

	public function push_pending(): void {
		$ids = get_posts(
			[
				'post_type'        => [ 'product', 'product_variation' ],
				'post_status'      => 'any',
				'meta_key'         => self::PENDING_META, // phpcs:ignore WordPress.DB.SlowDBQuery -- indexed key, small set.
				'fields'           => 'ids',
				'posts_per_page'   => self::BATCH,
				'orderby'          => 'ID',
				'order'            => 'ASC',
				'no_found_rows'    => true,
				'suppress_filters' => true,
			]
		);

		if ( [] === $ids ) {
			return;
		}

		// Clear first: a save during the push sets the flag again instead of being lost.
		foreach ( $ids as $id ) {
			delete_post_meta( $id, self::PENDING_META );
		}

		try {
			$this->syncer->push_many( $ids ); // Skips unchanged products, see 8b.
		} catch ( \Throwable $e ) {
			foreach ( $ids as $id ) {
				update_post_meta( $id, self::PENDING_META, time() );
			}
			throw $e;
		}

		if ( count( $ids ) === self::BATCH ) {
			as_enqueue_async_action( self::PUSH_HOOK, [], self::GROUP );
		}
	}

	/**
	 * Seconds to wait before pushing; 0 = right after the request. Raise it (e.g. 900)
	 * on sites where imports save thousands of products in bursts.
	 */
	private function get_window(): int {
		$window = filter_var( apply_filters( 'nvm/inventory/sync_window', 0 ), FILTER_VALIDATE_INT, [ 'options' => [ 'min_range' => 0 ] ] );

		return false === $window ? 0 : min( $window, HOUR_IN_SECONDS );
	}
}
```

### 8b. Skip unchanged payloads with a hash

```php
private const MAX_AGE = 25 * DAY_IN_SECONDS; // Keep below the remote side's expiry (Google: 30 days).

private function push_if_changed( \WC_Product $product ): void {
	$payload = $this->mapper->to_payload( $product ); // Exactly what will be sent.
	$hash    = md5( (string) wp_json_encode( $payload ) );

	$unchanged = $hash === $product->get_meta( '_nvm_inventory_sync_hash' )
		&& (int) $product->get_meta( '_nvm_inventory_synced_at' ) > time() - self::MAX_AGE;

	if ( $unchanged && ! apply_filters( 'nvm/inventory/force_resync', false, $product ) ) {
		return;
	}

	$this->client->push( $payload ); // Throws on failure, so the hash is stored only after success.

	update_post_meta( $product->get_id(), '_nvm_inventory_sync_hash', $hash );
	update_post_meta( $product->get_id(), '_nvm_inventory_synced_at', time() );
}
```

Rules:
- Hash the **outgoing payload**, not the product. View counters, edit locks and unrelated meta then never trigger a call.
- Store the hash only after the remote side confirms the push.
- Pushing one product to several targets (languages, channels)? Store hashes keyed per target, e.g. an array `[ 'el|google' => hash ]`.
- Changing the payload mapping changes every hash, so the next run resends the whole catalog. Plan for that load when you release a mapping change.
- A full resync is the same as `nvm/inventory/force_resync` returning true for one run of the §7 batched job.

---

## 9. Requirement Validators

Extends `check_dependencies()` in `02-architecture.md` once a plugin has more than one or two checks. Each requirement is a small object that returns an error or `null`. All errors are collected into one notice, and the plugin does not boot if any fail.

Already handled by WordPress, so don't re-check:
- `Requires PHP` / `Requires at least` headers block activation.
- `Requires Plugins: woocommerce` (WP 6.5+) blocks activation without WooCommerce. It does **not** check the WooCommerce version, so keep that check.

```php
<?php
declare(strict_types=1);

namespace NVM\Inventory\Requirements;

interface Requirement {
	/** Error message, or null when met. */
	public function check(): ?string;
}

final class Min_Version implements Requirement {

	public function __construct(
		private string $name,
		private ?string $current, // null = not active.
		private string $minimum
	) {}

	public function check(): ?string {
		if ( null === $this->current ) {
			/* translators: %s: dependency name. */
			return sprintf( __( '%s is not active.', 'nvm-inventory' ), $this->name );
		}

		if ( version_compare( $this->current, $this->minimum, '<' ) ) {
			/* translators: 1: dependency name, 2: required version, 3: installed version. */
			return sprintf( __( '%1$s %2$s or newer is required; this site runs %3$s.', 'nvm-inventory' ), $this->name, $this->minimum, $this->current );
		}

		return null;
	}
}
```

In `Plugin` (runs on `plugins_loaded`, when `WC_VERSION` exists):

```php
private function check_requirements(): bool {
	$requirements = [
		new Requirements\Min_Version( 'WooCommerce', defined( 'WC_VERSION' ) ? WC_VERSION : null, self::WC_MIN_VERSION ),
		// Optional integrations: only when that feature is enabled.
		// new Requirements\Min_Version( 'Polylang', defined( 'POLYLANG_VERSION' ) ? POLYLANG_VERSION : null, '3.5' ),
	];

	$errors = array_values( array_filter( array_map( static fn( Requirements\Requirement $r ): ?string => $r->check(), $requirements ) ) );

	if ( [] === $errors ) {
		return true;
	}

	add_action(
		'admin_notices',
		static function () use ( $errors ): void {
			echo '<div class="notice notice-error"><p><strong>NVM Inventory:</strong></p><ul>';
			foreach ( $errors as $error ) {
				echo '<li>' . esc_html( $error ) . '</li>';
			}
			echo '</ul></div>';
		}
	);

	return false;
}
```
