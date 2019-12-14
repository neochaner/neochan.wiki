# Add-ons for extend board functionality. 

Add-ons are located in the /templates/themes directory
The add-on must contain at least two files - **info.php** and **theme.php**
 

> **info.php** - contains the name, description, configuration and install/build callbacks

> **theme.php** - contains event receiver and addon code.
-----------

 
Example info.php: 
```
<?php

// Description
$theme['name'] 		= 'Mytheme Extension';
$theme['description'] 	= 'Its example extension for chan';
$theme['version'] 	= 'v1.0';

// Script to be added to main.js when the theme is turned on (rebuild required)
$theme['js']		= 'script.js'; 


// textbox
$theme['config'][] = array(
	'title' => 'its a text option',
	'name' => 'myparam1',
	'type' => 'text',
	'comment' => 'example comment...',
	'default' => '',
);

// checkbox
$theme['config'][] = array(
	'title' => 'Im a checkbox!',
	'name' => 'myparam2',
	'type' => 'checkbox',
	'default' => false,
);

// called before installing the theme, you can check the configuration and cancel the installation
$theme['install_callback'] = 'mytheme_install';

// called when an event occurs (post/post-delete and other)
$theme['build_function'] = 'mytheme_build'; 


if (!function_exists('mytheme_install')) {
	function mytheme_install($settings) {
		if (!is_numeric($settings['myparam1']))
			return Array(false, 'Install theme failed! You must enter text option!');
		}
}


```

Example theme.php: 
```
<?php
include_once $config['dir']['themes'] . '/mytheme/info.php';
	
	function mytheme_build($action, $settings, $board) {
		// Possible values for $action:
		//	- all (rebuild everything, initialization)
		//	- news (news has been updated)
		//	- boards (board list changed)
		
		Basic::build($action, $settings);
	}
```

