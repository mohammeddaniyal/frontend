# Contact Form — Complete JavaScript Reference Guide

**Code Impact Academy | Frontend Mini Component**

## Objective

In this practical, we will make the existing Contact Form interactive using JavaScript.

The HTML and CSS already provide the form layout and styling. We will keep them as they are and use JavaScript to:

1. Detect when the user submits the form.
2. Prevent the browser's default page reload.
3. Collect the values entered by the user.
4. Read radio button and checkbox selections.
5. Display a submission confirmation.
6. Reset the form after submission.

**Important:** This practical demonstrates form handling in the browser. It does not send enquiries to an academy server or save them in a database. That requires a backend, which we can learn later.

---

## 1. Understand the existing form

Our HTML already contains these form controls:

| Field | HTML control | `name` attribute |
|---|---|---|
| Full Name | Text input | `fullname` |
| Email Address | Email input | `email` |
| Phone Number | Telephone input | `phone` |
| Age | Number input | `age` |
| Preferred Joining Date | Date input | `joining-date` |
| Select Your Course | Select dropdown | `course` |
| Preferred Batch | Radio buttons | `batch` |
| Preferred Learning Mode | Checkboxes | `learning-mode` |
| Your Message | Textarea | `message` |

The `name` attributes are important because JavaScript's `FormData` uses them to identify and collect the form values.

For example:

```html
<input type="text" id="fullname" name="fullname">
```

- `id` identifies the element in the HTML and can connect it to a label.
- `name` identifies the field when form data is collected.

We will use the existing `name` values. Do not rename them for this practical.

---

## 2. Select the form

Create a file named `script.js`.

First, select the form:

```js
const contactForm = document.querySelector("form");
```

### Understand `querySelector()`

`document.querySelector()` finds the first element that matches the selector.

Here, `"form"` selects the form element from our HTML.

We store it in `contactForm` so we can work with it in the rest of our JavaScript.

---

## 3. Listen for the form submission

Add a submit event listener:

```js
contactForm.addEventListener("submit", function(event) {
    event.preventDefault();

    console.log("Form submitted");
});
```

### Understand `addEventListener()`

`addEventListener()` lets us run a function when a particular event happens.

In this example:

- `"submit"` is the event we want to listen for.
- The function runs when the user submits the form.
- `event` contains information about that event.

### What is `event.preventDefault()`?

Normally, when a form is submitted, the browser follows its default form-submission behaviour. Depending on the form setup, this can cause a page navigation or reload.

```js
event.preventDefault();
```

This prevents that default behaviour so we can handle the submission using JavaScript.

**Try it:** Fill in the form and click Submit Enquiry. Open the browser console. You should see `Form submitted`, and the page should not reload.

### Important: Browser's built-in validation

The existing HTML already uses attributes such as:

```html
required
type="email"
min="10"
max="100"
```

The browser checks these constraints before it dispatches the normal `submit` event. If a required field is missing or an email value is invalid, the browser shows its built-in validation message and the submit handler does not run.

We will use this built-in validation instead of creating a custom validation system.

---

## 4. Collect form values using `FormData`

Once the submit event is working, we can collect the form values.

Inside the submit event listener, add:

```js
const formData = new FormData(contactForm);
```

### What is `FormData`?

`FormData` is a browser feature that collects the values of form controls.

It uses the controls' `name` attributes to identify each value.

For example, because our HTML contains:

```html
<input type="text" name="fullname">
```

we can retrieve that value using:

```js
formData.get("fullname");
```

### Read individual values with `get()`

```js
const fullname = formData.get("fullname");
const email = formData.get("email");
const phone = formData.get("phone");
const age = formData.get("age");
const joiningDate = formData.get("joining-date");
const course = formData.get("course");
const batch = formData.get("batch");
const message = formData.get("message");
```

`get()` returns the value associated with the given field name.

For example:

```js
console.log(fullname);
console.log(email);
console.log(course);
```

You can inspect the values in the browser console.

### What about radio buttons?

Our Preferred Batch field has three radio buttons:

- Morning
- Afternoon
- Evening

All three use the same name: `batch`.

Radio buttons with the same name form one group. The user can select only one option from that group.

```js
const batch = formData.get("batch");
```

`get("batch")` returns the value of the selected radio button.

### What about checkboxes?

Our Preferred Learning Mode field has two checkboxes:

- Offline
- Online

A user can select neither, one, or both.

Both checkboxes use the same name: `learning-mode`.

To collect every selected value, use `getAll()`:

```js
const learningModes = formData.getAll("learning-mode");
```

For example:

- If Offline is selected, the result is `["offline"]`.
- If Online is selected, the result is `["online"]`.
- If both are selected, the result is `["offline", "online"]`.
- If neither is selected, the result is an empty array: `[]`.

### Difference between `get()` and `getAll()`

| Method | What it returns |
|---|---|
| `get("fieldName")` | The first value for that name |
| `getAll("fieldName")` | An array containing all values for that name |

Use `get()` for ordinary fields and the single-choice radio group. Use `getAll()` for the checkbox group because it can contain multiple selected values.

---

## 5. Understand optional fields

In our form, some fields are required and some are optional.

Required fields include Full Name, Email, Phone, Course and Preferred Batch. Age, Joining Date, Learning Mode and Message are optional in the existing HTML.

An optional field may be left empty. We can provide a readable fallback when preparing the confirmation:

```js
const age = formData.get("age") || "Not provided";
const joiningDate = formData.get("joining-date") || "Not provided";
const message = formData.get("message") || "No message";
```

For the checkbox group:

```js
const learningModes = formData.getAll("learning-mode");

const learningModeText = learningModes.length > 0
    ? learningModes.join(", ")
    : "Not selected";
```

### Understand the new JavaScript parts

- `||` means OR. Here, it provides the fallback text when the value is empty.
- `.length` tells us how many values are in the array.
- `? :` is the ternary operator. It chooses one value if the condition is true and another if it is false.
- `.join(", ")` combines array values into one string separated by commas.

For example, `["offline", "online"].join(", ")` becomes `"offline, online"`.

---

## 6. Display a submission confirmation

After collecting the values, we can show them using `alert()`:

```js
alert(
    "Enquiry Submitted!\n\n" +
    "Name: " + fullname + "\n" +
    "Email: " + email + "\n" +
    "Phone: " + phone + "\n" +
    "Age: " + age + "\n" +
    "Joining Date: " + joiningDate + "\n" +
    "Course: " + course + "\n" +
    "Preferred Batch: " + batch + "\n" +
    "Learning Mode: " + learningModeText + "\n" +
    "Message: " + message
);
```

### Understand `\n`

`\n` creates a new line inside a string.

For example:

```js
alert("Hello\nWelcome to Code Impact");
```

The alert displays:

```text
Hello
Welcome to Code Impact
```

This makes the submitted information easier to read.

**Note:** This alert is only a browser-side demonstration. It does not mean the enquiry has been delivered or stored.

---

## 7. Reset the form

After displaying the confirmation, we can clear the form:

```js
contactForm.reset();
```

`reset()` returns the form controls to their initial/default values.

For example:

- Text inputs become empty if they had no default value.
- Radio buttons and checkboxes return to their original checked state.
- The select dropdown returns to its initial selected option.

In our form, this clears the user's entered information and restores the initial selections.

---

## 8. Complete JavaScript implementation

Your `script.js` should contain the following code:

```js
const contactForm = document.querySelector("form");

contactForm.addEventListener("submit", function(event) {

    event.preventDefault();

    // Collect form data
    const formData = new FormData(contactForm);

    // Read individual values
    const fullname = formData.get("fullname");
    const email = formData.get("email");
    const phone = formData.get("phone");

    const age = formData.get("age") || "Not provided";
    const joiningDate = formData.get("joining-date") || "Not provided";

    const course = formData.get("course");
    const batch = formData.get("batch");

    const message = formData.get("message") || "No message";

    // Read all selected learning modes
    const learningModes = formData.getAll("learning-mode");

    const learningModeText = learningModes.length > 0
        ? learningModes.join(", ")
        : "Not selected";

    // Display confirmation
    alert(
        "Enquiry Submitted!\n\n" +
        "Name: " + fullname + "\n" +
        "Email: " + email + "\n" +
        "Phone: " + phone + "\n" +
        "Age: " + age + "\n" +
        "Joining Date: " + joiningDate + "\n" +
        "Course: " + course + "\n" +
        "Preferred Batch: " + batch + "\n" +
        "Learning Mode: " + learningModeText + "\n" +
        "Message: " + message
    );

    // Clear the form
    contactForm.reset();

});
```

---

## 9. Connect JavaScript to HTML

Add this script tag just before the closing `</body>` tag in `index.html`:

```html
<script src="script.js"></script>
</body>
```

This allows the browser to load and execute `script.js`.

No CSS changes are needed. We are using the existing form design and controls.

---

## 10. Test your form

Try different combinations instead of testing only one submission.

### Test 1 — Normal submission

- Enter a name, email and phone number.
- Select a course and batch.
- Select Offline as the learning mode.
- Submit the form.

Check that the confirmation displays the entered information.

### Test 2 — Both checkboxes

- Select both Offline and Online.
- Submit the form.

Check that both values appear in the confirmation.

### Test 3 — No learning mode

- Leave both learning mode checkboxes unchecked.
- Submit the form.

Check that the confirmation says `Not selected`.

### Test 4 — Optional fields

- Leave Age, Joining Date and Message empty.
- Complete all required fields.
- Submit the form.

Check that the confirmation uses the fallback text for the empty optional fields.

### Test 5 — Browser validation

- Leave Full Name empty and submit.
- Enter an invalid email and submit.
- Try an age outside the allowed range.

The browser should show its built-in validation message. The JavaScript submit handler should not process an invalid form.

### Test 6 — Form reset

After a valid submission, check that the fields return to their initial state.

---

## 11. Common mistakes

### Forgetting `event.preventDefault()`

Without it, the browser performs the form's default submission behaviour. The page may reload or navigate before you can see the result of your JavaScript.

### Using the `id` instead of the `name` with `FormData`

For example:

```js
formData.get("fullname");
```

This works because the input has `name="fullname"`.

`FormData` uses the `name` attribute, not the `id`.

### Using `get()` for multiple checkboxes

`get()` returns only the first value for a name. Use:

```js
formData.getAll("learning-mode");
```

to collect every checked learning-mode option.

### Forgetting that optional fields can be empty

Age, Joining Date and Message are not required in the supplied HTML. Provide fallback text if you want the confirmation to remain readable.

### Calling `reset()` before reading the values

If you reset the form before collecting its data, the entered values will be cleared. Collect the values first, display the confirmation, and then reset the form.

### Thinking the enquiry has been saved

An alert only displays information in the browser. No data is sent to a server or stored permanently in this practical.

---

## 12. JavaScript concepts used

| Concept | Purpose |
|---|---|
| `querySelector()` | Selects the form |
| `addEventListener()` | Listens for the submit event |
| Submit event | Runs code when the form is submitted |
| `preventDefault()` | Stops the browser's default submission behaviour |
| `FormData` | Collects form control values |
| `get()` | Reads one value for a field name |
| `getAll()` | Reads all values for a field name |
| `.value` | Reads a control's value directly (useful when selecting individual controls) |
| `.length` | Checks how many items are in an array |
| Ternary operator | Chooses between two values based on a condition |
| `.join()` | Combines array values into a string |
| `alert()` | Displays a browser alert |
| `reset()` | Restores the form to its initial state |

## Final understanding

The flow of this practical is:

**Select form → Listen for submit → Prevent default behaviour → Collect values → Process selections → Show confirmation → Reset form.**

The important distinction is that a form can collect and process values in the browser without sending them anywhere. Connecting it to a real enquiry system will require a backend in a later stage.
