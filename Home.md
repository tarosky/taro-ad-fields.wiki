# Taro Ad Fields Wiki

こちらは Taro Ad Fields のWikiです。

> [!TIP]
> [English Version](./README-EN) is available.

## このプラグインの目的

このプラグインは、テーマ上に広告ブロックを配置するプラグインです。

- 任意のHTMLブロック
- 任意のJavaScriptブロック

おもにテーマからポジションとコンテキストを登録して利用します。

## 利用方法

### ポジションの登録

ポジションは管理画面から追加することもできますが、スラッグを管理した方がプログラマブルに管理できるので、
フィルターフックを利用しての登録をおすすめします。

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
			'contexts'   => [ 'device' ], // 1.3.4からコンテキストを指定すると管理画面で対応が明記されます。
		],
	];
} );
```

上記のようにフィルターフック `taf_default_positions` を利用して、ポジションを登録します。

### 出力

出力はテーマ側で担当します。アクションフックが利用可能ならば、それを利用してください。
関数でもアクションフックでも出力できますが、プラグインを停止したときに副作用が少ないのはアクションフックです。

```php
add_action( 'wp_head', function() {
	// headタグ内に最新10件まで出力できるようにします。
	// 前後に出力する必要はないので $after, $before は空文字列にします。
	do_action( 'head', '', '', 10 );>
} );
}, 99 );

add_action( 'body_open', function() {
	// GTMなどで使う<body>タグ直後の処理を出力します。
	do_action( 'body_open', '', '' );>
} );
}, 99 );
```

テーマをカスタマイズして、広告フィールドを作る場合は、次のように自分でコードを書いてください。
たとえば、single.php の中で、コンテンツの後に広告を出力したい場合は、次のようにします。

```php
<main class="entry-content">
	<div class="content-body">
		<?php the_content(); ?>
	</div>
	<footer class="entry-footer">
		<?php
		// コンテンツの後に広告を2件出力します。
		do_action( 'after-content', '<div class="after-content">', '</div>', 2 );
		?>
	</footer>
</main>
```

## コンテキスト

コンテキストはバージョン1.3.0から導入されました。
コンテキストは同一ポジション内で広告の取得条件を絞り込む場合に利用できます。

### ケース1. ユーザーの端末によって絞り込む

head内に表示する広告タグをPCとスマホで分けたい場合は、次のようにします。
デフォルトで作成される「端末」というコンテキストを利用しましょう。

> [!TIP]
> コンテキストは選択的なフィルタリングなので、「それ以外」のような排他的な制御に向きません。
> かならず「その他」のような選択肢を用意してください。
> 「端末」の場合は「すべての端末（all-device）」を用意しています。

```php
add_action( 'wp_head', function() {
	// headタグ内に最新2件まで出力できるようにします。
	// ユーザーの閲覧環境によってコンテキストの中身を変更します。
	$contexts   = [ 'all-device' ];
	$contexts[] = wp_is_mobile() ? 'mobile' : 'pc';
	do_action( 'head', '', '', 2, $contexts );
}, 99 );
```

### ケース2. コンテンツの種類によって絞り込む

新しいコンテキストとして、ユーザー種別というコンテキストを用意しましょう。
外部ライターと編集部のライターによって、表示する広告を分けるようなケースです。
このとき、ライターの種類を判別するのはテーマ側（表示する側）の責任となります。

まず、コンテキストグループを登録します。コンテキストは必ずなんらかのグループに所属している必要があります。

```php
add_filter( 'taf_default_context_groups', function( $groups ) {
	$groups['users'] = array(
		'name'        => 'ユーザー種別',
		'description' => '執筆者の所属によって広告を分ける',
	);
} );
```

続いて、コンテキストを登録します。

```php
add_filter( 'taf_default_contexts', function( $contexts ) {
	return array_merge( $contexts, array(
		'editors' => array(
			'name' => '編集部',
			'group' => 'users',
		),
		'guests' => array(
			'name'  => 'ゲスト寄稿者',
			'group' => 'users',
		),
	) );
} );
```

続いて、表示する際にコンテキストを指定します。
どのポジションでどのコンテキストが有効になるかはテーマによって決定されるので、そのロジックを書いてください。

```php
<main class="entry-content">
	<div class="content-body">
		<?php the_content(); ?>
	</div>
	<footer class="entry-footer">
		<?php
		// 現在の投稿者から、ユーザーグループを取得します。
		// ここでは、他人のコンテンツを編集できる場合は編集部とみなします。
		$author = get_userdata( get_the_author_meta( 'ID' ) );
		$contexts = [ ( $author->has_cap( 'edit_others_posts' ) ) ? 'editors' : 'guests' ];
		do_action( 'after-content', '<div class="after-content">', '</div>', 2, $contexts );
		?>
	</footer>
</main>
```

---

&copy; 2025 [TAROSKY INC.](https://tarosky.co.jp)
