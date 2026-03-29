# D277 Skill: Form + JavaScript Email Validation

> Complete contact form and email verification code for rubric sections D and D1.

---

## contact.html — Form Section

Place this inside the `<section class="content">` of contact.html:

```html
<section class="content">
    <h2>Contact Us</h2>
    <p>Have questions about [STATE_NAME]? We'd love to hear from you. 
    Fill out the form below and we'll get back to you as soon as possible.</p>

    <!-- RUBRIC D: Form with required fields + placeholders -->
    <form class="contact-form" id="contact-form" action="#" method="post">

        <!-- RUBRIC D: First name field with placeholder -->
        <div class="form-group">
            <label for="first-name">First Name</label>
            <input type="text" id="first-name" name="first-name" 
                   placeholder="Enter your first name">
        </div>

        <!-- RUBRIC D: Last name field with placeholder -->
        <div class="form-group">
            <label for="last-name">Last Name</label>
            <input type="text" id="last-name" name="last-name" 
                   placeholder="Enter your last name">
        </div>

        <!-- RUBRIC D: Email field with placeholder -->
        <div class="form-group">
            <label for="email">Email Address</label>
            <input type="email" id="email" name="email" 
                   placeholder="Enter your email address">
        </div>

        <!-- RUBRIC D: Confirm email field with placeholder -->
        <div class="form-group">
            <label for="confirm-email">Confirm Email Address</label>
            <input type="email" id="confirm-email" name="confirm-email" 
                   placeholder="Re-enter your email address">
            <!-- Feedback message inserted by JavaScript -->
            <div id="email-feedback" class="email-feedback"></div>
        </div>

        <!-- RUBRIC D: Text box (textarea) for questions with placeholder -->
        <div class="form-group">
            <label for="question">Your Question</label>
            <textarea id="question" name="question" 
                      placeholder="Type your question here..."></textarea>
        </div>

        <!-- Submit button (does not need to be functional per rubric note) -->
        <button type="submit">Submit</button>

    </form>
</section>

<aside class="sidebar">
    <h3>Other Ways to Reach Us</h3>
    <p>You can also find information about [STATE_NAME] through these resources:</p>
    <ul>
        <li><a href="[STATE_TOURISM_URL]" target="_blank">[STATE_NAME] Tourism Board</a></li>
        <li><a href="[STATE_GOV_URL]" target="_blank">[STATE_NAME] Official Website</a></li>
    </ul>
</aside>
```

---

## script.js — Email Match Verification

This is the complete external JavaScript file. It satisfies rubric D1.

```javascript
/* ============================================================
   D277 — Email Verification Script
   Rubric Section D1: JavaScript email match verification
   ============================================================ */

// Wait for the page to fully load
document.addEventListener('DOMContentLoaded', function() {

    var emailField = document.getElementById('email');
    var confirmEmailField = document.getElementById('confirm-email');
    var feedbackDiv = document.getElementById('email-feedback');

    // Only run if the form elements exist (contact page only)
    if (emailField && confirmEmailField && feedbackDiv) {

        // RUBRIC D1: Verify email fields match when user enters second email
        confirmEmailField.addEventListener('input', function() {
            checkEmailMatch();
        });

        // Also check when the first email field changes
        emailField.addEventListener('input', function() {
            // Only re-check if user has already started typing in confirm field
            if (confirmEmailField.value.length > 0) {
                checkEmailMatch();
            }
        });
    }

    /**
     * Compares the two email fields and provides visual feedback.
     */
    function checkEmailMatch() {
        var email = emailField.value;
        var confirmEmail = confirmEmailField.value;

        if (confirmEmail.length === 0) {
            // Clear feedback if confirm field is empty
            feedbackDiv.textContent = '';
            feedbackDiv.className = 'email-feedback';
            confirmEmailField.classList.remove('email-match', 'email-no-match');
            return;
        }

        if (email === confirmEmail) {
            // Emails match
            feedbackDiv.textContent = 'Email addresses match.';
            feedbackDiv.className = 'email-feedback match';
            confirmEmailField.classList.add('email-match');
            confirmEmailField.classList.remove('email-no-match');
        } else {
            // Emails do not match
            feedbackDiv.textContent = 'Email addresses do not match. Please try again.';
            feedbackDiv.className = 'email-feedback no-match';
            confirmEmailField.classList.add('email-no-match');
            confirmEmailField.classList.remove('email-match');
        }
    }

});
```

---

## Why This Implementation Is Rubric-Safe

| Rubric item | How it's met |
|---|---|
| D — First name field with placeholder | `<input>` with `placeholder="Enter your first name"` |
| D — Last name field with placeholder | `<input>` with `placeholder="Enter your last name"` |
| D — Email field with placeholder | `<input type="email">` with `placeholder="Enter your email address"` |
| D — Confirm email field with placeholder | `<input type="email">` with `placeholder="Re-enter your email address"` |
| D — Text box with placeholder | `<textarea>` with `placeholder="Type your question here..."` |
| D1 — JS verifies emails match | `checkEmailMatch()` runs on input event, compares values, provides visual feedback |

---

## Notes

- The form `action="#"` and `method="post"` are present but non-functional. The rubric explicitly says "The form does not need to include a functional Submit button."
- JavaScript uses `var` instead of `let`/`const` for maximum browser compatibility (plain editors, no transpilation).
- The script is in an external `.js` file, not inline. This is cleaner and matches best practice, though the rubric only explicitly requires external CSS.
- Visual feedback uses CSS classes (`.email-match`, `.email-no-match`) defined in `style.css` for border color changes plus a text message.
