# Technical Documentation

## Project Structure

- `index.html` contains the website content and sections.
- `css/styles.css` contains the design, themes, animations, and responsive layout.
- `js/script.js` contains form validation, the typing effect, Skills interactions, GitHub API integration, theme management, and contact card interactions.
- `assets/images/` contains project screenshots.
- `docs/` contains the technical documentation and AI usage report.
- `README.md` contains the project description, setup instructions, and usage guide.

## HTML

The website is a single HTML page with Home, About Me, Skills, Projects, and Contact sections.

Semantic elements such as `header`, `nav`, `main`, `section`, and `footer` organize the content.

The Skills section contains a central button and a list of six skills. The navigation includes a button for switching between light and dark themes.

The Projects section contains a Study Planner card linked to the deployed application. JavaScript creates the UniLink card using information from the GitHub API.

The Contact section includes an interactive flip card above the contact form. Its front displays “Your next hello is one flip away.” Its back contains LinkedIn, GitHub, and email links.

The contact form contains Name, Email, and Message fields. Each field has a label and an area for its error message.

The form uses `novalidate` so JavaScript can control how validation messages appear.

## CSS and Responsive Design

Flexbox is used for the navigation bar and introductory buttons. CSS Grid is used for the Home layout and project cards.

CSS variables store shared design values and theme colors.

The Skills labels are positioned around the central button. CSS transitions animate their movement when the circle opens or closes.

Media queries at `768px` and `480px` adjust layouts, text sizes, buttons, and spacing. On smaller screens, the Home section and project cards use one column, and navigation links can wrap.

The `dark-mode` class on the body applies dark theme styles.

The contact card uses perspective, `rotateY()`, and `backface-visibility` to create its flip effect. Its colors adapt to the selected theme. A reduced-motion media query removes its transition when requested by the user's device settings.

The Study Planner card uses an actual screenshot. The UniLink cover displays a U using CSS.

## JavaScript

### Contact Form Validation

JavaScript prevents the default form submission and checks the input values.

The name must contain at least two letters. Arabic and English letters, spaces, apostrophes, and hyphens are supported. Numbers are rejected.

The email must pass the browser's basic email format validation. The message must contain text rather than only spaces.

If all fields are empty, one general message appears. Otherwise, errors appear below the affected fields.

After an invalid submission, focus moves to the first invalid field. Editing a field with an error updates its feedback.

Valid input produces a thank-you message and clears the form.

The form is a demonstration only. It does not send messages to a server or store submitted information.

### Typing Effect

JavaScript uses `setTimeout` to display “Software Engineer” one letter at a time.

After a pause, the complete phrase is cleared, and the effect starts again.

### Skills Circle

JavaScript adds or removes the `is-open` class to show or hide the skills.

The circle supports mouse hover, clicking, tapping, and keyboard controls. Enter or Space activates the focused button. Escape closes the circle.

The circle also closes when the mouse or keyboard focus leaves it, or when the user selects an area outside it.

The script updates `aria-expanded` and `aria-hidden` to match its state.

### GitHub API Integration

The `loadUniLink()` function uses `fetch` with `async` and `await` to request UniLink repository information from the GitHub API.

The response provides the project name, description, and repository link. JavaScript creates the card using DOM methods and `textContent`.

The interface displays loading and error messages. A retry button allows another request after a failure.

An `AbortController` stops the request after 15 seconds. Retrying replaces the previous UniLink card while keeping Study Planner visible.

### Theme State Management

JavaScript tracks the selected theme and adds or removes the body's `dark-mode` class.

The button label shows the next action: “Light mode” when the dark theme is active, and “Dark mode” when the light theme is active.

The selection is saved in `localStorage` using the key `amal-portfolio-theme` and restored when the page loads.

Storage access uses error handling so the theme button can still work if saving the preference is unavailable.

### Contact Flip Card

Selecting the front button adds the `is-flipped` class and reveals the contact links.

The “Back to message” button or Escape while inside the card returns to the front.

JavaScript updates `aria-expanded`, `aria-hidden`, and `inert` so the inactive face cannot receive keyboard focus.

Opening the card moves focus to the first contact link. Closing it returns focus to the front button.

LinkedIn and GitHub open in new tabs. The email link uses `mailto:` to open the visitor's configured email application.

## Deployment

The portfolio is deployed on Vercel and connected to the Assignment 4 GitHub repository's `main` branch.

The website uses HTML, CSS, and vanilla JavaScript without package installation or a build step.

Live website: https://amal-almahmud-portfolio.vercel.app/

## Testing

Previous development checks covered contact form validation, navigation, project images, and the responsive Home layout. Five contact form tests passed during Assignment 3.

For Assignment 4, AI-assisted checks were performed on the deployed website in desktop Chrome.

These checks confirmed that:

- The public website opened without requiring sign-in.
- UniLink information loaded from the GitHub API.
- The Study Planner screenshot loaded.
- The contact card opened and closed.
- The return button and Escape restored focus to the front button.
- The contact links contained the intended addresses.
- The theme button updated the appearance and its label.
- The selected dark theme remained active after reloading.
- The responsive layout was also tested at different screen sizes.

