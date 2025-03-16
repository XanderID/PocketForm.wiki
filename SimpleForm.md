## Overview

**SimpleForm** is designed for creating simple menu-based interfaces where players select an option from a list of buttons. It is ideal for main menus, quick selections, and straightforward navigation.

## Using Helper

First, import the `PocketFormHelper` class and then use it as shown in the example:

```php
use XanderID\PocketForm\PocketFormHelper;
use XanderID\PocketForm\simple\SimpleFormResponse;
use pocketmine\player\Player;

$form = PocketFormHelper::menu(
    'Main Menu', // Title
    'Please select an option:', // Content
    ['Play', 'Settings', 'Exit'], // Options
    function (SimpleFormResponse $response) {
        $player = $response->getPlayer();
        // Process the selected button (retrieve via $response->getSelected())
    }
);

// Send the form to the player.
$player->sendForm($form);
```

Alternatively, if you have many functions for redirecting, you can use the Callable Builder. For example:

```php
use XanderID\PocketForm\PocketFormHelper;
use XanderID\PocketForm\Utils;
use pocketmine\player\Player;

public function serverList(Player $player){
    $player->sendMessage('Welcome to Server List');
}

public function serverSettings(Player $player){
    $player->sendMessage('Welcome to Server Settings');
}

$form = PocketFormHelper::menu(
    'Main Menu', // Title
    'Please select an option:', // Content
    ['Play', 'Settings', 'Exit'], // Options
    Utils::createMenuCall([
        fn(Player $player) => $this->serverList($player),
        fn(Player $player) => $this->serverSettings($player)
        // Since the third element in the array is 'Exit', nothing needs to be added.
    ]) // Options Callback
);

// Send the form to the player.
$player->sendForm($form);
```

## Using Instance

You can also create a SimpleForm by instantiating it. For example:

```php
use XanderID\PocketForm\simple\SimpleForm;
use XanderID\PocketForm\simple\SimpleFormResponse;
use XanderID\PocketForm\simple\element\Button;
use XanderID\PocketForm\simple\element\ButtonImage;

$form = new SimpleForm('Main Menu');
$form->setBody('Please select an option:');

// Without Image
$trash = new Button('Trash');
$form->addElement($trash);

// With Image
$diamond_sword = new Button('Diamond Sword', ButtonImage::path('textures/items/diamond_sword'));
$form->addElement($diamond_sword);

// With an On Click Listener
$apple = new Button('Apple', ButtonImage::path('textures/items/apple'));
$apple->onClick(function(Player $player): void{
    $player->sendMessage("I really like Apple!");
});
$form->addElement($apple);

// Response Listener for all buttons except those with an onClick listener
$form->onResponse(function(SimpleFormResponse $response): void{
    $player = $response->getPlayer();
    $selected = $response->getSelected();
    $player->sendMessage('You have selected: ' . $selected->getId());
});

$player->sendForm($form);
```

## Using Instance and Legacy Code

You can also create a SimpleForm by instantiating it with legacy code. For example:

```php
use XanderID\PocketForm\simple\SimpleForm;
use XanderID\PocketForm\simple\SimpleFormResponse;

$form = new SimpleForm('Main Menu');
$form->setBody('Please select an option:');

// Add a single button
$form->addButton('Trash');

// Add a single button with an image
$form->addButton('Diamond Sword', 0, 'textures/items/diamond_sword');

// Add multiple buttons
$form->addButtons(['Apple', 'Obsidian']);

$form->onResponse(function(SimpleFormResponse $response): void{
    $player = $response->getPlayer();
    $selected = $response->getSelected();
    $player->sendMessage('You have selected: ' . $selected->getId());
});
$player->sendForm($form);
```