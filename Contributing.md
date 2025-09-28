# 🤝 Contributing to ClutterCatcher

> **Thank you for your interest in making ClutterCatcher better! Every contribution helps make home organization easier for everyone.**

We love your input! We want to make contributing to ClutterCatcher as easy and transparent as possible, whether it's:

- 🐛 Reporting a bug
- 💬 Discussing the current state of the code
- 🚀 Submitting a fix
- 💡 Proposing new features
- 📝 Improving documentation
- 🎨 Enhancing the user interface

## 📋 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [How Can I Contribute?](#-how-can-i-contribute)
- [Development Setup](#-development-setup)
- [Pull Request Process](#-pull-request-process)
- [Coding Standards](#-coding-standards)
- [Testing Guidelines](#-testing-guidelines)
- [Documentation Guidelines](#-documentation-guidelines)
- [Issue Guidelines](#-issue-guidelines)

## 🌈 Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [ClutterCatcher@icloud.com](mailto:ClutterCatcher@icloud.com).

## 🚀 How Can I Contribute?

### 🐛 Bug Reports

Found a bug? Help us squash it! Before creating bug reports, please check existing issues as you might find that you don't need to create one.

**Great bug reports include:**

- **Clear, descriptive title** - What's broken in 10 words or less
- **Detailed description** - What you expected vs. what actually happened
- **Reproduction steps** - Step-by-step instructions to reproduce the issue
- **Environment details** - OS, browser, Node.js version, etc.
- **Screenshots/videos** - A picture is worth 1000 words
- **Sample data** - If relevant, include sample QR codes or database entries

**Use our bug report template** → [Report a Bug](../../issues/new?template=bug_report.md)

### 💡 Feature Requests

Have an idea that would make ClutterCatcher even better? We'd love to hear it!

**Great feature requests include:**

- **Clear problem statement** - What problem does this solve?
- **Proposed solution** - How do you envision this working?
- **User stories** - "As a user, I want to..."
- **Use cases** - Real-world scenarios where this helps
- **Mockups/wireframes** - Visual representations (if applicable)
- **Alternative solutions** - Other ways to solve the same problem

**Use our feature request template** → [Request a Feature](../../issues/new?template=feature_request.md)

### 📝 Documentation Improvements

- Fix typos or grammatical errors
- Improve clarity of existing documentation
- Add missing documentation
- Create tutorials or how-to guides
- Translate documentation to other languages

### 🎨 User Experience Improvements

- UI/UX design improvements
- Accessibility enhancements
- Mobile responsiveness fixes
- User workflow optimizations
- Visual design updates

### 🔧 Code Contributions

From small typo fixes to major feature additions, all code contributions are welcome!

## 💻 Development Setup

### Prerequisites

- **Node.js** v16+ (v18+ recommended)
- **npm** v8+ (comes with Node.js)
- **Git** for version control
- **SQLite3** (included with Node.js sqlite3 package)

### Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:

```bash
git clone https://github.com/YOUR-USERNAME/ClutterCatcher.git
cd ClutterCatcher
```

3. **Set up the upstream remote**:

```bash
git remote add upstream https://github.com/ClutterCatcher/ClutterCatcher.git
```

4. **Install dependencies**:

```bash
npm install
```

5. **Create a development branch**:

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b bugfix/issue-number-description
```

6. **Start the development server**:

```bash
npm run dev
```

### Development Environment

ClutterCatcher runs in multiple modes:

```bash
# Web development with hot reload
npm run dev

# Desktop app development
npm run electron-dev

# Production build testing
npm run build && npm start

# Run tests
npm test

# Lint code
npm run lint

# Format code
npm run format
```

### Project Structure

```
ClutterCatcher/
├── public/              # Static frontend files
│   ├── index.html      # Main application
│   ├── styles.css      # Application styles
│   └── script.js       # Frontend JavaScript
├── certificates/       # HTTPS certificates
├── tests/              # Test files
├── handoffs/           # Project documentation
├── server.js           # Main server file
├── package.json        # Dependencies and scripts
├── database.db         # SQLite database (created at runtime)
└── README.md           # Project documentation
```

## 📤 Pull Request Process

### Before You Submit

1. **Check existing PRs** - Make sure someone isn't already working on this
2. **Test your changes** - Run the full test suite
3. **Update documentation** - If you change functionality, update docs
4. **Follow coding standards** - Consistent code is happy code
5. **Keep it focused** - One feature/fix per PR

### Submitting Your PR

1. **Push your branch** to your fork:

```bash
git push origin feature/your-feature-name
```

2. **Create a Pull Request** from your fork to the main repository
3. **Fill out the PR template** completely
4. **Link any related issues** using keywords like "Fixes #123"
5. **Wait for review** - Maintainers will review and provide feedback

### PR Requirements

- ✅ All tests pass
- ✅ Code follows style guidelines
- ✅ Documentation is updated
- ✅ No merge conflicts
- ✅ PR template is filled out
- ✅ Related issues are linked

### After Submission

- **Respond to feedback** promptly and respectfully
- **Make requested changes** in new commits (don't force push)
- **Keep the PR updated** with any upstream changes
- **Be patient** - Reviews take time, especially for large changes

## 📏 Coding Standards

### JavaScript Style

We use **ESLint** and **Prettier** for consistent code formatting:

```bash
# Check code style
npm run lint

# Auto-fix style issues
npm run lint:fix

# Format code
npm run format
```

### Code Style Guidelines

```javascript
// ✅ Good: Use const/let, not var
const itemName = 'Storage Box';
let itemCount = 0;

// ✅ Good: Descriptive variable names
const generateQRCode = (itemId) => {
    // Implementation
};

// ✅ Good: JSDoc comments for functions
/**
 * Creates a new item in the database
 * @param {Object} itemData - The item data
 * @param {string} itemData.name - Item name
 * @param {string} itemData.category - Item category
 * @returns {Promise<Object>} The created item
 */
async function createItem(itemData) {
    // Implementation
}

// ✅ Good: Error handling
try {
    const result = await database.query(sql, params);
    return result;
} catch (error) {
    logger.error('Database query failed:', error);
    throw new Error('Failed to create item');
}
```

### CSS Style Guidelines

```css
/* ✅ Good: BEM methodology for CSS classes */
.item-card {
    display: flex;
    flex-direction: column;
}

.item-card__title {
    font-size: 1.2rem;
    font-weight: 600;
}

.item-card__title--highlighted {
    color: var(--primary-color);
}

/* ✅ Good: CSS custom properties for consistency */
:root {
    --primary-color: #4A90E2;
    --secondary-color: #7B68EE;
    --success-color: #28a745;
    --error-color: #dc3545;
}
```

### Database Guidelines

```javascript
// ✅ Good: Use parameterized queries
const query = 'SELECT * FROM items WHERE category = ? AND name LIKE ?';
const params = [category, `%${searchTerm}%`];

// ✅ Good: Handle database errors gracefully
db.all(query, params, (err, rows) => {
    if (err) {
        console.error('Database error:', err);
        return res.status(500).json({ error: 'Database query failed' });
    }
    res.json(rows);
});
```

## 🧪 Testing Guidelines

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run tests in watch mode
npm run test:watch

# Run specific test file
npm test -- tests/api.test.js
```

### Writing Tests

We use **Jest** for testing. All new features should include tests:

```javascript
// tests/api.test.js
describe('Items API', () => {
    test('should create a new item', async () => {
        const itemData = {
            name: 'Test Item',
            category: 'Household',
            description: 'A test item'
        };
        
        const response = await request(app)
            .post('/api/items')
            .send(itemData)
            .expect(200);
            
        expect(response.body.name).toBe(itemData.name);
        expect(response.body.qr_code).toBeDefined();
    });
    
    test('should return 400 for invalid item data', async () => {
        const invalidData = { name: '' }; // Missing required fields
        
        await request(app)
            .post('/api/items')
            .send(invalidData)
            .expect(400);
    });
});
```

### Test Coverage Requirements

- **Unit tests** for all utility functions
- **Integration tests** for API endpoints
- **Frontend tests** for critical user interactions
- **Minimum 80% code coverage** for new features

## 📚 Documentation Guidelines

### Code Documentation

```javascript
/**
 * Generates a QR code for an item
 * @param {string} itemId - Unique identifier for the item
 * @param {Object} options - QR code generation options
 * @param {number} options.size - Size of the QR code in pixels
 * @param {string} options.format - Output format ('png', 'svg', 'dataurl')
 * @returns {Promise<string>} Generated QR code data
 * @throws {Error} When itemId is invalid or generation fails
 */
async function generateQRCode(itemId, options = {}) {
    if (!itemId) {
        throw new Error('Item ID is required');
    }
    
    const { size = 300, format = 'dataurl' } = options;
    
    try {
        // Implementation details...
    } catch (error) {
        throw new Error(`QR code generation failed: ${error.message}`);
    }
}
```

### README Updates

- Update feature lists when adding new functionality
- Add new installation steps if needed
- Include screenshots for UI changes
- Update version numbers and changelog

### Wiki Documentation

- Create detailed guides for new features
- Update existing guides when functionality changes
- Include code examples and screenshots
- Write user-friendly explanations

## 📋 Issue Guidelines

### Creating Issues

**Before creating an issue:**

1. **Search existing issues** - Avoid duplicates
2. **Check the FAQ** - Your question might be answered
3. **Use the right template** - Bug report vs. feature request
4. **Be specific** - Vague issues are hard to address

### Issue Labels

We use labels to categorize and prioritize issues:

- **Type**: `bug`, `feature`, `documentation`, `enhancement`
- **Priority**: `low`, `medium`, `high`, `critical`
- **Status**: `needs-review`, `in-progress`, `blocked`
- **Difficulty**: `good-first-issue`, `intermediate`, `advanced`
- **Area**: `frontend`, `backend`, `mobile`, `desktop`, `docs`

### Good First Issues

New contributors should look for issues labeled `good-first-issue`:

- Usually small, self-contained changes
- Clear requirements and acceptance criteria
- Don't require deep knowledge of the codebase
- Have mentor support available

## 🎉 Recognition

### Contributors

All contributors are recognized in our:

- **README.md** contributors section
- **CHANGELOG.md** for each release
- **GitHub releases** with contributor mentions
- **Community discussions** highlighting contributions

### Types of Contributions

We recognize all types of contributions:

- 💻 **Code contributions** - Features, bug fixes, optimizations
- 📝 **Documentation** - Writing, editing, translations
- 🐛 **Bug reports** - Detailed, actionable issue reports
- 💡 **Ideas** - Feature suggestions and improvements
- 🎨 **Design** - UI/UX improvements and mockups
- 🧪 **Testing** - Manual testing, test writing, QA
- 💬 **Community** - Helping others, answering questions
- 📢 **Advocacy** - Spreading the word about ClutterCatcher

## 🆘 Getting Help

### Development Questions

- **💬 [Discussions](../../discussions)** - Ask the community
- **📧 [Email](mailto:ClutterCatcher@icloud.com)** - Direct developer contact
- **📖 [Wiki](../../wiki)** - Comprehensive documentation

### Mentorship

New contributors can request mentorship:

- Comment on a `good-first-issue` asking for guidance
- Join our community discussions
- Attend virtual contribution workshops (announced in discussions)

## 📜 License

By contributing to ClutterCatcher, you agree that your contributions will be licensed under the same [MIT License](LICENSE) that covers the project.

---

## 🎯 Thank You!

Your contributions make ClutterCatcher better for everyone. Whether you're fixing a typo, adding a major feature, or helping another user in discussions, you're making a difference.

**Together, we're making home organization accessible to everyone! 🏠✨**

---

*Happy contributing! 🤝*