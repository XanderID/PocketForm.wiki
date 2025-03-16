## Overview
Validation in **CustomForm** ensures that user inputs meet specific criteria before submission. This helps maintain data integrity and prevent errors.

## Available Validators
Each **CustomForm** element can have validators applied to it. Below are the available validators:

## TypeValidator
Ensures the input matches a specific type Text or Number.

```php
use XanderID\PocketForm\custom\validator\TypeValidator;
use XanderID\PocketForm\custom\element\Input;

$inputField = new Input('Enter Age:', '18');
$inputField->validator(TypeValidator::NUMBER());
```

## CustomValidator
Create your own Validator with Closure

```php
use XanderID\PocketForm\custom\validator\CustomValidator;
use XanderID\PocketForm\custom\element\Input;

$bannedWords = ['spam', 'scam', 'phishing'];
$validator = new CustomValidator(function($data) use ($bannedWords): ?string {
	if (in_array($data, $bannedWords)) {
		return "The input contains a banned word: {$word}."; // If not Valid send Error
	}
	return null; // If Valid return null
});

$inputField = new Input('Username:', 'Enter your username');
$inputField->validator($validator);
```