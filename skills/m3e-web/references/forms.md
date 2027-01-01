# M3E Forms

Use a native `<form>` inside the `m3e-theme` boundary. In `@m3e/web@2.18.0`, integrated fields supply their own labels, supporting text, validation, form association, and expressive appearance support; M3E also provides `masked field` and `secret` (with field/blur concealment). Verify exact element names and attribute values in the installed version's docs/CEM. Give each field a visible `label` and each submitted value a `name`. [M3E text field](https://matraic.github.io/m3e/components/text-field.html)

| Value | Import and element | Field options |
|---|---|---|
| Single-line text, email, URL, phone, or password | `@m3e/web/text-field` → `m3e-text-field` | Set the matching `type` and `autocomplete` token. [Text field](https://matraic.github.io/m3e/components/text-field.html) |
| Multiline text | `@m3e/web/textarea` → `m3e-textarea` | Use `rows` or limit `autosize` with `min-rows` and `max-rows`. [Textarea](https://matraic.github.io/m3e/components/textarea.html) |
| Numeric quantity | `@m3e/web/number-field` → `m3e-number-field` | Set `min`, `max`, and `step` to match the allowed quantity. [Number field](https://matraic.github.io/m3e/components/number-field.html) |
| Date and time | `@m3e/web/date-field` → `m3e-date-field` | Set `type` to `date`, `time`, or `datetime`. Verify the serialized value against the backend's date and timezone requirements. [Date field](https://matraic.github.io/m3e/components/date-field.html) |
| Fixed options | `@m3e/web/dropdown` → `m3e-dropdown` | Give each `m3e-option` a stable `value`. Use `multi` for multiple selections. [Dropdown](https://matraic.github.io/m3e/components/dropdown.html) |
| Searchable options | `@m3e/web/combobox` → `m3e-combobox` | Set `require-selection` when users must pick a listed option. [Combobox](https://matraic.github.io/m3e/components/combobox.html) |

Use `hint-text` for guidance and `error-text` to tell users how to correct invalid values. Put constraints such as `required` on the field. For an application validation error, set `error-text` and `error`, then clear the error state once it no longer applies. Choose a consistent `outlined` or `filled` variant and use `hide-subscript="never"` if the form needs to reserve space for supporting text. Let M3E draw borders and interaction states. Keep custom CSS scoped to layout. [Field validation and variants](https://matraic.github.io/m3e/components/text-field.html)

## Validate, submit, and reset

This example uses a bundler that resolves npm module imports. Handle the native `submit` event and read values with `FormData`. Use `form.requestSubmit()` for programmatic submission with constraint validation. For multi-select fields, verify the serialized entries and use `new FormData(form).getAll(name)` for repeated keys. [M3E form example](https://matraic.github.io/m3e/components/text-field.html)

```html
<m3e-theme>
  <form id="report-form">
    <m3e-text-field name="email" label="Email" type="email" autocomplete="email"
      required hint-text="We will send the report to this address."
      error-text="Enter a valid email address."></m3e-text-field>
    <m3e-dropdown name="frequency" label="Delivery frequency" required
      error-text="Choose a delivery frequency.">
      <m3e-option value="weekly">Weekly</m3e-option>
      <m3e-option value="monthly">Monthly</m3e-option>
    </m3e-dropdown>
    <div>
      <m3e-button type="submit" variant="filled">Apply preferences</m3e-button>
      <m3e-button type="reset" variant="text">Reset</m3e-button>
    </div>
    <output></output>
  </form>
</m3e-theme>

<script type="module">
  import "@m3e/web/theme";
  import "@m3e/web/text-field";
  import "@m3e/web/dropdown";
  import "@m3e/web/option";
  import "@m3e/web/button";

  const form = document.querySelector("#report-form");
  const output = form.querySelector("output");
  form.addEventListener("submit", (event) => {
    event.preventDefault();
    const { email, frequency } = Object.fromEntries(new FormData(form));
    output.textContent = `Report delivery: ${frequency} to ${email}`;
  });
  form.addEventListener("reset", () => {
    output.textContent = "";
  });
</script>
```

Check that missing values and malformed email block submission, valid values produce the named entries, and reset restores initial values. Test keyboard navigation and submission. In React, use the matching `@m3e/react` component bindings and keep submission on the enclosing native form. When fields are controlled by React, reset application state along with the fields.

## Compose an existing native field

Use `m3e-form-field` when an existing native control needs M3E field presentation. The native control owns its `name` and constraints. Associate `<label slot="label">` with the control's `id` and use the `hint` and `error` slots. [M3E form field](https://matraic.github.io/m3e/components/form-field.html)

```html
<m3e-form-field>
  <label slot="label" for="contact-email">Contact email</label>
  <input id="contact-email" name="email" type="email" autocomplete="email" required />
  <span slot="hint">Use an address you check regularly.</span>
  <span slot="error">Enter a valid email address.</span>
</m3e-form-field>
```

Import `@m3e/web/form-field` for this pattern. To observe browser autofill on a native input or textarea, import `@m3e/web/autofill` and link `m3e-autofill` to the control using `for`. [M3E autofill](https://matraic.github.io/m3e/components/autofill.html)
