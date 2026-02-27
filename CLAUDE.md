# Class Manager — Registration Form Improvements

## Project Overview
Improve the existing registration form at `https://my.classmanager.com/register` by pre-filling key fields, updating the layout, and improving validation behaviour. Implemented as `register.html` using `tokens.css` for styling.

## Goals
- Pre-fill Industry and Student Count fields with the most common selections
- Swap layout so form is on the right and branding/testimonial is on the left
- Improve validation UX
- Match Figma Make design output

## Layout
- **Left panel** — background image (`signup-bg.png`), Class Manager logo, title, and testimonial card below the title
- **Right panel** — heading + registration form fields
- Two-column layout holds at all screen sizes
- Page background: `--cm-brand-purple-300` (#e4d8fe)
- Container: white, 4px border radius, max-width 1024px, border `--grey-grey-300`

## Form Fields
1. Company name — text input (required)
2. Email address — text input (required)
3. Password — text input, min 10 characters (required)
4. First name + Last name — side by side (required)
5. Phone number — UK flag + +44 prefix (not required)
6. Country — dropdown (default: United Kingdom, not required)
7. Industry — dropdown (required, pre-fill default: **Dance**)
8. How many students do you have? — dropdown (required, pre-fill default: **1 to 50**)

### Industry Options
- Dance *(default)*
- Cheer
- Performing Arts
- Gymnastics
- Martial Arts
- Swimming
- Tennis
- Trampolining

### Student Count Options
- 1 to 50 *(default)*
- 51 to 100
- 101 to 250
- 251 to 500
- More than 500

## Heading
- Right panel heading: "Not a company? Contact your activity provider!" — displayed as an `<h2>`, centred, 18px semibold

## Validation Behaviour
- **Email** — validate on blur; show error immediately if format is invalid
- **Password** — validate on blur; show error immediately if under 10 characters
- **Phone** — validate on blur; show error immediately if invalid
- **All other required fields** — validate on submit only; show all errors at once
- Error state: red-600 border + red-100 background on the field, red-600 error message with alert-circle icon

## Design & Styling
- `tokens.css` — design tokens (spacing, colours, border radius, typography)
- `class-manager-logo.svg` — white wordmark logo
- `signup-bg.png` — left panel background image
- `alert-circle.svg` — error icon (red-600)
- Font: Open Sans (400, 600)
- Input height: 40px, border radius: 4px (`--border-radius-rounded`)
- Focus border: `--grey-grey-900`
- Register button: `--cm-brand-purple-900` background, 4px border radius

## Unchanged Elements
- Terms & conditions text and link
- "Already have an account? Log in" link
