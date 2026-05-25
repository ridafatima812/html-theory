# 🌐 HTML Theoretical Questions

---

# 📘 Q0. What is HTML and what is the difference between HTML and HTML5?

HTML (**HyperText Markup Language**) is the standard language used to create and structure web pages. It tells the browser how content like text, images, links, and videos should be displayed.

It acts like the skeleton of a website.

---

## 🔍 Difference between HTML and HTML5

| Feature | HTML (Older Version) | HTML5 (Latest Version) |
|----------|----------------------|-------------------------|
| Multimedia Support | Needs plugins (like Flash) | Built-in audio/video support |
| Semantic Tags | Very limited | Strong semantic structure |
| Mobile Friendly | Not optimized | Fully responsive friendly |
| APIs | Not available | Offers APIs like localStorage |

---

## 💻 Example (HTML5 Multimedia)

```html
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>

<audio controls>
  <source src="audio.mp3" type="audio/mp3">
</audio>
```

---

# 📘 Q1. What are Semantic HTML Tags? Why are they Important?

## 📖 Definition

Semantic HTML tags are tags that clearly describe their meaning to both the browser and developer.

Instead of generic tags like `<div>`, semantic tags clearly define purpose.

---

## ✅ Examples

```html
<header>
<footer>
<article>
<section>
<nav>
```

---

## ⭐ Importance

- Improves SEO
- Improves accessibility
- Makes code more readable
- Makes code maintainable

---

## 💻 Example

```html
<header>
  <h1>My Website</h1>
</header>

<section>
  <article>
    <h2>Blog Post</h2>
    <p>This is a blog content.</p>
  </article>
</section>

<footer>
  <p>All rights reserved</p>
</footer>
```

---

# 📘 Q2. Difference between `<div>` and `<span>` Tags

| `<div>` | `<span>` |
|----------|-----------|
| Block-level element | Inline element |
| Takes full width | Takes only required space |
| Used for layout structure | Used for styling small text |

---

## 💻 Example

```html
<div style="background-color: lightblue;">
  This is a div block
</div>

<p>
  This is <span style="color:red;">highlighted text</span> inside paragraph.
</p>
```

---

# 📘 Q3. Block-level vs Inline Elements

## 🔹 Block-level Elements

- Start on a new line
- Take full width

### Examples:
`<div>`, `<p>`, `<h1>`

---

## 🔹 Inline Elements

- Do not start on new line
- Take only necessary space

### Examples:
`<span>`, `<a>`, `<strong>`

---

## 💻 Example

```html
<div>This is block</div>
<div>This is another block</div>

<span>Inline 1</span>
<span>Inline 2</span>
```

---

# 📘 Q4. Purpose of DOCTYPE Declaration

## 📖 Explanation

`<!DOCTYPE html>` tells the browser that the document is written in HTML5.

It ensures:

- Correct rendering
- Standards mode

---

## 💻 Example

```html
<!DOCTYPE html>

<html>
<head>
  <title>Page</title>
</head>

<body>
  Hello World
</body>
</html>
```

---

# 📘 Q5. Difference between `id` and `class`

| `id` | `class` |
|------|----------|
| Unique | Reusable |
| Used for single element | Used for multiple elements |

---

## 💻 Example

```html
<div id="header">This is unique header</div>

<div class="box">Box 1</div>
<div class="box">Box 2</div>
```

---

# 📘 Q6. How do you Create a Form?

## 📖 HTML Form

A form is used to collect user input.

---

## 💻 Example

```html
<form>

  <label>Name:</label>
  <input type="text" placeholder="Enter name">

  <label>Email:</label>
  <input type="email" placeholder="Enter email">

  <label>Password:</label>
  <input type="password">

  <input type="submit" value="Submit">

</form>
```

---

## ✅ Common Input Types

- text
- email
- password
- number
- checkbox
- radio
- date

---

# 📘 Q7. What are Meta Tags?

## 📖 Explanation

Meta tags provide information about the webpage to browsers and search engines.

---

## 💻 Example

```html
<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="description" content="HTML tutorial page">
```

---

## ✅ Uses

- SEO optimization
- Responsive design
- Character encoding

---

# 📘 Q8. Purpose of `alt` Attribute in Image Tag

## 📖 Explanation

The `alt` attribute provides alternative text if image fails to load.

It is important for:

- Accessibility
- SEO

---

## 💻 Example

```html
<img src="profile.jpg" alt="Profile picture of user">
```

---

# 📘 Q9. How to Make an Image Clickable?

## 📖 Explanation

Wrap image inside anchor `<a>` tag.

---

## 💻 Example

```html
<a href="https://google.com">
  <img src="image.jpg" alt="Click image">
</a>
```

---

# 📘 Q10. JPG vs PNG vs SVG vs WebP

| Format | Description |
|---------|-------------|
| JPG | Small size, compressed |
| PNG | High quality, transparent |
| SVG | Vector format, scalable |
| WebP | Modern optimized format |

---

# 📘 Q11. Semantic HTML5 Tags

## ✅ Common Tags

- `<header>`
- `<footer>`
- `<section>`
- `<article>`

---

## 💻 Example

```html
<header>Header Section</header>

<section>
  <article>Blog content here</article>
</section>

<footer>Footer Section</footer>
```

---

# 📘 Q12. Script vs Async vs Defer

| Type | Description |
|------|-------------|
| script | Blocks HTML parsing |
| async | Executes immediately |
| defer | Executes after HTML parsing |

---

## 💻 Example

```html
<script src="app.js"></script>

<script async src="app.js"></script>

<script defer src="app.js"></script>
```

---

# 📘 Q13. Embed Audio and Video in HTML5

## 💻 Example

```html
<audio controls>
  <source src="music.mp3" type="audio/mp3">
</audio>

<video controls width="300">
  <source src="video.mp4" type="video/mp4">
</video>
```

---

# 📘 Q14. Relative vs Absolute Paths

| Relative Path | Absolute Path |
|---------------|---------------|
| Local file path | Full URL |
| Used within project | Used for external resources |

---

## 💻 Example

```html
<!-- Relative -->
<img src="images/photo.jpg">

<!-- Absolute -->
<img src="https://example.com/photo.jpg">
```

---

# 📘 Q15. Data Attributes (`data-*`)

## 📖 Explanation

Used to store custom data in HTML elements.

---

## 💻 Example

```html
<div data-user="101" data-role="admin"></div>
```

---

## ✅ Usage

Accessed in JavaScript for dynamic features.

---

# 📘 Q16. Viewport Meta Tag

## 📖 Explanation

Makes websites responsive on mobile devices.

---

## 💻 Example

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

# 📘 Q17. Improve SEO Using HTML

## ✅ Methods

- Use semantic tags
- Use proper headings
- Add meta description
- Add alt text to images

---

## 💻 Example

```html
<h1>Main Title</h1>

<p>Page description</p>

<img src="img.jpg" alt="SEO image">
```

---

# 📘 Q18. Accessibility Best Practices

## 📖 Explanation

Making websites usable for all users including disabled users.

---

## ✅ Best Practices

- Use alt text
- Use labels in forms
- Use semantic tags
- Maintain color contrast

---

## 💻 Example

```html
<label for="name">Name:</label>

<input id="name" type="text">
```

---

# 📘 Q19. Strong vs b and em vs i

| Tag | Purpose |
|------|----------|
| `<strong>` | Important meaning |
| `<b>` | Bold styling only |
| `<em>` | Emphasized meaning |
| `<i>` | Italic styling only |

---

## 💻 Example

```html
<strong>Important Text</strong>

<b>Bold Text</b>

<em>Emphasized Text</em>

<i>Italic Text</i>
```

---

# 🚀 Conclusion

HTML is the foundation of web development and HTML5 introduced powerful modern features like semantic tags, multimedia support, and responsive design capabilities.

Using semantic HTML improves:
- SEO
- Accessibility
- Code readability
- Website structure

---

