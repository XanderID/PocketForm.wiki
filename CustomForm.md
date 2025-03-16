## Overview

**CustomForm** lets you build complex, interactive forms with a rich variety of elements. It supports:

- **Input:** Text fields for user input.
- **Dropdown:** Lists for selecting an option.
- **Label:** Displaying static text.
- **Slider:** Selecting numeric values within a range.
- **StepSlider:** Selecting a value from predefined steps.
- **Toggle:** Boolean switches (on/off).

CustomForm is ideal for registration forms, settings panels, or any scenario where you need to capture diverse user inputs.

---

## Using Helper

You can create a CustomForm using the `PocketFormHelper::custom` method. In the example below, multiple elements are passed to the form:

```php
use XanderID\PocketForm\PocketFormHelper;
use XanderID\PocketForm\custom\CustomFormResponse;
use XanderID\PocketForm\custom\element\Input;
use XanderID\PocketForm\custom\element\Label;
use XanderID\PocketForm\custom\element\Dropdown;
use XanderID\PocketForm\custom\element\Slider;
use XanderID\PocketForm\custom\element\StepSlider;
use XanderID\PocketForm\custom\element\Toggle;
use pocketmine\player\Player;

// Create multiple elements for the custom form.
$elements = [
    // Text input element.
    new Input('Enter your name', 'Your name here', 'John Doe'),
    // Static label element.
    new Label('Please review the following information:'),
    // Dropdown element with options.
    new Dropdown('Select your role', ['Admin', 'User', 'Guest'], 1),
    // Slider element for numeric input.
    new Slider('Set your volume', 0, 100, 5, 50),
    // Step slider element for selecting discrete values.
    new StepSlider('Select difficulty', [1, 2, 3, 4, 5], 2),
    // Toggle element for boolean choice.
    new Toggle('Agree to terms', false)
];

// Create a CustomForm using the helper.
$form = PocketFormHelper::custom(
    'Registration Form', // Title
    $elements,           // Array of elements
    function (CustomFormResponse $response) {
        /** @var Player $player */
        $player = $response->getPlayer();

        // Use array destructuring to assign values.
        [$name, $info, $role, $volume, $difficulty, $agreed] = $response->getValues();
        $player->sendMessage('Registration complete. Your name: ' . $name);
    }
);

$form->setSubmit('Register'); // change the submit button, default 'Submit'

// Send the form to the player.
$player->sendForm($form);
```

---

## Using Instance

You can also create a CustomForm by directly instantiating it and manually adding each element with the `addElement()` method:

```php
use XanderID\PocketForm\custom\CustomForm;
use XanderID\PocketForm\custom\CustomFormResponse;
use XanderID\PocketForm\custom\element\Input;
use XanderID\PocketForm\custom\element\Label;
use XanderID\PocketForm\custom\element\Dropdown;
use XanderID\PocketForm\custom\element\Slider;
use XanderID\PocketForm\custom\element\StepSlider;
use XanderID\PocketForm\custom\element\Toggle;
use pocketmine\player\Player;

$form = new CustomForm('Registration Form');
$form->setBody('Please fill in the following details:');

// Manually add each element one by one.
$form->addElement(new Input('Enter your name', 'Your name here', 'John Doe'));
$form->addElement(new Label('Please review the following information:'));
$form->addElement(new Dropdown('Select your role', ['Admin', 'User', 'Guest'], 1));
$form->addElement(new Slider('Set your volume', 0, 100, 5, 50));
$form->addElement(new StepSlider('Select difficulty', [1, 2, 3, 4, 5], 2));
$form->addElement(new Toggle('Agree to terms', false));

$form->onResponse(function (CustomFormResponse $response): void {
    /** @var Player $player */
    $player = $response->getPlayer();
    
    // Use array destructuring for the response values.
    [$name, $info, $role, $volume, $difficulty, $agreed] = $response->getValues();
    $player->sendMessage('Registration complete. Your name: ' . $name);
});

$form->setSubmit('Register'); // change the submit button, default 'Submit'

// Send the form to the player.
$player->sendForm($form);
```

---

## Using Instance and Legacy Code

For legacy code users, you can create a CustomForm by instantiating it and setting the elements:

```php
use XanderID\PocketForm\custom\CustomForm;
use XanderID\PocketForm\custom\CustomFormResponse;
use XanderID\PocketForm\custom\element\Input;
use XanderID\PocketForm\custom\element\Label;
use XanderID\PocketForm\custom\element\Dropdown;
use XanderID\PocketForm\custom\element\Slider;
use XanderID\PocketForm\custom\element\StepSlider;
use XanderID\PocketForm\custom\element\Toggle;
use pocketmine\player\Player;

$form = new CustomForm('Registration Form');
$form->setBody('Please fill in the following details:');

// Add elements individually.
$form->addInput('Enter your name', 'Your name here', 'John Doe');
$form->addLabel('Please review the following information:');
$form->addDropdown('Select your role', ['Admin', 'User', 'Guest'], 1);
$form->addSlider('Set your volume', 0, 100, 5, 50);
$form->addStepSlider('Select difficulty', [1, 2, 3, 4, 5], 2);
$form->addToggle('Agree to terms', false);

$form->onResponse(function (CustomFormResponse $response): void {
    /** @var Player $player */
    $player = $response->getPlayer();

    // Use array destructuring for the response values.
    [$name, $info, $role, $volume, $difficulty, $agreed] = $response->getValues();
    $player->sendMessage('Registration complete. Your name: ' . $name);
});

$form->setSubmit('Register'); // change the submit button, default 'Submit'

// Send the form to the player.
$player->sendForm($form);
```