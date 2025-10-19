# Little Lemon Restaurant Booking App

A complete React-based web application for the Little Lemon restaurant, featuring table booking functionality with form validation, accessibility features, unit tests, and responsive design.

## Features

- **Home Page**: Hero section, about section, and specials menu
- **Booking System**: Functional booking form with validation
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox
- **Accessibility**: ARIA labels, semantic HTML, keyboard navigation
- **Unit Tests**: Comprehensive test coverage for form validation and components
- **Form Validation**: Client-side validation with meaningful error messages
- **Navigation**: React Router for seamless page transitions

## Technologies Used

- React 18
- React Router DOM
- Jest & React Testing Library
- CSS3 with responsive design
- HTML5 semantic elements

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/2400033247Navya/little-lemon-booking-app.git
   cd little-lemon-booking-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Running Tests

```bash
npm test
```

### Building for Production

```bash
npm run build
```

## Project Structure

```
src/
├── components/
│   ├── Header.js & Header.css
│   ├── Footer.js & Footer.css
│   ├── BookingForm.js & BookingForm.css
│   └── BookingForm.test.js
├── pages/
│   ├── Home.js & Home.css
│   └── Booking.js & Booking.css
├── utils/
│   └── validation.js
├── App.js & App.css
├── index.js & index.css
└── setupTests.js
```

## Form Validation

The booking form includes validation for:
- Required fields (date, time, guests, occasion)
- Date must not be in the past
- Number of guests between 1-10
- Proper form submission handling

## Accessibility Features

- Semantic HTML elements
- ARIA labels and roles
- Keyboard navigation support
- Screen reader friendly
- High contrast colors

## Responsive Design

- Mobile-first approach
- Breakpoints for tablet and desktop
- Flexible layouts using CSS Grid and Flexbox

## Contributing

This project was created as part of a Meta Front-End Developer Capstone course. For peer review purposes, the repository is set up with proper Git history and documentation.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
