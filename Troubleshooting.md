### CMB2_META_BOX_URL Issues

If you're having issues with CMB2 not loading its files properly, you can modify the `CMB2_META_BOX_URL` via the `cmb2_meta_box_url` filter.

```php
function update_cmb2_meta_box_url( $url ) {
	// modify the url here
	return $url;
}
add_filter( 'cmb2_meta_box_url', 'update_cmb2_meta_box_url' );
```
