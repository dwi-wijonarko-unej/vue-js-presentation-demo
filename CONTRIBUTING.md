# 🤝 Contributing to Vue.js Presentation Demo

Thank you for your interest in contributing to the Vue.js Presentation Demo! We welcome contributions from everyone.

## 📋 How to Contribute

### Reporting Bugs 🐛

If you find a bug, please open an issue on GitHub:

1. Go to the [Issues](https://github.com/dwi-wijonarko-unej/vue-js-presentation-demo/issues) page
2. Click "New Issue"
3. Use the "🐛 Bug report" template
4. Fill in all the required information
5. Submit the issue

### Suggesting Features ✨

If you have an idea for a new feature or improvement:

1. Go to the [Issues](https://github.com/dwi-wijonarko-unej/vue-js-presentation-demo/issues) page
2. Click "New Issue"
3. Use the "✨ Feature request" template
4. Describe your idea in detail
5. Submit the issue

### Submitting Pull Requests 🔄

#### Prerequisites

- Make sure you have Node.js (v16+) and npm installed
- Fork the repository
- Clone your fork locally
- Install dependencies: `npm install`

#### Development Workflow

1. **Create a new branch** for your feature or bug fix:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b bugfix/your-bug-fix
   ```

2. **Make your changes** following our coding standards

3. **Test your changes**:
   ```bash
   npm run dev
   ```

4. **Build the project** to ensure everything works:
   ```bash
   npm run build
   ```

5. **Commit your changes** with a clear message:
   ```bash
   git add .
   git commit -m "Add: Description of your changes"
   ```

6. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request** on GitHub:
   - Go to your fork on GitHub
   - Click "Contribute" → "Open pull request"
   - Use the PR template to describe your changes
   - Submit the PR

## 📝 Coding Standards

### Vue.js Components

- Use **Options API** for consistency with existing code
- Follow the existing naming conventions
- Include proper comments for complex logic
- Keep components focused and reusable

### Code Style

- Use **2 spaces** for indentation
- Use **single quotes** for strings
- Use **camelCase** for variables and functions
- Use **PascalCase** for component names

### Documentation

- Add comments for complex logic
- Update README.md if adding new features
- Include examples for new functionality

## 🎯 Project Structure

```
src/
├── slides/              # All slide components
│   ├── Slide01_Judul.vue
│   ├── Slide02_Tujuan.vue
│   └── ...
├── App.vue              # Main component with navigation
└── main.js              # Entry point
```

When adding new slides:
1. Create the slide component in `src/slides/`
2. Add the slide to the slides array in `src/App.vue`
3. Import the component in `src/App.vue`
4. Test the slide navigation
5. Update the README.md slide list if needed

## 🧪 Testing

### Manual Testing Checklist

- [ ] Slide navigation works correctly (Previous/Next)
- [ ] Keyboard shortcuts work (Arrow keys, Spacebar)
- [ ] Slide indicators are clickable
- [ ] All interactive demos work as expected
- [ ] No JavaScript errors in browser console
- [ ] Responsive design works on different screen sizes

### Browser Testing

Test in the following browsers:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)

## 📸 Screenshots

When submitting UI changes, please include screenshots:
- Before the change
- After the change
- Any edge cases or different states

## 🔄 Review Process

Once you submit a PR:

1. Automated tests will run (if available)
2. Your code will be reviewed by maintainers
3. Feedback will be provided if needed
4. Once approved, your PR will be merged

## 💡 Tips for Good Contributions

- **Start small**: Fix a typo, update documentation, or fix a small bug
- **Be clear**: Describe your changes thoroughly
- **Test thoroughly**: Make sure everything works before submitting
- **Be patient**: Reviewers may take time to respond
- **Ask questions**: If you're unsure, ask in issues or discussions

## 📚 Resources

- [Vue.js Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [How to Write Good Git Commit Messages](https://chris.beams.io/posts/git-commit-message/)

## 🏆 Recognition

Contributors will be recognized in the project's README.md and acknowledgments section.

## ❓ Questions?

If you have questions about contributing:

1. Check existing [Issues](https://github.com/dwi-wijonarko-unej/vue-js-presentation-demo/issues)
2. Read the [Documentation](README.md)
3. Open a new issue with your question

---

**Happy Contributing! 🚀**
