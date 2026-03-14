# Health Consultation Form

A multi-step lead capture form for booking health consultations with Dietitian Sheena.

## Features

- **Multi-step Form**: Two-step form with smooth transitions and progress indicator
- **International Phone Input**: Supports phone validation for multiple countries using intl-tel-input
- **UTM Tracking**: Comprehensive first-touch and last-touch UTM parameter tracking
- **Device Detection**: Captures device type, OS, browser, and screen information
- **Returning User Support**: Pre-fills form data for returning visitors
- **Inactivity Detection**: Sends incomplete lead data after 3 minutes of inactivity
- **Social Proof Widget**: Displays recent booking notifications to increase conversions
- **Responsive Design**: Mobile-first design that works on all devices
- **Accessibility**: ARIA labels, keyboard navigation, and reduced motion support

## Tech Stack

- HTML5
- CSS3 (with animations and transitions)
- Vanilla JavaScript (ES6+)
- [intl-tel-input](https://intl-tel-input.com/) for phone input
- [Poppins](https://fonts.google.com/specimen/Poppins) font from Google Fonts

## Setup

1. Clone the repository
2. Open `index.html` in a web browser
3. Configure webhook URLs in the JavaScript configuration section

## Configuration

Update the following configuration in the JavaScript:

```javascript
const CONFIG = {
  webhookURL: 'YOUR_WEBHOOK_URL',
  incompleteWebhookURL: 'YOUR_INCOMPLETE_WEBHOOK_URL',
  redirectURLs: {
    yes: 'YOUR_SUCCESS_REDIRECT_URL',
    no: 'YOUR_MQL_REDIRECT_URL'
  }
};
```

## Form Fields

### Step 1 - Personal Information
- Full Name
- Email Address
- Phone Number (with country code)

### Step 2 - Health Details
- Fitness Goal / Health Concern
- Age Group
- Profile Type
- Investment Willingness
- Appointment Date & Time

## License

MIT License
