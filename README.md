# 202352750-amalalmahmud-assignment4

## Project Description

This project is a personal portfolio website for Amal Almahmud, a KFUPM student developing her programming and web development skills.

Assignment 4 builds on Assignment 3 by adding an interactive contact card, direct contact links, styling improvements, and a public deployment on Vercel.

The website includes Home, About Me, Skills, Projects, and Contact sections. It uses HTML, CSS, and vanilla JavaScript without a framework or build step.

## Live Website

[Open the portfolio](https://amal-almahmud-portfolio.vercel.app/)

## Phase 4 Updates

| Feature | Implementation |
| --- | --- |
| Interactive Contact Card | A card flips between a welcoming message and contact links. |
| Direct Contact Links | LinkedIn, GitHub, and email are available on the back of the card. |
| Keyboard Interaction | The card supports native button interaction, a return button, and Escape to close it. |
| Styling Improvements | Contact styling was refined, and CSS was reviewed for repeated rules. |
| Public Deployment | The portfolio is deployed on Vercel and connected to the Assignment 4 GitHub repository. |

### Interactive Contact Card

The front of the card displays:

> Your next hello is one flip away.

Selecting **Tap to connect** flips the card and reveals LinkedIn, GitHub, and Email links.

The **Back to message** button returns to the front. Escape also closes the card while keyboard focus is inside it.

Opening the card moves focus to the first contact link. Closing it returns focus to the front button.

### Existing Features

The portfolio retains features developed in earlier assignments:

- UniLink repository information loaded through the GitHub API.
- Loading messages, request error handling, timeout handling, and a retry button.
- Light and dark themes with the preference saved in localStorage.
- An interactive Skills circle.
- A repeating “Software Engineer” typing effect.
- Contact form validation with field-specific feedback.

## Projects

### Study Planner

A web application for organizing courses, tracking deadlines, and monitoring academic progress.

The card uses a screenshot of the website and opens the deployed application.

[Open Study Planner](https://studyplanner-beryl.vercel.app)

### UniLink

A KFUPM student platform for discovering opportunities and building teams.

The portfolio card retrieves repository information from GitHub, displays a frontend prototype label, and opens the repository.

[View UniLink on GitHub](https://github.com/amal-almahmud/UniLink)

## Project Structure

| File or Folder | Purpose |
| --- | --- |
| `index.html` | Website sections, navigation, project container, contact card, and contact form. |
| `css/styles.css` | Layouts, colors, themes, animations, responsive styles, and contact card appearance. |
| `js/script.js` | Form validation, typing effect, Skills interaction, API requests, theme state, and contact card behavior. |
| `assets/images/` | Project screenshots and image assets. |
| `docs/technical-documentation.md` | Technical implementation and testing details. |
| `docs/ai-usage-report.md` | AI usage, modifications, learning outcomes, usage log, and declaration. |
| `README.md` | Project overview, setup instructions, and usage guide. |

## Setup Instructions

### 1. Get the Project

Clone the repository:

```bash
git clone https://github.com/amal-almahmud/202352750-amalalmahmud-assignment4.git
cd 202352750-amalalmahmud-assignment4
```

Alternatively, select **Code → Download ZIP** on GitHub and extract the files.

### 2. Run Locally

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if needed.
3. Right-click `index.html` and select **Open with Live Server**.
4. Open the local address provided by Live Server.

No npm installation or build command is required.

An internet connection is needed to retrieve UniLink information from GitHub.

## How to Use

1. Use the navigation links to move between sections.
2. Select **Dark mode** or **Light mode** to change the theme.
3. Hover over or select **Skills** to reveal the skill labels.
4. With focus on the Skills button, use Enter or Space to toggle it. Escape closes it.
5. Select a project card to open its destination.
6. In Contact, select **Tap to connect** to reveal the contact links.
7. Select LinkedIn or GitHub to open the profile in a new tab.
8. Select **Email** to open your email application with Amal's address as the recipient.
9. Select **Back to message**, or press Escape inside the card, to return to its front.
10. Complete the contact form and follow any validation messages.

## Contact Form Validation

| Field | Validation Rules |
| --- | --- |
| Name | Required. Must contain at least two letters. Supports Unicode letters, spaces, apostrophes, and hyphens. Numbers are not accepted. |
| Email | Required. Must pass the browser's basic email format validation. |
| Message | Required. Must contain text rather than only whitespace. |

An empty submission produces a general completion message.

Other invalid submissions display errors below the affected fields and move focus to the first invalid field.

Valid input produces a personalized thank-you message and resets the form.

The form demonstrates client-side validation and does not send email or submit information to a backend. Use the Email link in the contact card for direct contact.

## Performance Considerations

- JavaScript loads with `defer`.
- The Study Planner screenshot uses lazy loading.
- The UniLink cover is created with CSS.
- System fonts avoid external font downloads.
- The website uses vanilla JavaScript without a framework bundle.

## Testing

AI-assisted browser checks were performed on the deployed website using desktop Chrome.

| Check | Observed Result |
| --- | --- |
| Open the production URL. | The portfolio opens without a sign-in prompt. |
| Open the contact card. | The back appears with the three contact links. |
| Select Back to message. | The front returns and receives keyboard focus. |
| Press Escape inside the open card. | The card closes and focus returns to the front button. |
| Switch between light and dark themes. | The theme and button text update. |
| Refresh after selecting dark mode. | The saved theme is restored. |
| Load the Projects section. | UniLink repository information appears. |
| Inspect the Study Planner image. | The screenshot loads successfully. |

The inherited contact form previously passed five manual tests: empty fields, a one-letter name, an invalid email, a missing message, and valid input.

Further checks remain for the complete mobile layout, another browser, and API failure and retry behavior.

## AI Usage Summary

ChatGPT supported Assignment 4 planning, HTML/CSS/JavaScript generation, CSS review, debugging, testing guidance, Git and Vercel guidance, documentation, and live-site checks.

The project also builds on earlier AI-assisted work, including Kilo Code contributions to the original portfolio foundation.

See the [AI Usage Report](docs/ai-usage-report.md) for the detailed usage log, modifications, learning outcomes, and declaration.

## Documentation

- [Technical Documentation](docs/technical-documentation.md)
- [AI Usage Report](docs/ai-usage-report.md)