## Overview

**ModalForm** displays a dialog that prompts the player to confirm or cancel a specific action. It features two customizable buttons—one for submitting (confirming) and one for canceling the action. This form type is typically used for critical operations, for example, confirming "Are you sure you want to delete user data?" before proceeding.

---

## Using Helper

You can easily create a ModalForm using the `PocketFormHelper::confirm` method. The example below demonstrates how to build a confirmation dialog using helper methods:

```php
use XanderID\PocketForm\modal\ModalFormResponse;
use XanderID\PocketForm\PocketFormHelper;
use pocketmine\player\Player;

// Create a confirmation dialog using the helper method.
$form = PocketFormHelper::confirm(
    'Confirm Action', // Form title
    'Are you sure you want to delete the user data?', // Form content
    function(ModalFormResponse $response): void {
        /** @var Player $player */
        $player = $response->getPlayer();
        // Get the player's choice: true means confirm, false means cancel.
        $isConfirmed = $response->getChoice();
        if ($isConfirmed) {
            $player->sendMessage('User data has been deleted.');
        } else {
            $player->sendMessage('Deletion cancelled.');
        }
    },
    'Yes, delete', // Custom submit button text (optional)
    'No, cancel'   // Custom cancel button text (optional)
);

// Send the form to the player.
$player->sendForm($form);
```

---

## Using Instance

Alternatively, you can instantiate a ModalForm directly and set up the properties manually. This approach provides you with more control over the form configuration:

```php
use XanderID\PocketForm\modal\ModalForm;
use XanderID\PocketForm\modal\ModalFormResponse;
use pocketmine\player\Player;

$form = new ModalForm('Confirm Action'); // Set the form title.
$form->setBody('Are you sure you want to delete the user data?'); // Set the form content.
$form->setSubmit('Yes, delete'); // Customize the submit button text (optional).
$form->setCancel('No, cancel');  // Customize the cancel button text (optional).

$form->onResponse(function(ModalFormResponse $response): void {
    /** @var Player $player */
    $player = $response->getPlayer();
    $isConfirmed = $response->getChoice(); // Retrieve the player's choice.
    if ($isConfirmed) {
        $player->sendMessage('User data has been deleted.');
    } else {
        $player->sendMessage('Deletion cancelled.');
    }
});

// Send the form to the player.
$player->sendForm($form);
```

---

These examples demonstrate how to create a ModalForm using both helper methods and direct instance creation. Customize the button texts and messages as needed to fit your application's requirements.