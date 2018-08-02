**functions.php**

```php
// Hide default wysiwyg for specific pages
add_action( 'admin_head', 'hide_editor' );
function hide_editor() {
    $template_file = basename( get_page_template() );
    if(in_array($template_file, ['home.php', 'services.php', 'join-us.php'])){
        remove_post_type_support('page', 'editor');
    }
}
```
