# Contributing to WooCommerce Subscriptions Developer Docs

Thank you for your interest in contributing to this documentation!

## How to Contribute

### Reporting Issues
- Check if the issue already exists
- Provide clear description of the problem
- Include relevant code examples
- Specify which version you're referring to

### Submitting Changes

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
   - Follow the documentation style guide
   - Test all code examples
   - Check for spelling and grammar
4. **Commit your changes**
   ```bash
   git commit -m "Add: description of changes"
   ```
5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Create a Pull Request**

## Documentation Style Guide

### File Naming
- Use lowercase with hyphens: `my-topic-name.md`
- Be descriptive but concise
- Use `.md` extension for all documentation

### Markdown Format
- Use proper heading hierarchy (H1 > H2 > H3)
- Include code blocks with language specification
- Add links to related documentation
- Use tables for structured data

### Code Examples
```php
// Always include complete, working examples
// Add comments to explain complex logic
// Test code before submitting

add_action( 'woocommerce_subscription_status_updated', 'my_custom_function', 10, 3 );
function my_custom_function( $subscription, $new_status, $old_status ) {
    // Your code here
}
```

### Writing Style
- Write in clear, concise English
- Use active voice
- Explain concepts before showing code
- Include real-world use cases
- Provide context for examples

## Content Guidelines

### What to Include
✅ Accurate, tested code examples
✅ Clear explanations
✅ Practical use cases
✅ Error handling examples
✅ Security considerations
✅ Performance tips

### What to Avoid
❌ Untested code
❌ Deprecated functions
❌ Overly complex examples
❌ Incomplete explanations
❌ Plagiarized content

## Review Process

1. All contributions will be reviewed
2. Maintainers may request changes
3. Code examples will be tested
4. Documentation clarity will be assessed
5. Approved PRs will be merged

## Questions?

If you have questions about contributing, please open an issue for discussion.

## License

By contributing, you agree that your contributions will be licensed under the same license as this project.
