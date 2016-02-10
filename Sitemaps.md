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

### Backdrop
Sitemaps support custom image background configuration aka backdrop. It is possible to define separate backdrop for each sitemap and orientation.

#### Sources
There are web services that provide free image collections that are could be a great use here.
For example, using [Unsplash](https://source.unsplash.com) service it is possible to get random backdrop images from 6 different collections:
* buildings
* food
* nature
* people
* technology
* objects

```
https://source.unsplash.com/category/nature/1600x900
```

#### Configuration
There are 2 ways to define backdrop:
* Using Image element with static URL
  ```
  sitemap backdrop label="Home"
  {
    Image label="{item:backdrop}" url="https://source.unsplash.com/category/nature/1600x900"

    [CONFIGS]
  }
  ```
* Using Text element with a String item that has backdrop URL. This allows for dynamic backdrop images.
  ```
  sitemap backdrop label="Home"
  {
    Text item=Image_Backdrop label="{item:backdrop}"

    [CONFIGS]
  }
  ```

To specify backdrop for specific orientation use either _backdrop-landscape_ or _backdrop-portrait_ item.
  ```
  sitemap backdrop label="Home"
  {
    Image label="{item:backdrop-landscape}" url="https://source.unsplash.com/category/nature/1600x900"
    Image label="{item:backdrop-portrait}" url="https://source.unsplash.com/category/nature/900x1600"

    [CONFIGS]
  }
  ```

[[images/sitemap-backdrop.png]]