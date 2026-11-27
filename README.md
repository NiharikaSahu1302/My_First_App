#  Authentication UI

A standalone, responsive HTML UI for displaying **Authentication Failed** and **Authentication Successful** states for .

## Features

- Dark navy background with subtle grid styling.
- -inspired branding section.
- Glass-inspired card styling with gradient borders.
- Clear authentication failure and success states.
- Error guidance/info message.
- Success progress bar and authentication step indicators.
- Responsive layout for smaller screens.
- Preview controls to switch between failure and success states.
- No external libraries or dependencies.

## Files

Place the HTML file and this README in the same project folder:

- `_auth_ui.html` — UI implementation.
- `README.md` — documentation.

## Preview

1. Open `_auth_ui.html` in a web browser (e.g., Chrome).
2. The failure state is displayed by default.
3. Use **Preview Failure** or **Preview Success** at the bottom of the page to switch states.

## Configuration

### User ID in the failure message

In `_auth_ui.html`, update the placeholder user ID in the failure message:

```html
<strong>EMP1111</strong>
```

### Return to Login button

The current JavaScript redirects to `/login`:

```javascript
function returnToLogin() {
    window.location.href = "/login";
}
```

Change `/login` to the login URL or Angular route used by your application.

## Angular Integration Notes

This is a standalone HTML demonstration. When integrating it into Angular:

- Move the markup into the relevant component HTML file.
- Move the styles into the component SCSS/CSS file (or adapt them to your project styles).
- Replace the preview buttons and switching functions with the application's state logic.
- Connect the failure message and user ID to actual authentication response data.
- Configure the Return to Login button to use your application's router, if appropriate.
- Use the successful-authentication view only while the application is preparing the redirect.

## Important

The included preview controls are for demonstration only. The UI does not perform authentication, provision users, create sessions, or validate tokens. Those behaviors must be implemented and connected to the application's authentication flow.

## License

Use and modify this UI within your project as needed.
