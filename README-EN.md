# Taro Ad Fields Wiki

This is the Wiki for Taro Ad Fields.

> [!TIP]
> [Japanese Version](../wiki) is available.

## Purpose of this Plugin

This plugin is designed to place ad blocks on your theme.

- Custom HTML blocks
- Custom JavaScript blocks

It is primarily used by registering positions and contexts from your theme.

## Usage

### Registering Positions

Positions can be added from the admin screen, but it's recommended to register them using filter hooks for better programmatic management of slugs.

```php
add_filter( 'taf_default_positions', function() {
	return [
		'head' => [
			'name' => 'Inside of head tag',
			'description' => 'JavaScript only',
		],
		'body_open' => [
			'name' => 'After body open tag',
			'description' => 'Displayed just after body open tag. Useful for GTM.',
		],
		'after_content' => [
			'name' => 'After Content',
			'description' => 'Displayed just after content.',
			'contexts'   => [ 'device' ], // From version 1.3.4, specifying contexts will be noted in the admin screen.
		],
	];
} );
```

Register positions using the `taf_default_positions` filter hook as shown above.

### Output

The theme is responsible for the output. If action hooks are available, use them.
You can output using either functions or action hooks, but action hooks have fewer side effects when the plugin is deactivated.

```php
add_action( 'wp_head', function() {
	// Output up to 10 latest items in the head tag.
	// No need for output before or after, so $after and $before are empty strings.
	do_action( 'head', '', '', 10 );
} );
}, 99 );

add_action( 'body_open', function() {
	// Output processing immediately after the <body> tag, useful for GTM, etc.
	do_action( 'body_open', '', '' );
} );
}, 99 );
```

If you want to customize your theme and create ad fields, write your own code as follows.
For example, if you want to output ads after the content in single.php, do the following:

```php
<main class="entry-content">
	<div class="content-body">
		<?php the_content(); ?>
	</div>
	<footer class="entry-footer">
		<?php
		// Output 2 ads after the content.
		do_action( 'after-content', '<div class="after-content">', '</div>', 2 );
		?>
	</footer>
</main>
```

## Context

Context was introduced in version 1.3.0.
Context can be used to filter ad retrieval conditions within the same position.

### Case 1: Filtering by User's Device

If you want to separate ad tags displayed in the head for PC and mobile, do the following.
Use the default "Device" context.

> [!TIP]
> Since context is selective filtering, it's not suitable for exclusive control like "everything else".
> Always prepare an option like "Other".
> For "Device", we have prepared "All devices (all-device)".

```php
add_action( 'wp_head', function() {
	// Output up to 2 latest items in the head tag.
	// Change the context content according to the user's browsing environment.
	$contexts   = [ 'all-device' ];
	$contexts[] = wp_is_mobile() ? 'mobile' : 'pc';
	do_action( 'head', '', '', 2, $contexts );
} );
}, 99 );
```

### Case 2: Filtering by Content Type

Let's create a new context for user types.
This is a case where you want to display different ads depending on whether the writer is an external writer or an editorial writer.
In this case, it is the theme's (display side's) responsibility to identify the type of writer.

First, register a context group. Contexts must always belong to some group.

```php
add_filter( 'taf_default_context_groups', function( $groups ) {
	$groups['users'] = array(
		'name'        => 'User Type',
		'description' => 'Separate ads by author affiliation',
	);
} );
```

Next, register the contexts.

```php
add_filter( 'taf_default_contexts', function( $contexts ) {
	return array_merge( $contexts, array(
		'editors' => array(
			'name' => 'Editorial Team',
			'group' => 'users',
		),
		'guests' => array(
			'name'  => 'Guest Contributors',
			'group' => 'users',
		),
	) );
} );
```

Finally, specify the context when displaying.
Write the logic for which contexts are enabled for which positions, as this is determined by the theme.

```php
<main class="entry-content">
	<div class="content-body">
		<?php the_content(); ?>
	</div>
	<footer class="entry-footer">
		<?php
		// Get the user group from the current author.
		// Here, we consider someone who can edit others' content as part of the editorial team.
		$author = get_userdata( get_the_author_meta( 'ID' ) );
		$contexts = [ ( $author->has_cap( 'edit_others_posts' ) ) ? 'editors' : 'guests' ];
		do_action( 'after-content', '<div class="after-content">', '</div>', 2, $contexts );
		?>
	</footer>
</main>
```

---

&copy; 2025 [TAROSKY INC.](https://tarosky.co.jp)
