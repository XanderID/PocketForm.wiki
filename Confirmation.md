## Overview

Confirmation allows you to attach a modal dialog to a button or form element. When the user interacts with that element, the confirmation dialog is displayed, asking the user to verify their choice. This is particularly useful for critical actions such as deleting data, resetting settings, or submitting irreversible actions.

## Using Confirmation in SimpleForm

SimpleForm buttons can be enhanced with confirmation dialogs using the `confirm` method on a Button element. When the button is clicked, a confirmation dialog will appear. If the user confirms, the action is executed; otherwise, it is canceled.

### Example: SimpleForm with Button Confirmation

```php
use XanderID\PocketForm\simple\SimpleForm;
use XanderID\PocketForm\simple\element\Button;
use XanderID\PocketForm\simple\SimpleFormResponse;
use pocketmine\player\Player;

// Create a SimpleForm instance.
$form = new SimpleForm('Main Menu');
$form->setBody('Please select an option:');

// Create a button and attach a confirmation dialog.
$deleteButton = new Button('Delete Account');
$deleteButton->confirm('Are you sure you want to delete your account?');

// Add the button to the form.
$form->addElement($deleteButton);

// Set a response listener.
$form->onResponse(function(SimpleFormResponse $response): void {
    $player = $response->getPlayer();
    $selected = $response->getSelected();
    // Process the selected button.
    $player->sendMessage('You have selected: ' . $selected->getId());
});

// Send the form to the player.
$player->sendForm($form);
```

In this example, when the "Delete Account" button is clicked, the player will be prompted with a confirmation message. Only after confirming will the associated action (e.g., deletion) be processed.

## Using Confirmation in CustomForm

CustomForm elements can also have confirmation dialogs attached. This is useful if you want to ensure that users verify their input or actions on specific elements (like submitting sensitive data).

### Example: CustomForm with Element Confirmation

```php
use XanderID\PocketForm\custom\CustomForm;
use XanderID\PocketForm\custom\CustomFormResponse;
use XanderID\PocketForm\custom\element\Input;
use XanderID\PocketForm\custom\element\Toggle;
use pocketmine\player\Player;

// Create a CustomForm instance.
$form = new CustomForm('Settings');

// Add an input element with confirmation.
$input = new Input('Enter new username', 'Your username here', 'JohnDoe');
$form->addElement($input);

// Add a toggle element with confirmation.
$toggle = new Toggle('Enable Notifications', false);
$toggle->confirm('Are you sure you want to enable notifications?');
$form->addElement($toggle);

// Set a response listener.
$form->onResponse(function(CustomFormResponse $response): void {
    $player = $response->getPlayer();
    // Using array destructuring to get values.
    [$username, $notifications] = $response->getValues();
    $player->sendMessage('Settings updated. New username: ' . $username);
});

// Add Confirmation
$form->confirm('Are you sure you want to change your username?');

// Send the form to the player.
$player->sendForm($form);
```