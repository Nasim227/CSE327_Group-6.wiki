# Documentation Tool: ApiGen

## Table of Contents
- [Introduction](#introduction)
- [Installation](#installation)
- [Configuration](#configuration)
- [Basic Syntax](#basic-syntax)
- [Common Tags](#common-tags)
- [Usage](#usage)
- [Generating Documentation](#generating-documentation)
- [Examples](#examples)
- [Advantages](#advantages)
- [Disadvantages](#disadvantages)
- [CI/CD Integration](#cicd-integration)
- [Tips for Our Project](#tips-for-our-project)
- [Troubleshooting](#troubleshooting)

---

## Introduction

### What is ApiGen?

ApiGen is a powerful documentation generator for PHP code. It creates beautiful, searchable HTML documentation from your source code and PHPDoc comments. Unlike PHPDocumentor, ApiGen is known for its modern interface, speed, and excellent support for namespaces and traits. Think of it as transforming your code comments into a professional documentation website.

---

## Installation

### Requirements
- PHP 7.4 or higher
- Composer

### For Our Project

Install ApiGen via Composer (recommended):

```bash
composer require --dev apigen/apigen
```

Or install globally:

```bash
composer global require apigen/apigen
```

### Verify Installation

```bash
vendor/bin/apigen --version
```

---

## Configuration

### Create Configuration File

Create an `apigen.neon` file in your project root:

```neon
parameters:
    paths:
        - src
        - backend
    destination: docs/api
    exclude:
        - */tests/*
        - */vendor/*
    title: "eCommerce Project API Documentation"
    charset: [UTF-8]
```

### Alternative: YAML Configuration

You can also use `apigen.yaml`:

```yaml
parameters:
  paths:
    - src
  destination: docs/api
  title: "My Project Documentation"
  exclude:
    - '*/tests/*'
    - '*/vendor/*'
```

---

## Basic Syntax

ApiGen uses standard PHPDoc comments. The syntax is the same:

```php
/**
 * Adds a product to the shopping cart
 *
 * @param int $productId The ID of the product
 * @param int $quantity How many items to add
 * @return bool Returns true if successful
 */
function addToCart($productId, $quantity) {
    // your code here
}
```

---

## Common Tags

- **@param** - Documents function parameters
- **@return** - What the function gives back
- **@var** - Type of a variable or property
- **@throws** - What exceptions might be thrown
- **@author** - Who wrote this code
- **@since** - When was this added
- **@deprecated** - Mark old code that shouldn't be used anymore
- **@see** - Reference to related classes or methods
- **@link** - External documentation links
- **@package** - Organize classes into logical groups

---

## Usage

### 1. Writing Documentation

Add comments above your classes, methods, and important variables:

**Simple Example:**

```php
/**
 * Calculate the total price of items in cart
 */
function calculateTotal() {
    // code
}
```

**Better Example with Tags:**

```php
/**
 * Process customer payment for an order
 *
 * @param int $orderId The order ID to process
 * @param string $paymentMethod Payment method (card/cash/mobile)
 * @param float $amount Total amount to charge
 * @return array Payment result with status and transaction ID
 * @throws PaymentException If payment fails
 * @see OrderController::createOrder()
 */
function processPayment($orderId, $paymentMethod, $amount) {
    // your payment logic
}
```

**For Classes:**

```php
/**
 * Handles all product-related operations
 *
 * @package Controllers
 * @author Your Team
 * @since 1.0
 */
class ProductController {
    /**
     * @var Database The database connection
     */
    private $db;

    /**
     * Get product by ID
     *
     * @param int $id Product identifier
     * @return Product|null
     */
    public function getById($id) {
        // method logic
    }
}
```

---

## Generating Documentation

### Using Configuration File

```bash
vendor/bin/apigen generate
```

### Without Configuration File

```bash
vendor/bin/apigen generate src --destination docs/api --title "My Project API"
```

### For Our eCommerce Project

```bash
vendor/bin/apigen generate backend --destination docs/api --title "eCommerce Backend API"
```

### Viewing Documentation

Open `docs/api/index.html` in your browser, or serve it locally:

```bash
php -S localhost:8000 -t docs/api
```

Then visit: `http://localhost:8000`

---

## Examples

### Controller Example

```php
<?php

namespace App\Controllers;

use App\Exceptions\ValidationException;
use App\Models\User;

/**
 * User authentication and session management
 *
 * @package Controllers
 * @author eCommerce Team
 * @since 1.0
 */
class AuthController {
    /**
     * Login a user with email and password
     *
     * @param string $email User's email address
     * @param string $password User's password
     * @return array User data if successful, error message if failed
     * @throws ValidationException If credentials are invalid
     * @see User::findByEmail()
     */
    public function login($email, $password) {
        // validation and login logic
    }

    /**
     * Register a new customer account
     *
     * @param array $userData Array containing name, email, password, phone
     * @return int New user ID
     * @throws ValidationException If data is invalid
     * @see User::create()
     */
    public function register($userData) {
        // registration logic
    }

    /**
     * Logout current user and destroy session
     *
     * @return bool True if logout successful
     */
    public function logout() {
        // logout logic
    }
}
```

### Model Example

```php
<?php

namespace App\Models;

/**
 * Product model class
 *
 * @package Models
 */
class Product {
    /**
     * @var int Product ID
     */
    private $id;

    /**
     * @var string Product name
     */
    private $name;

    /**
     * @var float Product price
     */
    private $price;

    /**
     * Find product by ID
     *
     * @param int $id Product identifier
     * @return Product|null Product instance or null
     */
    public static function findById($id) {
        // Implementation
    }

    /**
     * Save product to database
     *
     * @return bool True on success
     * @throws DatabaseException If save fails
     */
    public function save() {
        // Implementation
    }
}
```

### Service Example

```php
<?php

namespace App\Services;

/**
 * Payment processing service
 *
 * @package Services
 */
class PaymentService {
    /**
     * Process payment for order
     *
     * @param int $orderId Order identifier
     * @param string $method Payment method (card/cash/mobile)
     * @param float $amount Amount to charge
     * @return array Payment result with transaction ID
     * @throws PaymentException If payment fails
     */
    public function process($orderId, $method, $amount) {
        // Implementation
    }
}
```

---

## Advantages

### Modern and Clean Interface
ApiGen generates beautiful, responsive documentation with a modern look that's easy to navigate.

### Fast Generation
Processes large codebases quickly, making it ideal for bigger projects.

### Excellent Namespace Support
Handles modern PHP features like namespaces, traits, and interfaces better than older tools.

### Search Functionality
Built-in search makes it easy to find classes, methods, and functions instantly.

### IDE Support
Works seamlessly with PHPDoc comments, so your IDE still provides hints and autocomplete.

### GitHub Integration
Easy to publish generated docs to GitHub Pages for public access.

---

## Disadvantages

### Requires Well-Written Comments
Garbage in, garbage out. If your PHPDoc comments are poor, the documentation will be too.

### Configuration Learning Curve
Setting up the NEON or YAML config file might be unfamiliar at first.

### Maintenance Overhead
Like any documentation tool, you need to keep comments updated when code changes.

### Generated Files Size
Documentation for large projects can create many HTML files, increasing repository size if committed.

---

## CI/CD Integration

### GitHub Actions Example

Create `.github/workflows/docs.yml`:

```yaml
name: Generate API Documentation

on:
  push:
    branches: [ main ]

jobs:
  build-docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.1'
      
      - name: Install dependencies
        run: composer install
      
      - name: Generate documentation
        run: vendor/bin/apigen generate
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs/api
```

### GitLab CI Example

Create `.gitlab-ci.yml`:

```yaml
stages:
  - docs

generate-docs:
  stage: docs
  image: php:8.1
  script:
    - composer install
    - vendor/bin/apigen generate
  artifacts:
    paths:
      - docs/api
  only:
    - main
```

### Publishing to GitHub Pages

1. Go to repository **Settings** > **Pages**
2. Source: Deploy from a branch
3. Branch: `gh-pages` (created by GitHub Actions)
4. Your docs will be at: `https://username.github.io/repo-name`

---

## Tips for Our Project

1. **Don't commit generated docs** - Add `docs/api` to `.gitignore`. Generate docs as needed or use CI/CD.

2. **Use GitHub Actions** - Automatically generate and publish docs on every push to main branch.

3. **Organize with @package** - Group related classes together using the `@package` tag.

4. **Document public APIs thoroughly** - Focus on classes and methods that other developers will use.

5. **Link related items** - Use `@see` tags to connect related classes and methods.

6. **Keep config in version control** - Commit your `apigen.neon` file so everyone uses the same settings.

7. **Update during code review** - When reviewing PRs, check if PHPDoc comments match the code changes.

8. **Be consistent** - Stick to the same documentation style across the project.

---

## Troubleshooting

### Documentation Not Generating

**Problem:** No files created in destination folder

**Solutions:**
1. Check paths in `apigen.neon`
2. Ensure PHP files have PHPDoc comments
3. Verify file permissions:
   ```bash
   chmod -R 755 docs/
   ```

### Classes Not Appearing

**Problem:** Some classes missing from documentation

**Solutions:**
1. Check `exclude` patterns in config
2. Ensure classes have docblocks
3. Verify namespace declarations

### Broken Links

**Problem:** Internal links not working

**Solutions:**
1. Use correct `@see` syntax: `@see ClassName::methodName()`
2. Check class/method names match exactly
3. Rebuild documentation completely

### Common Questions

**Q: Should I commit generated docs?**  
A: No, add `docs/api` to `.gitignore`. Generate via CI/CD or locally as needed.

**Q: How do I customize the theme?**  
A: ApiGen uses templates. Check [official documentation](https://apigen.org) for theme customization.

**Q: Can I document private methods?**  
A: Yes, but they won't appear in public documentation by default.

**Q: How often should I regenerate docs?**  
A: On every push to main branch (via CI/CD) or before releases.

---

## Comparison: ApiGen vs PHPDocumentor

| Feature | ApiGen | PHPDocumentor |
|---------|--------|---------------|
| Interface | Modern, clean | Traditional |
| Speed | Very fast | Slower on large projects |
| Configuration | NEON/YAML | XML/YAML |
| Namespace Support | Excellent | Good |
| Community | Active | Very active |
| Learning Curve | Moderate | Easy |

---

## Quick Reference Commands

### Installation
```bash
composer require --dev apigen/apigen
```

### Basic Generation
```bash
vendor/bin/apigen generate src --destination docs
```

### With Config File
```bash
vendor/bin/apigen generate
```

### View Documentation Locally
```bash
php -S localhost:8000 -t docs/api
```

### Check Version
```bash
[apigen.pdf](https://github.com/user-attachments/files/23173503/apigen.pdf)

vendor/bin/apigen --version
```

---

## Bottom Line

ApiGen is perfect for modern PHP projects that use namespaces and contemporary PHP features. It generates professional documentation quickly and looks great out of the box. While it requires maintaining good PHPDoc comments, the payoff is comprehensive, searchable documentation that helps your team work more efficiently. 

**Remember:** Documentation is only as good as the comments you write! Keep them updated, clear, and consistent.