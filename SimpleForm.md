## Overview

**SimpleForm** is designed for creating simple menu-based interfaces where players select an option from a list of buttons. It is ideal for main menus, quick selections, and straightforward navigation. With SimpleForm, you can easily set up a list of options and handle the player's selection with minimal code.

---

## Using Helper

You can create a SimpleForm using the `PocketFormHelper::menu` method. This approach simplifies form creation by handling most of the boilerplate for you.

```php
use XanderID\PocketForm\PocketFormHelper;
use XanderID\PocketForm\simple\SimpleFormResponse;
use pocketmine\player\Player;

$form = PocketFormHelper::menu(
    'Main Menu',               // Title
    'Please select an option:',// Content
    ['Play', 'Settings', 'Exit'], // Options
    function (SimpleFormResponse $response) {
        $player = $response->getPlayer();
        // Process the selected button (retrieve via $response->getSelected())
        $selected = $response->getSelected();
        $player->sendMessage('You have selected: ' . $selected->getId());
    }
);

// Send the form to the player.
$player->sendForm($form);
```

Alternatively, if you have many redirecting functions, you can use the Callable Builder. For example:

```php
use XanderID\PocketForm\PocketFormHelper;
use XanderID\PocketForm\Utils;
use pocketmine\player\Player;

public function serverList(Player $player) {
    $player->sendMessage('Welcome to the Server List');
}

public function serverSettings(Player $player) {
    $player->sendMessage('Welcome to Server Settings');
}

$form = PocketFormHelper::menu(
    'Main Menu',               // Title
    'Please select an option:',// Content
    ['Play', 'Settings', 'Exit'], // Options
    Utils::createMenuCall([
        fn(Player $player) => $this->serverList($player),
        fn(Player $player) => $this->serverSettings($player)
        // No callback needed for the third option ('Exit')
    ])
);

// Send the form to the player.
$player->sendForm($form);
```

---

## Using Instance

You can also create a SimpleForm by instantiating it directly and manually adding each button element. This approach provides granular control over the elements you add.

```php
use XanderID\PocketForm\simple\SimpleForm;
use XanderID\PocketForm\simple\SimpleFormResponse;
use XanderID\PocketForm\simple\element\Button;
use XanderID\PocketForm\simple\element\ButtonImage;
use pocketmine\player\Player;

$form = new SimpleForm('Main Menu');
$form->setBody('Please select an option:');

// Add a button without an image.
$trashButton = new Button('Trash');
$form->addElement($trashButton);

// Add a button with an image.
$diamondSwordButton = new Button('Diamond Sword', ButtonImage::path('textures/items/diamond_sword'));
$form->addElement($diamondSwordButton);

// Add a button with an onClick listener.
$appleButton = new Button('Apple', ButtonImage::path('textures/items/apple'));
$appleButton->onClick(function(Player $player): void {
    $player->sendMessage("I really like Apple!");
});
$form->addElement($appleButton);

// Set the response listener for all buttons (except those handled by onClick).
$form->onResponse(function(SimpleFormResponse $response): void {
    $player = $response->getPlayer();
    $selected = $response->getSelected();
    $player->sendMessage('You have selected: ' . $selected->getId());
});

$player->sendForm($form);
```

---

## Using Instance and Legacy Code

For legacy code, you can create a SimpleForm by directly instantiating it and using legacy methods like `addButton` and `addButtons`.

```php
use XanderID\PocketForm\simple\SimpleForm;
use XanderID\PocketForm\simple\SimpleFormResponse;
use pocketmine\player\Player;

$form = new SimpleForm('Main Menu');
$form->setBody('Please select an option:');

// Add a single button.
$form->addButton('Trash');

// Add a single button with an image.
$form->addButton('Diamond Sword', 0, 'textures/items/diamond_sword');

// Add multiple buttons.
$form->addButtons(['Apple', 'Obsidian']);

$form->onResponse(function(SimpleFormResponse $response): void {
    $player = $response->getPlayer();
    $selected = $response->getSelected();
    $player->sendMessage('You have selected: ' . $selected->getId());
});

$player->sendForm($form);
```