# Contact Form — Part 2: Validation & Error Handling

**Code Impact Academy | Frontend Mini Component**

## Objective

In Part 1, we learned how to collect form information and display a submission confirmation.

In Part 2, we will improve the form by checking user input before processing it.

We will learn how to:

1. Understand the browser's built-in validation.
2. Create a few additional validation rules using JavaScript.
3. Display meaningful validation messages.
4. Clear custom errors when the user corrects an input.
5. Connect validation to our existing Part 1 form-handling code.

**Important:** We will keep the existing HTML structure and CSS unchanged. Custom messages will use the browser's built-in validation popup through `setCustomValidity()` and `reportValidity()`. We will not add custom error-message elements beneath the fields.

---

## 1. Understand the validation we already have

Our existing HTML already includes validation attributes.

For example:

```html
<input
    type="text"
    id="fullname"
    name="fullname"
    required
>

<input
    type="email"
    id="email"
    name="email"
    required
>

<input
    type="number"
    id="age"
    name="age"
    min="10"
    max="100"
>
```

The browser understands these attributes:

| HTML attribute | What the browser checks |
|---|---|
| `required` | The field must not be empty |
| `type="email"` | The value must match the browser's email format check |
| `min="10"` | A number must not be below 10 |
| `max="100"` | A number must not be above 100 |

### Try it

Before writing JavaScript:

1. Submit the form with Full Name empty.
2. Enter an invalid email address.
3. Enter an age below 10 or above 100.

The browser should display its own validation message.

### Important: When does browser validation happen?

For a normal form submission, the browser checks its built-in constraints before it dispatches the `submit` event.

If a built-in constraint fails, the browser displays its validation message and the normal `submit` event handler does not run.

This means we can use the browser's built-in validation instead of writing JavaScript for every basic rule.

---

## 2. Understand the JavaScript validation methods

We will use three browser methods/properties.

### `checkValidity()`

Checks whether a form or form control satisfies its built-in validation constraints.

```js
const fullnameInput = document.querySelector("#fullname");

console.log(fullnameInput.checkValidity());
```

It returns:

- `true` if the control is valid.
- `false` if the control is invalid.

### `reportValidity()`

Checks validity and asks the browser to display its validation message when the control is invalid.

```js
fullnameInput.reportValidity();
```

### `setCustomValidity()`

Sets our own validation message for a form control.

```js
fullnameInput.setCustomValidity("Please enter your name.");
```

When a non-empty custom message is set, the control becomes invalid.

To clear the custom error, pass an empty string:

```js
fullnameInput.setCustomValidity("");
```

**Remember:**

| Method | Purpose |
|---|---|
| `checkValidity()` | Checks whether a control is valid |
| `reportValidity()` | Checks validity and displays the browser's message |
| `setCustomValidity()` | Sets or clears our own validation message |

---

## 3. Select the fields we want to validate

We will add custom rules for Full Name and Phone Number.

The existing HTML already handles required fields, email format and the age range. We will not duplicate those checks.

Add these selections near the top of `script.js`, after selecting the form:

```js
const contactForm = document.querySelector("form");

const fullnameInput = document.querySelector("#fullname");
const phoneInput = document.querySelector("#phone");
```

We use the existing IDs from the HTML. No HTML changes are needed.

---

## 4. Create a custom rule for Full Name

The `required` attribute prevents an empty value, but a user could enter only spaces.

For example:

```text
"     "
```

This is not useful as a name.

JavaScript provides `.trim()` to remove whitespace from the beginning and end of a string.

```js
fullnameInput.value.trim();
```

For example:

```js
const name = "   Daniyal   ";

console.log(name.trim());
```

Output:

```text
Daniyal
```

Now create the validation function:

```js
function validateFullName() {
    const fullname = fullnameInput.value.trim();

    if (fullname === "") {
        fullnameInput.setCustomValidity("Please enter your full name.");
        return false;
    }

    fullnameInput.setCustomValidity("");
    return true;
}
```

### Understand the function

1. Read the input value.
2. Use `.trim()` to remove surrounding whitespace.
3. If the result is empty, set a custom error message.
4. Otherwise, clear any old custom error.
5. Return `true` or `false` to indicate the result.

We are not changing the value shown in the input. We are only checking a trimmed copy of it.

---

## 5. Create a custom rule for Phone Number

Our existing phone input uses:

```html
<input type="tel" id="phone" name="phone" required>
```

`type="tel"` provides a phone-oriented input on some devices, but it does not automatically enforce a particular phone number length.

For this exercise, we will use a simple rule:

**The phone number must contain exactly 10 digits.**

Create this function:

```js
function validatePhone() {
    const phone = phoneInput.value.trim();

    if (phone.length !== 10 || isNaN(Number(phone))) {
        phoneInput.setCustomValidity("Please enter a valid 10-digit phone number.");
        return false;
    }

    phoneInput.setCustomValidity("");
    return true;
}
```

### Understand the new parts

- `.trim()` removes whitespace from the beginning and end.
- `.length` gives the number of characters in the string.
- `Number(phone)` attempts to convert the value into a number.
- `isNaN()` checks whether that conversion is not a valid number.
- `||` means OR. If either condition is true, the validation fails.

Examples:

| Input | Result |
|---|---|
| `9876543210` | Valid |
| `12345` | Invalid — too short |
| `123456789012` | Invalid — too long |
| `abcdefghij` | Invalid — not numeric |

This is a teaching rule for a 10-digit local number. It does not support country codes, spaces inside the number, or international formats.

---

## 6. Clear custom errors when the user edits a field

Suppose a user enters an invalid phone number. The browser displays our custom message.

The user then starts correcting the value. We should clear the old custom error so it does not remain attached to the field.

Add these event listeners:

```js
fullnameInput.addEventListener("input", function() {
    fullnameInput.setCustomValidity("");
});

phoneInput.addEventListener("input", function() {
    phoneInput.setCustomValidity("");
});
```

### What is the `input` event?

The `input` event runs when the user changes the value of an input.

Here, we use it to clear the previous custom validation message.

The next time the user submits the form, our validation functions check the updated values again.

**Note:** Clearing an old message does not automatically prove that the new value is valid. The validation functions still check the values when the form is submitted.

---

## 7. Connect validation to the submit event

Now we will update the submit event handler.

Our Part 1 code already starts like this:

```js
contactForm.addEventListener("submit", function(event) {
    event.preventDefault();

    // Part 1 form handling
});
```

Add the custom validation checks immediately after `event.preventDefault()`:

```js
contactForm.addEventListener("submit", function(event) {
    event.preventDefault();

    const isNameValid = validateFullName();
    const isPhoneValid = validatePhone();

    if (!isNameValid || !isPhoneValid) {
        contactForm.reportValidity();
        return;
    }

    // Continue with Part 1 form handling here
});
```

### Understand the flow

1. The user submits the form.
2. The browser first checks its built-in HTML constraints.
3. If those pass, our submit event handler runs.
4. We run our Full Name and Phone Number checks.
5. If either check fails, `reportValidity()` asks the browser to display the relevant message.
6. `return` stops the function, so Part 1 does not collect or process invalid data.
7. If both checks pass, the code continues to Part 1.

The existing browser validation handles the required fields, email format and age range. Our JavaScript adds the extra checks for whitespace-only names and the 10-digit phone rule.

---

## 8. Complete validation code

The following is the validation portion of `script.js`.

Place it after selecting the form and before the submit event handler:

```js
const contactForm = document.querySelector("form");

const fullnameInput = document.querySelector("#fullname");
const phoneInput = document.querySelector("#phone");

function validateFullName() {
    const fullname = fullnameInput.value.trim();

    if (fullname === "") {
        fullnameInput.setCustomValidity("Please enter your full name.");
        return false;
    }

    fullnameInput.setCustomValidity("");
    return true;
}

function validatePhone() {
    const phone = phoneInput.value.trim();

    if (phone.length !== 10 || isNaN(Number(phone))) {
        phoneInput.setCustomValidity("Please enter a valid 10-digit phone number.");
        return false;
    }

    phoneInput.setCustomValidity("");
    return true;
}

fullnameInput.addEventListener("input", function() {
    fullnameInput.setCustomValidity("");
});

phoneInput.addEventListener("input", function() {
    phoneInput.setCustomValidity("");
});

contactForm.addEventListener("submit", function(event) {
    event.preventDefault();

    const isNameValid = validateFullName();
    const isPhoneValid = validatePhone();

    if (!isNameValid || !isPhoneValid) {
        contactForm.reportValidity();
        return;
    }

    // Continue with Part 1 form handling here
});
```

The comment marks the place where the existing Part 1 code belongs. Do not create a second submit event listener. Keep one submit listener and place the Part 1 data collection, confirmation and reset code after the validation check.

---

## 9. Final combined submission flow

Your final submit handler should follow this order:

```js
contactForm.addEventListener("submit", function(event) {
    event.preventDefault();

    // 1. Validate custom rules
    const isNameValid = validateFullName();
    const isPhoneValid = validatePhone();

    // 2. Stop if custom validation fails
    if (!isNameValid || !isPhoneValid) {
        contactForm.reportValidity();
        return;
    }

    // 3. Continue with Part 1
    const formData = new FormData(contactForm);

    // Read the form values
    // Prepare optional-field fallback values
    // Display the confirmation

    // 4. Reset after successful processing
    contactForm.reset();
});
```

Use your complete Part 1 implementation for the marked section. The important change is that validation happens before `FormData` is collected.

---

## 10. Testing checklist

Test each case separately.

### Full Name

- [ ] Leave the field empty — browser's `required` validation should appear.
- [ ] Enter only spaces — custom Full Name message should appear.
- [ ] Enter a real name — custom validation should pass.

### Phone Number

- [ ] Enter fewer than 10 digits — custom message should appear.
- [ ] Enter more than 10 digits — custom message should appear.
- [ ] Enter letters — custom message should appear.
- [ ] Enter exactly 10 digits — custom validation should pass.

### Correcting errors

- [ ] Trigger a custom error.
- [ ] Edit the field.
- [ ] Confirm the old custom error is cleared.
- [ ] Submit again and check the updated value.

### Existing browser validation

- [ ] Leave another required field empty.
- [ ] Enter an invalid email.
- [ ] Enter an age outside the allowed range.
- [ ] Confirm the browser blocks submission.

### Successful submission

- [ ] Enter valid information.
- [ ] Submit the form.
- [ ] Confirm the Part 1 confirmation still appears.
- [ ] Confirm the form resets after successful processing.

---

## 11. Common mistakes

### Forgetting to clear a custom validity message

Once a non-empty custom message is set, the field remains invalid until the message is cleared.

Use:

```js
phoneInput.setCustomValidity("");
```

### Calling `reportValidity()` without setting a message

`reportValidity()` displays the browser's validation feedback for an invalid control. It does not create our custom rule. Set the message with `setCustomValidity()` first.

### Forgetting `return`

If validation fails but the function does not stop, the Part 1 code may still run.

Use:

```js
if (!isNameValid || !isPhoneValid) {
    contactForm.reportValidity();
    return;
}
```

### Creating two submit event listeners

Do not keep one submit listener for Part 1 and create another for Part 2. Put the validation checks at the beginning of the existing listener, then keep the Part 1 code after them.

### Assuming `type="tel"` checks the phone number

`type="tel"` does not enforce the 10-digit rule in our form. That is why we added our own JavaScript check.

### Assuming client-side validation is security

Browser validation improves user experience, but it can be bypassed. A real application must validate data again on the server before accepting or storing it.

---

## 12. JavaScript concepts used in Part 2

| Concept | Purpose |
|---|---|
| `.value` | Reads the current input value |
| `.trim()` | Removes whitespace from the beginning and end |
| `.length` | Gets the number of characters |
| `Number()` | Converts a value to a number when possible |
| `isNaN()` | Checks whether a value is not a valid number |
| `if/else` | Runs code based on a condition |
| `||` | OR operator |
| `return` | Exits a function and can return a result |
| `setCustomValidity()` | Sets or clears a custom validation message |
| `checkValidity()` | Checks built-in validity constraints |
| `reportValidity()` | Checks validity and displays browser feedback |
| `input` event | Runs when the user changes an input value |

## Final understanding

Part 1 taught us how to collect and process form information.

Part 2 taught us how to check that information before processing it.

**Final form flow:**

Select form → Listen for submit → Browser validation → Custom JavaScript validation → Collect form data → Display confirmation → Reset form.

This completes our Contact Form JavaScript practical. The next step, when we are ready for backend development, will be sending valid enquiries to a server and storing them.
