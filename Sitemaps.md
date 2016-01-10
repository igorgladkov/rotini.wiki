### Overview
The sitemap configuration goes as follows:
* Each defined sitemap makes one item in the navigation drawer
* Each defined sitemap page (Text block) makes one tab on a sitemap page
* Each defined frame (inside sitemap or sitemap page) makes one widget

### Examples

#### List of sitemaps
Sitemap labels will be shown as items in the list  
[[images/screenshot-1.png]]

#### Sitemap (no pages)
```
sitemap location label="Location"
{
  Frame label="{widget:mode}" {
    [CONFIG]
  }
  
  Frame label="{widget:mode}" {
    [CONFIG]
  }
 
  Frame label="{widget:map,size:fill}" {
    [CONFIG]
  }
}
```
[[images/screenshot-3.png]]

#### Sitemap with pages
Text block labels will be shown as tabs  
```
sitemap home label="Home"
{
  Text label="Lights" {
    [CONFIG]
  }

  Text label="Entertainment" {
    [CONFIG]
  }

  Text label="Sensors" {
    [CONFIG]
  }

  Text label="Batteries" {
    [CONFIG]
  }
}
```
[[images/screenshot-2.png]]