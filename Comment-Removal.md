# Comment Removal

Comment removal is a token optimization feature in ContextCraft that allows you to reduce context usage by stripping unnecessary comments from your code. This page explains how comment removal works, its configuration options, and best practices.

## What is Comment Removal?

Comment removal is a preprocessing technique that identifies and removes comments from your source code before submitting it to AI models. This reduces token usage while preserving the actual executable code.

## How Comment Removal Works

When enabled, ContextCraft processes your code and:

1. Identifies different types of comments (line comments, block comments, docstrings)
2. Selectively removes them based on your configuration
3. Preserves the code structure and functionality
4. Reduces overall token count

### Example

**Before comment removal:**
```javascript
/**
 * Calculates the total price including tax for all items
 * @param {Array} items - Array of items with price and quantity
 * @returns {string} - Formatted total price
 */
function calculateTotal(items) {
  let sum = 0;
  // Loop through all items
  for (let i = 0; i < items.length; i++) {
    // Calculate price for this item
    sum += items[i].price * items[i].quantity;
    // Add tax if applicable
    if (items[i].taxable) {
      sum += items[i].price * items[i].quantity * 0.08; // 8% tax rate
    }
  }
  return sum.toFixed(2); // Format to 2 decimal places
}
```

**After comment removal (keeping docstrings):**
```javascript
/**
 * Calculates the total price including tax for all items
 * @param {Array} items - Array of items with price and quantity
 * @returns {string} - Formatted total price
 */
function calculateTotal(items) {
  let sum = 0;
  for (let i = 0; i < items.length; i++) {
    sum += items[i].price * items[i].quantity;
    if (items[i].taxable) {
      sum += items[i].price * items[i].quantity * 0.08;
    }
  }
  return sum.toFixed(2);
}
```

**After complete comment removal:**
```javascript
function calculateTotal(items) {
  let sum = 0;
  for (let i = 0; i < items.length; i++) {
    sum += items[i].price * items[i].quantity;
    if (items[i].taxable) {
      sum += items[i].price * items[i].quantity * 0.08;
    }
  }
  return sum.toFixed(2);
}
```

## Enabling and Configuring Comment Removal

### Basic Comment Removal

To enable basic comment removal:

1. Navigate to the Control Container panel on the right side of the application
2. Find the "Remove Comments" toggle switch
3. Click the toggle to enable comment removal

When enabled, all selected files will have comments removed before being included in the output.

### Advanced Comment Removal Options

Depending on your ContextCraft version, you may have access to these advanced options:

1. **Keep Docstrings**:
   - When enabled, documentation comments (docstrings) are preserved
   - Typically, these are block comments starting with /** in JavaScript or triple quotes in Python
   - Useful for preserving API documentation while removing implementation comments

2. **Keep Todo Comments**:
   - When enabled, comments containing "TODO", "FIXME", or similar markers are preserved
   - Helps maintain awareness of pending tasks or issues

3. **Pattern-Based Exclusion**:
   - Specify patterns for comments that should always be kept
   - Example: `@important` or `@preserve` tags within comments

## Supported Programming Languages

Comment removal works with all major programming languages, including:

- JavaScript/TypeScript
- Python
- Java
- C#
- Ruby
- Go
- PHP
- HTML/CSS
- Many others

The feature recognizes language-specific comment syntax automatically.

## Benefits and Trade-offs

### Benefits

1. **Token Reduction**:
   - Can reduce token usage by 5-30% depending on how heavily commented your code is
   - Comments often contain natural language, which uses more tokens than code

2. **Focus on Code**:
   - Directs the AI model's attention to the actual implementation
   - Reduces distraction from potentially outdated or unnecessary comments

3. **Complementary to Code Compression**:
   - Works well with code compression for maximum token efficiency
   - Can be used independently for situations where you need implementation details but not comments

### Trade-offs

1. **Loss of Contextual Information**:
   - Comments often explain why code works a certain way
   - May lose important context about workarounds or edge cases

2. **Documentation Loss**:
   - Without the "Keep Docstrings" option, API documentation is removed
   - May make understanding complex functions more difficult

3. **Historical Context**:
   - Comments sometimes contain historical information or rationale
   - This context can be valuable for understanding design decisions

## Best Practices

1. **Use "Keep Docstrings" When Possible**:
   - Preserves valuable API documentation
   - Reduces tokens while maintaining critical information

2. **Consider Your Use Case**:
   - For structural understanding: Use comment removal + code compression
   - For implementation help: Use comment removal but not compression
   - For debugging help: Consider keeping all comments

3. **Review Before Submitting**:
   - Examine the processed output to ensure critical information is preserved
   - Add temporary important comments if needed

4. **Combine Strategically**:
   - Use different combinations of settings for different files
   - Keep more context for complex files, less for simple ones

## Combining with Code Compression

Comment removal and code compression work well together:

| Scenario | Comment Removal | Code Compression | Best For |
|----------|----------------|-----------------|----------|
| Architecture overview | Yes (keep docstrings) | Yes | Understanding structure and APIs |
| Implementation review | Yes (optional) | No | Reviewing specific code logic |
| Bug fixing | No | No | Seeing all details, including commented-out code |
| Documentation generation | No | Yes | Generating documentation from docstrings |

## Example Use Cases

### Good for Comment Removal

- "How does this algorithm work?"
- "What does this component do?"
- "Can you explain this implementation?"

### Consider Keeping Comments

- "Why was this implemented this way?"
- "Are there any known issues with this code?"
- "What are the edge cases handled in this function?"

---

**Related Topics**:
- [Code Compression](./Code-Compression)
- [Token Counting](./Token-Counting)
- [Model Context Length](./Model-Context-Length) 