For lazyloading we use [lazysizes](https://github.com/aFarkas/lazysizes).

**app.js**

```javascript
import lazysizes from 'lazysizes'
```

**functions.php**

```php
add_filter( 'timber/twig', function( \Twig_Environment $twig ) {
// Hande lazysizes img src/srcset
    $twig->addFunction(new Timber\Twig_Function('lazy_src', function($field, $extra_class = '', $default_size = 'tablet'){
        $image  = new Timber\Image($field['image']);
        $srcset = [];

        foreach (IMAGE_SIZES as $name => $width){
            array_push($srcset, $image->src($name).' '.$width.'w');   
        } 

        // return 'src="'.$image->src($default_size).'" data-srcset="'.join(',', $srcset).'" class="lazyload"';
        return 'data-srcset="'.join(',', $srcset).'" class="lazyload '.$extra_class.'"';
    }));  

    return $twig;
});

// Configure custom image sizes
DEFINE('IMAGE_SIZES', [
    'tablet' => 1088,
    'desktop' => 1280,
    'widescreen' => 1472,
    'fullhd' => 2000
]);

// Add custom image sizes to WP generation
foreach (IMAGE_SIZES as $name => $width){
    add_image_size($name, $width);  
}
```

**usage in twig templates**

```twig
{# For ACF field #}
<img {{lazy_src(post.get_field('some-group-with-an-image'))}}>
```

**generate images**

`make images`