### Overview
The sitemap configuration goes as follows:
* Each defined sitemap makes one item in the navigation drawer
* Each defined sitemap page (Text block) makes one tab on a sitemap page
* Each defined frame (inside sitemap or sitemap page) makes one widget

### Configuration

#### Compatibility
Each sitemap that is configured to work with the app should be have `{rotini:true}` in its label.
````
sitemap home label="Home {rotini:true}"
{
  [CONFIG]
}
````

#### List of sitemaps
Compatible sitemap labels will be shown as items in the list.

[[images/screenshot-1.png]]

Each sitemap can also have a custom icon that will be shown in the list:
````
sitemap home label="Home {rotini:true,icon:home}"
{
  [CONFIG]
}
````

#### Sitemap (no pages)
```
sitemap location label="Location {rotini:true}"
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
sitemap home label="Home {rotini:true}"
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

### PIN Security
An access to a sitemap through UI can be secured by a PIN, which is supplied by server configuration. This is not intended to provide security against access to a server, rather a reasonable way to prevent easy access to certain parts of the application.

PIN code is configured in a sitemap using sha-256 base64 hash of the PIN code. Hash can be generated in many ways such as this online [hash generator](http://approsto.com/sha-generator).
The client will hash PIN code provided by a user and compare it against master PIN code from the server without transmitting raw PIN code. This ensures that PIN code is never sent in clear text.

After sitemap is unlocked it will stay that way until either of the following:
* app is closed
* user navigates to different sitemap
* 5 minutes has passed

Below is an example of a sitemap secured by PIN 1234:
```
sitemap secured label="Secured {rotini:true}"
{
  Text label="{item:pin} [A6xnQhbz4Vx2HuGl4lXwZ5U2I8iziLRFnhP5eNfIRvQ]"

  Text label="Lights" {
    [CONFIG]
  }
}
```

PIN can also be configured through an item:
```
sitemap secured label="Secured {rotini:true}"
{
  Text item=Pin_Hash label="{item:pin}"

  Text label="Lights" {
    [CONFIG]
  }
}
```
[[images/sitemap-pin.png]]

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
  sitemap backdrop label="Home {rotini:true}"
  {
    Image label="{item:backdrop}" url="https://source.unsplash.com/category/nature/1600x900"

    [CONFIGS]
  }
  ```
* Using Text element with a String item that has backdrop URL. This allows for dynamic backdrop images.
  ```
  sitemap backdrop label="Home {rotini:true}"
  {
    Text item=Image_Backdrop label="{item:backdrop}"

    [CONFIGS]
  }
  ```

To specify backdrop for specific orientation use either _backdrop-landscape_ or _backdrop-portrait_ item.
  ```
  sitemap backdrop label="Home {rotini:true}"
  {
    Image label="{item:backdrop-landscape}" url="https://source.unsplash.com/category/nature/1600x900"
    Image label="{item:backdrop-portrait}" url="https://source.unsplash.com/category/nature/900x1600"

    [CONFIGS]
  }
  ```

[[images/sitemap-backdrop.png]]