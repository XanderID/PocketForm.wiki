## Overview

**ModalForm** is used to display confirmation dialogs with two buttons: submit and cancel. This form type is typically used to confirm an action, such as "Are you sure you want to delete User Data?".

## Using Helper

First, import the `PocketFormHelper` class and then use it as shown in the example:

```php
use XanderID\PocketForm\modal\ModalFormResponse;
use XanderID\PocketForm\PocketFormHelper;
use pocketmine\player\Player;

$form = PocketFormHelper::confirm(
    'Confirmation',
    'Are you sure to delete User Data?',
    function(ModalFormResponse $response): void{
        $player = $response->getPlayer();
        $isYes = $response->getChoice();
        if($isYes){
            $player->sendMessage('Deleted');
        } else {
            $player->sendMessage('Cancelled');
        }
    },
    'Sure', // Optional, default is Minecraft Translated YES
    'Cancel' // Optional, default is Minecraft Translated NO
);

// Send the form to the player.
$player->sendForm($form);
```

---

## Using Instance

You can also create a ModalForm by instantiating it. For example:

```php
use XanderID\PocketForm\modal\ModalForm;
use XanderID\PocketForm\modal\ModalFormResponse;
use pocketmine\player\Player;

$form = new ModalForm('Confirmation'); // Title
$form->setBody('Are you sure to delete User Data?'); // Content
$form->setSubmit('Sure'); // Submit Button, Optional
$form->setCancel('Cancel'); // Cancel Button, Optional
$form->onResponse(function(ModalFormResponse $response): void{
    $player = $response->getPlayer();
    $isYes = $response->getChoice();
    if($isYes){
        $player->sendMessage('Deleted');
    } else {
        $player->sendMessage('Cancelled');
    }
});

// Send the form to the player.
$player->sendForm($form);
```