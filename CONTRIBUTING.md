# Contributing to SUVIDHA Kiosk

Thank you for your interest in contributing to SUVIDHA! We welcome contributions from the community.

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in [Issues](../../issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Your environment (OS, browser, Node version)

### Suggesting Features

1. Check [Issues](../../issues) for existing feature requests
2. Create a new issue with:
   - Clear description of the feature
   - Use cases and benefits
   - Possible implementation approach

### Pull Requests

1. **Fork** the repository
2. **Create a branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**:
   - Follow existing code style
   - Add comments for complex logic
   - Update documentation if needed
4. **Test your changes**:
   ```bash
   npm run build
   npm run lint
   ```
5. **Commit** with clear messages:
   ```bash
   git commit -m "Add: Brief description of changes"
   ```
6. **Push** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Create a Pull Request** with:
   - Clear title and description
   - Link to related issues
   - Screenshots/videos for UI changes

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/suvidha-kiosk.git
cd suvidha-kiosk

# Install dependencies
npm install

# Create .env file
cp .env.example .env
# Add your Supabase credentials

# Start development server
npm run dev
```

## Code Style

- Use TypeScript for type safety
- Follow existing naming conventions
- Use functional components with hooks
- Keep components focused and reusable
- Add JSDoc comments for complex functions

## Commit Message Guidelines

- **Add**: New feature or functionality
- **Fix**: Bug fix
- **Update**: Changes to existing features
- **Refactor**: Code restructuring
- **Docs**: Documentation changes
- **Style**: Formatting, missing semicolons, etc.
- **Test**: Adding or updating tests

## Questions?

Feel free to open an issue for any questions or clarifications!

Thank you for contributing! 🎉
