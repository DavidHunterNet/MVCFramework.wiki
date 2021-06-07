# Getting Started

Download the latest code as a ZIP Archive, and extract it to your working directory.

Make sure your folder structure for the project has an area for private files and public files. Put the framework as is in the private area to prevent it being accessible over the internet when published.

From now on, when I mention public folder, I mean the folder that will be web accessible when published, and when I mention private folder, I mean anywhere outside of the public folder that is not accessible over the internet. (I recommend creating folders called public and private to make this easier to understand, but that is personal preference)

## Initialise the Project

Create a file within your public folder called `index.php`, and type in the following code.

```php
<?php

require_once "../private/init.php";
```

This will load in a file we are about to create in the private folder to initialise our app. It is recommended to keep the code in a non-public folder where possible, and with the magic of requiring in files, we can achieve just one line of code available publicly.

Now create a file within your private folder to contain the following initialisation code. If you don't like `init` as a filename, you can change it, but remember to update your `index.php` file in the public folder so it pulls in the correct file.

```php
<?php

require_once __DIR__ . "/vendor/autoload.php";

use DavidHunterNet\MVCFramework\App;

$app = new App();

$router = $app->getRouter();


// Your routes will go here.


$router->execute( $_SERVER['REQUEST_METHOD'], $_SERVER['HTTP_HOST'], $_SERVER['REQUEST_URI'] );
```

**What is this file doing?**

Firstly it loads the auto loader to save us typing a few require_once's.

Then a use statement for the App class within the framework, followed by a variable containing a new instance of it.

After that we get the Router instance from the App so we can create our routes (discussed further down), and some space for our routes to go.

Lastly we execute a route based on the current request method, hostname/domain, and the request uri ( the /something ).

## Continue Reading

How to Create Routes and Controllers are on their respective pages to make reading them easier.

Thank you so much for trying out my MVC Framework. If you have any issues, you can reach me via email (address on profile).