## কিভাবে bootstrap ব্যবহার করে style করবো :

এটার জন্য দুইটি পন্থা আছে :

1 । Menu ID ব্যবহার করে 

2 । Nav walker clas ব্যবহার করে

### 1 । Menu ID ব্যবহার করে 

প্রথম ধাপে `get_menu_id_by_location()` `(<- custom function)` নির্ধারন করতে হবে, এজন্য 
WP বিল্ট-ইন `get_nav_menu_locations()` ফাংশনে menu_id return করবো । দ্বিতীয় ধাপে `get_child_menu_items()` `( <-custom function)` লোপ ব্যবহার করে `submenu` রিটার্ন করতে হবে। তৃতীয় ধাপে আমরা `child` থাকলে `htlm` ও `css` ব্যবহার করে ,না থকলে parent_menu_item লোপিং করতে হবে। `wp_get_nav_menu_items()` ফাংশন `WP_Post` অবজেক্টের একটি অ্যারে প্রদান করে (তাই আপনি একটি তীর দিয়ে মানগুলি অ্যাক্সেস করতে পারেন, যেমন `$item->title` ) ।
লক্ষ্যনীয় যে  পন্থা  ব্যবহার করলে `wp_nav_manu()` ফাংশন Frontend আর ব্যবহার করতে হয় না।  
নিচের কোডগুলি দেখি ---
```
$menuLocations =get_nav_menu_locations(); // Get our nav locations (set in //our theme, usually functions.php)
                                           // This returns an array of menu  
                                             // locations ([LOCATION_NAME] = MENU_ID);
 
$menuID = $menuLocations['primary']; // Get the *primary* menu ID

$primaryNav =wp_get_nav_menu_items($menuID); // Get the array of wp objects, the nav items for our queried location.

```
বিস্তারিত কোড লক্ষ্য করি--
ধাপ ১ ও ধাপ ২
```
public function register_menus() {
		register_nav_menus([
			'aquila-header-menu' => esc_html__( 'Header Menu', 'aquila' ),
			'aquila-footer-menu' => esc_html__( 'Footer Menu', 'aquila' ),
		]);
	}

	/**
	 * Get the menu id by menu location.
	 *
	 * @param string $location
	 *
	 * @return integer
	 */
	public function get_menu_id( $location ) {

		// Get all locations
		$locations = get_nav_menu_locations();

		// Get object id by location.
		$menu_id = ! empty($locations[$location]) ? $locations[$location] : '';

		return ! empty( $menu_id ) ? $menu_id : '';

	}

	/**
	 * Get all child menus that has given parent menu id.
	 *
	 * @param array   $menu_array Menu array.
	 * @param integer $parent_id Parent menu id.
	 *
	 * @return array Child menu array.
	 */
	public function get_child_menu_items( $menu_array, $parent_id ) {

		$child_menus = [];

		if ( ! empty( $menu_array ) && is_array( $menu_array ) ) {

			foreach ( $menu_array as $menu ) {
				if ( intval( $menu->menu_item_parent ) === $parent_id ) {
					array_push( $child_menus, $menu );
				}
			}
		}

		return $child_menus;
	}
``` 
ফ্রন্টএন্ড ধাপ
```
<?php
/**
 * Header Navigation template.
 *
 * @package Aquila
 */

$menu_class     = \Aquila_Theme\Inc\Menus::get_instance();
$header_menu_id = $menu_class->get_menu_id( 'aquila-header-menu' );
$header_menus   = wp_get_nav_menu_items( $header_menu_id );
?>

<nav class="navbar navbar-expand-lg navbar-light bg-light py-4">
	<div class="container">
		<?php
		if ( function_exists( 'the_custom_logo' ) ) {
			the_custom_logo();
		}
		?>
		<button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent"
		        aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
			<span class="navbar-toggler-icon"></span>
		</button>

		<div class="collapse navbar-collapse" id="navbarSupportedContent">
			<?php
			if ( ! empty( $header_menus ) && is_array( $header_menus ) ) {
				?>
				<ul class="navbar-nav mr-auto">
					<?php
					foreach ( $header_menus as $menu_item ) {
						if ( ! $menu_item->menu_item_parent ) {

							$child_menu_items   = $menu_class->get_child_menu_items( $header_menus, $menu_item->ID );
							$has_children       = ! empty( $child_menu_items ) && is_array( $child_menu_items );
							$has_sub_menu_class = ! empty( $has_children ) ? 'has-submenu' : '';
							$link_target        = ! empty( $menu_item->target ) && '_blank' === $menu_item->target ? '_blank' : '_self';

							// Note_: Similar to $menu_item->target, there are other keys available in the $menu_item, such as classes. You can more key values if you need.

							if ( ! $has_children ) {
								?>
								<li class="nav-item">
									<a class="nav-link" href="<?php echo esc_url( $menu_item->url ); ?>"
									   target="<?php echo esc_attr( $link_target ); ?>"
									   title="<?php echo esc_attr( $menu_item->title ); ?>">
										<?php echo esc_html( $menu_item->title ); ?>
									</a>
								</li>
								<?php
							} else {
								?>
								<li class="nav-item dropdown">
									<a class="nav-link dropdown-toggle" href="<?php echo esc_url( $menu_item->url ); ?>"
									   id="navbarDropdown" role="button" data-toggle="dropdown" aria-haspopup="true"
									   aria-expanded="false" target="<?php echo esc_attr( $link_target ); ?>"
									   title="<?php echo esc_attr( $menu_item->title ); ?>">>
										<?php echo esc_html( $menu_item->title ); ?>
									</a>
									<div class="dropdown-menu" aria-labelledby="navbarDropdown">
										<?php
										foreach ( $child_menu_items as $child_menu_item ) {
											$link_target = ! empty( $child_menu_item->target ) && '_blank' === $child_menu_item->target ? '_blank' : '_self';
											?>
											<a class="dropdown-item"
											   href="<?php echo esc_url( $child_menu_item->url ); ?>"
											   target="<?php echo esc_attr( $link_target ); ?>"
											   title="<?php echo esc_attr( $child_menu_item->title ); ?>">>
												<?php echo esc_html( $child_menu_item->title ); ?>
											</a>
											<?php
										}
										?>
									</div>
								</li>
								<?php
							}
							?>
							<?php
						}
					}
					?>
				</ul>
				<?php
			}
			?>
			<?php get_search_form(); ?>
		</div>
	</div>
</nav>

```
## Bootstrap starter Theme 👍 
1.   [BS starter theme](http://docs.understrap.com)

2. [UnderStrap starter theme (popular)](http://docs.understrap.com)

