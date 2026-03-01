# Language Learning Flashcards

A web-based flashcard application designed to help users learn vocabulary effectively through interactive flashcards.

## Features

- **Random Word Generation**: Fetches random English words from an external API
- **Dictionary Definitions**: Retrieves accurate definitions using the Dictionary API
- **Navigation**: Navigate between previous and next flashcards
- **Mark for Revision**: Mark difficult words for later review
- **Review Mode**: Dedicated mode to practice marked words
- **Offline Detection**: Alerts users when offline functionality is limited
- **Smooth Animations**: Clean transitions between flashcards
- **Responsive Design**: Works on desktop and mobile devices

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with animations
- **JavaScript (ES6+)**: Core functionality and API interactions
- **External APIs**:
  - Random Word API: `https://random-word-api.herokuapp.com/word?number=1`
  - Dictionary API: `https://api.dictionaryapi.dev/api/v2/entries/en/`

## How It Works

1. **Word Fetching**: The app fetches a random word and retrieves its definition
2. **Display**: Shows the word and definition on an interactive flashcard
3. **Navigation**: Users can move between previously viewed words
4. **Marking System**: Users can mark words they want to review later
5. **Review Mode**: Dedicated functionality to cycle through marked words

## File Structure

```
Lang-Learning-Flashcards/
├── index.html          # Main HTML structure
├── script.js           # Core JavaScript functionality
├── style.css           # Styling and animations
└── README.md           # This documentation file
```

## Getting Started

1. Clone or download this repository
2. Open `index.html` in a web browser
3. Start learning vocabulary immediately!

## Usage

- **Next Button**: Load a new random word or move to the next word in history
- **Previous Button**: Navigate to previously viewed words
- **Mark for Revision**: Mark the current word for later practice
- **Review Marked**: Cycle through words marked for revision

## API Dependencies

This application requires an active internet connection to:
- Fetch random words from the Random Word API
- Retrieve definitions from the Dictionary API

## Browser Compatibility

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge

## Future Enhancements

- Add multiple language support
- Implement spaced repetition algorithm
- Add audio pronunciation
- Create user accounts for progress tracking
- Add custom word lists
- Implement difficulty levels

## License

© 2025 - Happy Learning!

---

*Built with ❤️ for language learners everywhere*
